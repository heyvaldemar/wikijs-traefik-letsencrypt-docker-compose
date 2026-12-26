# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [2.1.31] - 2026-12-26

### Changed

- **`requarks/wiki:2.5.317` moved to `requarks/wiki:2.5.318`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.30] - 2026-12-19

### Security

- **`postgres:17.12` was rebuilt upstream**; the pin moved from `sha256:2c8b5bd9fc09…` to `sha256:1b1eb5b6a581…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.29] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.28] - 2026-12-17

### Security

- **`postgres:17.12` was rebuilt upstream**; the pin moved from `sha256:87c8b42f423b…` to `sha256:2c8b5bd9fc09…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.27] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.26] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.25] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [2.1.24] - 2026-11-27

### Security

- **`postgres:17.12` was rebuilt upstream**; the pin moved from `sha256:b60e90042aa6…` to `sha256:87c8b42f423b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:8301d6f60957…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.23] - 2026-11-20

### Security

- **`postgres:17.12` was rebuilt upstream**; the pin moved from `sha256:dbb9623d5121…` to `sha256:b60e90042aa6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.22] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.21] - 2026-11-14

### Changed

- **`postgres:17.11` moved to `postgres:17.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.20] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.1.19] - 2026-11-07

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:748a18a54d38…` to `sha256:ff87138949ad…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.18] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.17] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.16] - 2026-11-06

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:3b0cda93be7c…` to `sha256:748a18a54d38…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.15] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.14] - 2026-11-02

### Changed

- **`requarks/wiki:2.5.315` moved to `requarks/wiki:2.5.317`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.13] - 2026-11-01

### Changed

- **The freshness check follows the Wiki.js 2.x maintenance line.** Upstream moved 2.x to `requarks/wiki-v2`, where 2.5.316 and 2.5.317 were released without this check seeing them, and shipped Wiki.js 3, which imports a 2.x wiki instead of upgrading it. The check now reads both repositories and compares within the pinned major; a move to 3.x will be a major release of this template.

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:31ba9c94a03a…` to `sha256:3b0cda93be7c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.12] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.11] - 2026-10-28

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:b8faeff77126…` to `sha256:31ba9c94a03a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.10] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.9] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.8] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.7] - 2026-10-22

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:a63c1ea3f6a3…` to `sha256:b8faeff77126…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.6] - 2026-10-21

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:2d2b8998d310…` to `sha256:a63c1ea3f6a3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.5] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [2.1.4] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.3] - 2026-10-07

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:ae69c452f483…` to `sha256:2d2b8998d310…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.1] - 2026-10-06

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:d74eeac9a635…` to `sha256:ae69c452f483…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [2.1.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [2.0.4] - 2026-09-25

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:f4c66b820c6f…` to `sha256:d74eeac9a635…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.3] - 2026-09-23

### Fixed

- **CI had never run the restore script.** It carried the database name, user
  and backup directory as literals, wrong for any `.env` that sets them
  differently, and found its containers with a name filter that misses them
  under any `-p` but the default. It now takes every path, name and credential
  from the running backups container, accepts the backup file name as an
  argument, stops the application while it works and starts it again whatever
  happens, and CI runs it: a marker written after a backup must be gone once
  that backup is restored.

### Changed

- **The README's Testing section describes the workflows as they are.** It still listed the freshness check inside Deployment Verification after that check moved to its own workflow.
- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.
- **Checked daily, as the security policy already said.** This template's schedule was weekly while its SECURITY.md said the pins are re-resolved daily, and nothing recorded a reason for the difference. It now runs daily like the rest of the fleet.

## [2.0.2] - 2026-09-21

### Changed

- **`requarks/wiki:2.5.314` moved to `requarks/wiki:2.5.315`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:17.11` was rebuilt upstream**; the pin moved from `sha256:67f41722b7a8…` to `sha256:f4c66b820c6f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.1] - 2026-09-14

### Changed

- **`postgres:17` moved to `postgres:17.11`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.0] - 2026-09-09

### Changed

- **PostgreSQL 14 → 17, which is a migration and not a restart.** PostgreSQL 14
  reaches end of life on 12 November 2026. A data directory belongs to one
  major, so the new server refuses the old one's files and `docker compose up
  -d` is not the upgrade path here. `./wikijs-upgrade-postgres.sh` dumps the
  database with the old server's own `pg_dump`, refuses to continue unless that
  dump reads back as a valid archive, removes only the PostgreSQL data volume,
  starts 17 alone, loads the dump, and brings the stack back up. `./update.sh`
  calls it when a release moves the major; `--dry-run` on either says what would
  happen. **Take your own copy of the dump it leaves behind**: once the old
  volume is removed it is the only one. PostgreSQL 17 is supported until
  November 2029.

### Added

- **The upgrade drill runs the migration.** Where a release changes the
  PostgreSQL major, CI no longer restarts the stack on the previous release's
  volumes - it writes a row into the previous release's database, runs
  `./wikijs-upgrade-postgres.sh`, and fails the build unless that row reads back
  from the new server. A migration nobody has run is a migration nobody should
  ship.

## [1.7.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

 not, and left a truncated file under exactly the name a restore picks.
- **PostgreSQL is given sixty seconds to shut down.** Docker's default is ten
  and then SIGKILL, which can cut a checkpoint in half and leave the next start
  doing crash recovery.

Both changes went out across the fleet on 4 September. This repository was
missed because the rollout ran over the checkouts on one machine rather than
over the list of repositories, and this one was not among them. The
conformance check now runs against GitHub for exactly that reason.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.1] - 2026-09-02

### Fixed

- `tests/e2e-backup-restore.sh` hardened against what the first CI runs
  across the fleet surfaced: no `grep -q` on a `docker logs` pipe (with
  `pipefail`, grep exiting early failed the whole pipeline on long
  logs); the dump content check scans the whole dump instead of its
  first 80 lines; content and restore are judged on a backup taken
  after the marker exists; containers are resolved through
  `docker compose ps -q` so a `container_name` override cannot break
  the lookup; the fake-old prune file uses `touch -t`, which BusyBox
  accepts.

## [1.2.0] - 2026-09-02

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-09-02

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Security

- **`.env` is no longer tracked in git.** The previous tracked file
  carried a literal `WIKIJS_DB_PASSWORD` value, which remains in git
  history. If you deployed with it, rotate: `ALTER USER wikijsdbuser
  WITH PASSWORD '<new strong password>';`, update `.env`, recreate.

### Changed

- **Wiki.js pinned to 2.5.314** (was the floating `2.5` tag),
  **PostgreSQL to 14.24 (was the floating `14` tag), and Traefik to
  v3.7** (was 3.2), all pinned by `tag@sha256:digest` in the compose
  `x-images` block. `git pull` delivers the tested combination; the
  `*_IMAGE_TAG` variables in `.env` override deliberately.
- Required variables (`WIKIJS_DB_PASSWORD`, `WIKIJS_HOSTNAME`, the
  Traefik trio) now fail fast with `${VAR:?…}` guards; database
  name/user, log level, and all backup knobs have defaults, so `.env`
  carries only secrets and deliberate overrides.
- The backup loop reads its settings from the container environment at
  runtime (`$$VAR` escaping) instead of compose-time interpolation, so
  the defaults apply even when the variables are absent from `.env`.
- The restore script no longer captures an unused password variable and
  quotes its container-ID lookups (shellcheck clean).

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; a Trivy
  scan of each pinned image; daily `check-pin-freshness` (digest drift,
  Wiki.js/Traefik release lag, PostgreSQL patch lag within the major
  line); and a deploy-and-test job that boots the full stack with an
  ephemeral `.env`, requires the Wiki.js UI to answer 200 over HTTPS
  through Traefik, and verifies a produced backup is a valid PostgreSQL
  dump.
- `.env.example` with generation commands; `.gitignore` for `.env`.

[Unreleased]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.31...HEAD
[2.1.31]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.30...v2.1.31
[2.1.30]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.29...v2.1.30
[2.1.29]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.28...v2.1.29
[2.1.28]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.27...v2.1.28
[2.1.27]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.26...v2.1.27
[2.1.26]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.25...v2.1.26
[2.1.25]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.24...v2.1.25
[2.1.24]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.23...v2.1.24
[2.1.23]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.22...v2.1.23
[2.1.22]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.21...v2.1.22
[2.1.21]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.20...v2.1.21
[2.1.20]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.19...v2.1.20
[2.1.19]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.18...v2.1.19
[2.1.18]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.17...v2.1.18
[2.1.17]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.16...v2.1.17
[2.1.16]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.15...v2.1.16
[2.1.15]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.14...v2.1.15
[2.1.14]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.13...v2.1.14
[2.1.13]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.12...v2.1.13
[2.1.12]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.11...v2.1.12
[2.1.11]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.10...v2.1.11
[2.1.10]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.9...v2.1.10
[2.1.9]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.8...v2.1.9
[2.1.8]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.7...v2.1.8
[2.1.7]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.6...v2.1.7
[2.1.6]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.5...v2.1.6
[2.1.5]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.4...v2.1.5
[2.1.4]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.1.0
[2.0.2]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.7.0...v2.0.0
[1.7.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/wikijs-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
