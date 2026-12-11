---
name: spaproxy-docker-ops-deployment
description: Covers the Docker/ directory (Dockerfile, supervisord.conf, crontab, logrotate config) and scripts/ (create-service.sh, update-service.sh) that run SPAProxyService as a container, plus the config_override volume-mount convention for environment-specific properties and logback files. Use this when building or debugging the Docker image, changing how the container starts/updates/rotates logs, or working out where an environment's override config actually needs to live on disk.
---

# SPAProxyService Docker ops and deployment

This is the container packaging and process-supervision layer — separate from the
application's own config *keys* (those live in `whydah-support-services`/`cantara-whydah`)
and from CI test/build packaging (`.travis.yml`, which only runs `mvn clean test` and never
touches `Docker/`).

## The Dockerfile has leftover `Whydah-OAuth2Service` identifiers — don't trust `$USER`/`$APP`

`Docker/Dockerfile` was clearly copied from the OAuth2Service repo's Dockerfile and not fully
re-parameterized:

```dockerfile
ENV USER=Whydah-OAuth2Service
ENV HOME=/home/$USER
ENV APP=Whydah-OAuth2Service
...
ADD crontab /etc/cron.d/Whydah-OAuth2Service
```

So in the built image, `$HOME` resolves to `/home/Whydah-OAuth2Service`, the Linux user
created by `adduser -D -s /bin/sh $USER` is `Whydah-OAuth2Service`, and the cron file lands
at `/etc/cron.d/Whydah-OAuth2Service` — all despite this being the SPAProxyService repo.

But `Docker/supervisord.conf` (which *was* updated) hardcodes the real service name:

```ini
[program:microservice-baseline]
command=/home/Whydah-SPAProxyService/start-service.sh
user=Whydah-OAuth2Service
directory=/home/Whydah-SPAProxyService
```

`user=Whydah-OAuth2Service` matches the Dockerfile's actual created user, but
`directory=`/`command=` point at `/home/Whydah-SPAProxyService/...`, a path that **does not
exist** in the built image (the real home dir is `/home/Whydah-OAuth2Service`, built from
`$HOME`). If you build this Dockerfile as-is, supervisord will fail to find
`start-service.sh` under `/home/Whydah-SPAProxyService` — this is a live inconsistency in
the repo, not a hypothetical. `Docker/crontab`'s one line has the same
`/home/Whydah-SPAProxyService/...` paths and would have the same problem.

**If you touch this Dockerfile:** either fix `ENV USER`/`ENV APP` to `Whydah-SPAProxyService`
(and update `ADD crontab /etc/cron.d/...` to match), or fix `supervisord.conf`/`crontab` to
use `Whydah-OAuth2Service` paths — don't assume the repo name tells you the effective home
directory. Whichever you pick, check all three files (`Dockerfile`, `supervisord.conf`,
`crontab`) move together, since nothing enforces consistency between them at build time.

## Where config_override actually lands

`Docker/Dockerfile` declares the volume mount from `$HOME`, which — per the mismatch above —
is really `/home/Whydah-OAuth2Service/config_override` in the current file, not
`/home/Whydah-SPAProxyService/config_override`:

```dockerfile
COPY config_override_templates/* $HOME/config_override/
...
VOLUME ["$HOME/config_override", "$HOME/db", "$HOME/logs"]
```

The templates copied in at build time (`Docker/config_override_templates/`) are the
*defaults* baked into the image:
- `application_override.properties_template` — app-level overrides (`service.port`,
  `securitytokenservice`, `applicationid`/`applicationsecret`, `fallbackurl`,
  `allow.simple.secret`, `login.user`/`login.password`). Note this template's
  `applicationsecret` and `login.password` are real-looking dev credentials checked into
  source — treat as a placeholder to replace per environment, not as a secret to reuse.
- `service_override.properties_template` — Maven coordinates + JVM launch params for
  `update-service.sh`/`start-service.sh` to pick up: `groupId`, `artifactId`, `version`
  (currently `0.3-SNAPSHOT`), and `JAVA_PARAMS` (`-Dlogback.configurationFile=./config_override/logback_override.xml -Xms128m -Xmx1024m`).
  Note the filename it points `logback.configurationFile` at is `logback_override.xml`
  (underscore), while the template file actually shipped is `logback-default.xml` (hyphen) —
  whatever you mount at runtime must be named to match the `JAVA_PARAMS` value, not the
  template's own filename.
- `logback-default.xml` — sets `appName=SPAProxyService`, rotates `logs/SPAProxyService.log`
  daily with a 20MB size trigger and 5-file history, `net.whydah` logger at `DEBUG`.

**At deploy time**, you volume-mount a real `config_override.properties` (and, if you want
non-default logging, a logback file named to match `JAVA_PARAMS`) over `$HOME/config_override`
to override these per environment — the templates are only there so the directory and
expected filenames exist in a fresh image, not something you edit in-place in a running
container.

## create-service.sh is a one-time, per-box bootstrap — and its source has a pasted-terminal artifact

`scripts/create-service.sh <ServiceName> <com.group.id>` is meant to be run once on a fresh
host (not inside the Docker flow — this is the bare-metal/EC2 path, see `[ec2-user@...]`
residue below) to provision a dedicated OS user and the per-user scripts it will run as:

1. `sudo useradd -m $username` (username = the service name you pass as arg 1)
2. Writes `su_to_$username.sh` (just `sudo su - $username`)
3. Writes `/home/$username/start-service.sh` — a one-line `nohup java -jar
   /home/$username/$servicename.jar`, only if that file doesn't already exist
4. Downloads `update-service-template.sh` from `Cantara/devops` on GitHub, `sed`-replaces
   `{artifact-id}`/`{group-id}` placeholders, and installs it as
   `/home/$username/update-service.sh`

**The checked-in file is corrupted with a pasted terminal session.** Lines 1–23 are the real
script start; line 24 is a literal copy-pasted shell prompt (`[ec2-user@ip-10-30-1-158 ~]$
more create-service.sh`) followed by the *entire script repeated again* from line 25 to the
end. If you run it as-is, bash executes lines 1–23 normally, then hits line 24 as a command
— `[ec2-user@ip-10-30-1-158` isn't a real command, so you'll see a `command not found` error
printed to the terminal — then execution falls through into the duplicated copy (lines
25–93) and actually completes normally. The script still works end to end; the only visible
symptom is one alarming-looking stray error line partway through the output. Worth knowing
before you assume a build/provisioning failure when you see it. If you're editing this file,
fix the duplication rather than editing one copy and leaving the other stale.

`scripts/update-service.sh` is the real template (what the above downloads and installs) —
a Nexus-based "fetch a jar matching a version pattern" implementation. It supports version
patterns like `1.2.*`, `*`, `SNAPSHOT`, `1.2.2-SNAPSHOT` (see its own header comment for the
full table), compares the remote `.sha1` against the local jar before downloading, keeps the
4 newest jars plus symlink (deletes older ones), and re-points the `${ARTIFACT_ID}.jar`
symlink to whichever jar is current. The `Docker/crontab` entry runs this every minute
(`* * * * *`) followed by `stop-service.sh` — see `Docker/CRON` for the explicit callout that
this is a no-op against a release version and only does anything against a SNAPSHOT build,
i.e. it's a test-environment auto-update mechanism, not something that should fire in
production.

`scripts/install-zulu-8-jce.sh` is unrelated to the Docker image (the image uses
`cantara/alpine-zulu-jdk8` as its base and doesn't call this script) — it's a standalone
bare-metal helper for installing Zulu's JCE unlimited-strength policy jars directly into
`/usr/lib/jvm/zulu-8/jre/lib/security/`.

## logrotate: one real typo to know about

`Docker/logrotate_config/logrotate.d/supervisord` ends with `logrotate 4` where every other
stanza (including the sibling `logrotate.d/cron` file) uses `rotate 4`. `logrotate` has no
`logrotate` directive, so that line is silently ignored — the supervisor log stanza rotates
with logrotate's built-in default retention instead of the intended 4. If you're touching
log retention, fix this typo rather than assuming it's intentional.

## Local testing

`Docker/test-docker.sh` builds the image (`whydah-spaproxy`), creates a throwaway data-volume
container (`whydah-spaproxy-data`), runs the app container with `--volumes-from` the data
container, and `wget`s `http://localhost:8086/Whydah-SPAProxyService/health`. Edit the
`PROJECT_NAME`/`IMAGE_NAME`/`IMAGE_NAME_DATA` vars at the top if you need different names;
per `Docker/README.md` it also accepts a `local` argument to `mvn package` first and use the
freshly built jar instead of pulling from Maven.
