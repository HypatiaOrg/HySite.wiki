# Updating the MongoDB Server version

> **Where things stand (2026-10-10):** production runs **MongoDB 9.0.2**, the long-term release line
> (patched until 2031). It got there by **route B** below: a fresh 9.0 database built from a dump with
> `scripts/restore_mongo.sh`, because the in-place path was blocked by the kernel check. Patch releases
> within 9.0 arrive through the weekly update job ([Keeping the server up to date](Keeping-the-server-up-to-date));
> a new release line (10.0, in a few years) is a manual job: use route B again.
>
> The page keeps the full plan and record of October 2026, since the reasoning matters next time.

# The plan of October 2026: 8.2 → 8.3 → 9.0

*Drafted 2026-10-09. Rehearsed in a sandbox on the sample database and on a full copy of the production
data (page-for-page identical to production at every step); not yet run in production.*

## Why

- Production runs **MongoDB 8.2.9**. **8.2 reached end of life on 2026-07-31**, and its last patch,
  8.2.12, came out in July. Production also misses the security fixes in 8.2.10 to 8.2.12. The
  `mongo:8.2` Docker image is no longer updated: its image has 1 critical and 270+ high findings
  (mostly in the bundled Go database tools), which the maintained images have fixed.
- **Target: MongoDB 9.0** (released 2026-09-28, supported until 2031-10-31).
- **MongoDB requires going through 8.3**: "you must be running a 8.3 or 8.0 release" to upgrade to
  9.0, and minor releases can't be skipped. Each step is a binary swap, then a feature compatibility
  version (FCV) change. 8.3 is itself supported until 2029-10-31, so stopping at 8.3 for a while is safe.
- The clients are ready: pymongo 4.18 supports 9.0. No aggregation operator HySite uses is changed or
  removed in 8.3 or 9.0.

Sources: [versioning](https://www.mongodb.com/docs/manual/reference/versioning/),
[lifecycles](https://www.mongodb.com/legal/support-policy/lifecycles),
[upgrade standalone to 8.3](https://www.mongodb.com/docs/manual/release-notes/8.3-upgrade-standalone/),
[upgrade standalone to 9.0](https://www.mongodb.com/docs/manual/release-notes/9.0-upgrade-standalone/),
[9.0 compatibility changes](https://www.mongodb.com/docs/manual/release-notes/9.0-compatibility/).

## Sandbox rehearsal (done, 2026-10-09)

The whole path, twice: on the sample database (`compose.test.yaml`), then on a **full copy of the
production database** (201,555 documents, dumped with the read-only user and restored into a local 8.2
container by `scripts/backup_mongo.sh`). After every step: the 27 smoke tests, and a capture of 41
pages and API responses (every frontend page, every API endpoint, every catalog selected, a 1000-star
list, the table and its CSV export) compared with the same capture from the site
on the production database.

| Step | Server | FCV | Smoke tests | Pages vs. production | Swap time |
|---|---|---|---|---|---|
| Start, as production | 8.2.12 | 8.2 | 27/27 | 41/41 identical | |
| Swap binaries | 8.3.11 | 8.2 | 27/27 | 41/41 identical | 6 s |
| Set FCV 8.3 | 8.3.11 | 8.3 | 27/27 | 41/41 identical | 8 ms |
| Swap binaries | 9.0.2 | 8.3 | 27/27 | 41/41 identical | 6 s |
| Set FCV 9.0 | 9.0.2 | 9.0 | 27/27 | 41/41 identical | 7 ms |

"Swap time" is from `docker compose up -d mongo-db` to the container reporting healthy on the full
data; the website kept answering through it (pymongo reconnects).

Also tested on the full copy:
- **Rollbacks work before each FCV change:** 8.3 binaries back to 8.2 (FCV 8.2), and 9.0 back to 8.3
  (FCV 8.3), each with all tests and pages identical, then forward again.
- **A downgrade after the FCV change is refused:** 8.3 binaries on FCV 9.0 data exit with "Wrong mongod
  version" (exit code 62), the data is untouched, and 9.0 starts again normally. The same happens for
  8.2 straight to 9.0. Safe, but it would be an outage in production, which is why each FCV step is the
  point of no return and gets its own backup.
- The 9.0 per-query memory limit (the larger of 1 GB or 20% of memory) did not affect the largest
  request the site can make: "Load All" rows with 42 elements, all names, errors and stellar
  properties (the request from issue #43) returned all 14,086 rows (691 MB of HTML) in 8 seconds on
  9.0 with FCV 9.0, on a machine with 31 GB. See the memory check below for the server.

## Changes made in the repository (October 2026)

1. **The weekly update job never changes MongoDB's release line.** HyRoute's `update/update.sh` compares
   the `MONGO_VERSION` of the running `mongoDB` container with the new image's; if the major.minor
   differs it does not deploy, records `mongo_version_blocked` and sends the alert email. Patch updates
   within a line (9.0.2 → 9.0.4) continue weekly. So the `mongo:` tag in `compose.yaml` changes only as
   part of the procedure below; the guard is a safety net against an accidental change.
2. **The MongoDB healthcheck works now.** The old one (`echo … | mongosh` in exec form) never ran
   mongosh and always passed. The new one pings through mongosh and, when `/etc/mongod.conf` requires
   TLS (production), connects with TLS. Tested with TLS disabled and with a self-signed certificate.
3. **`scripts/backup_mongo.sh`** copies the database into a local MongoDB container (see below).
   There was no backup procedure in the repository before.
4. The Python minor-version pins in `compose.yaml` now say that moving to a new minor version is the
   yearly manual decision.

## Before the upgrade

1. **Check the server's kernel:** `uname -r`. MongoDB 8.x and 9.0 crash at start on Linux kernels 6.19
   and newer unless restartable sequences are turned off for the process (MongoDB tracker
   SERVER-121912; the allocator built into mongod is the cause). The official images already do this:
   `mongo:8.2.12`, `8.3.11` and `9.0.2` all set `GLIBC_TUNABLES=glibc.pthread.rseq=0`, and the
   rehearsal ran on kernel 7.0.14 without trouble. So nothing to change, but if the server's kernel is
   6.19 or newer and MongoDB fails to start after an image update, that setting is the first thing to
   check (`docker image inspect <image> --format '{{.Config.Env}}'`).
2. **Check the FCV** (needs an admin user; the read-only users can't run it):
   ```js
   db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})   // expect "8.2"
   ```
3. **Check free disk space and memory on the server:** each backup is a dump (about 1 GB) plus the
   local copy's volume (about 2.5 GB with indexes), and the images are 1.1 to 1.4 GB each. On memory:
   9.0 limits each query to the larger of 1 GB or 20% of memory, so a server with less than 5 GB gets
   the 1 GB limit; the largest query the site makes passed in the rehearsal, but check `free -g`.
4. **Full-data rehearsal:** done in the sandbox (above). To repeat it, run `scripts/backup_mongo.sh`
   on any machine with Docker and the read-only `.env`, then do the steps below against the
   `hysite-backup` container instead of production.
5. **Tell collaborators and students** who read the database directly when it will be unavailable.
   Each binary swap took the database down for about 6 seconds in the rehearsal; allow a few minutes.

## The upgrade (on the server)

Run from the repository directory. This is done before the weekly update job is installed (wiki page
"Upgrade sequence, October 2026"), so the MongoDB image comes straight from the `mongo:` tag in
`compose.yaml`; there is no `versions.env` yet. If the job is installed later, stop it for the duration
(`sudo systemctl stop site-update.timer`) and let it resolve the new line on its next run.

**Step 1: back up (8.2)**
```bash
scripts/backup_mongo.sh before-8.3
```
This dumps `public` and `metadata` with the website's `.env` credentials into `mongo/backups/before-8.3/`
and restores them into a local `hysite-backup` container (its own volume, port 127.0.0.1:27018, the same
image line as `compose.yaml`, admin password in `mongo/backups/backup.env`). The database stays up. The
copy is the rollback source: to roll back later, point `.env` at the copy, or `mongorestore --drop` the
dump folder into production with the image of the step you are returning to. MongoDB's own user
accounts (the `admin` database) are not in the copy, which is fine: they are not changed by the upgrade.

**Step 2: 8.2 → 8.3 binaries**
1. Set `${MONGO_IMAGE:-mongo:8.3}` in `compose.yaml`; commit, push, and `git pull --ff-only` on the server.
2. Run `docker compose pull mongo-db && docker compose up -d mongo-db` (about 6 seconds of downtime in
   the rehearsal), then `python3 scripts/smoke_test.py http://localhost`.
3. Check that `db.version()` is 8.3.x and the FCV is still "8.2".

If anything is wrong: switch back to `mongo:8.2` and repeat 2 (the data is still 8.2 compatible at this
point; tested in the rehearsal).

**Step 3: FCV 8.3**, after the site has run normally on 8.3 binaries (an hour, or a day):
```js
db.adminCommand({setFeatureCompatibilityVersion: "8.3", confirm: true})
```
Then run the smoke tests. Rollback after this point: restore the `before-8.3` copy with the 8.2 image.

**Step 4: back up again (8.3)**
```bash
scripts/backup_mongo.sh before-9.0
```

**Step 5: 8.3 → 9.0 binaries.** As step 2, with `mongo:9.0`. Check that the version is 9.0.x and the FCV is "8.3".
If anything is wrong, switch back to `mongo:8.3`.

**Step 6: FCV 9.0**, after a burn-in period (a few days to a week):
```js
db.adminCommand({setFeatureCompatibilityVersion: "9.0", confirm: true})
```
Rollback after this point: restore the `before-9.0` copy with the 8.3 image.

**Afterwards:**
- Keep both backups until FCV 9.0 has run for a few weeks. The `hysite-backup` container can be stopped
  (`docker stop hysite-backup`); the dump folders are the long-term copies.
- `compose.yaml` now follows `mongo:9.0`. When the weekly update job is installed later, it keeps
  production on the newest 9.0.x patch and refuses any other line.
- Note what the upgrade needed (time, downtime, surprises) for the automation decision in the wiki page
  "Upgrade sequence, October 2026".


## Kernel check (2026-10-10)

The first production attempt failed: `mongo:8.3` (8.3.11) exited at startup with
`MongoDB cannot start: Linux kernel versions 6.19 and newer has a known incompatibility with this version
of MongoDB. See SERVER-121912`, and the site was down until `mongo:8.2` was put back (about 12 minutes;
the data files were never opened by 8.3, so the rollback was a plain image swap).

What the tickets say (SERVER-121912, SERVER-125742, SERVER-136272, docker-library/mongo#765):

- Kernel 6.19 changed the `rseq` interface; MongoDB's bundled tcmalloc misused it and crashed. MongoDB
  answered with a startup check that refuses to run on 6.19 and newer: 8.0.28+, 8.3.x and 9.0.x have it;
  8.2.12 does not (8.2 is a rapid release that stopped getting updates in July 2026).
- SERVER-125742 (in 8.0.30, 8.3.9, 9.0.x) relaxes the check for kernels **7.0.14 and later, and 7.1.0
  and later**, which carry the upstream fix. Kernels 6.19 through 7.0.13 stay blocked, in every current
  image: 8.0.32, 8.3.11, 9.0.2 (tags checked 2026-10-10).
- The check reads the kernel version string. A distribution kernel that reports `7.0.0-NN` is blocked even
  if the distribution backported the fix (SERVER-136272 is exactly that: Ubuntu 26.04.1, kernel
  7.0.0-38). The sandbox's kernel is 7.0.14, which is why the rehearsal never saw the check.
- Unofficial workaround seen in the threads: `GLIBC_TUNABLES=glibc.pthread.rseq=1` in the container's
  environment (one confirmation, no explanation of why it is safe). Not tested here; the sandbox kernel
  cannot reproduce the block.

**The server's kernel is `7.0.0-1014-aws`** (checked 2026-10-10): Ubuntu's AWS kernel, which reports
7.0.0 for the life of the release whatever fixes Ubuntu backports. So the check will refuse 8.3 and 9.0
on this server until Ubuntu ships a kernel whose version string is 7.0.14+ or 7.1+ (a later point
release's HWE kernel), or MongoDB changes the check.

What the `rseq=1` setting does, verified in the sandbox on `mongo:8.3` (8.3.11): the image's own
default is `GLIBC_TUNABLES=glibc.pthread.rseq=0`, which hands rseq to the allocator, and
`serverStatus().tcmalloc.usingPerCPUCaches` is `true`. With `glibc.pthread.rseq=1`, glibc keeps rseq,
the allocator starts without per-CPU caches (`usingPerCPUCaches: false`), and the rseq code that the
kernel broke is never used. The whole site ran on 8.3.11 that way in the sandbox test stack, 29/29
smoke checks. The cost is a slower allocator path; for a 2 vCPU server with one busy database it is
not going to show. `compose.yaml` (main `59fb859`) exposes it as `MONGO_GLIBC_TUNABLES` in `.env`;
the default stays the image's value.

What is not verified: whether the startup check itself passes with `rseq=1` on a blocked kernel. The
source of the check was not found in the files read (it is not in `mongod_main.cpp`,
`startup_warnings_mongod.cpp` or `processinfo_linux.cpp` of v8.3); one community report says `rseq=1`
starts on a blocked kernel, another project (railway mongo-ha) ships exactly this and says the
check stays in place but passes. The sandbox kernel (7.0.14) cannot reproduce the refusal.

Ways forward:

1. **Kernel 7.0.14+ or 7.1+ on the server** (`apt` upgrade and reboot, or the HWE kernel), then the
   same 8.3 → 9.0 procedure. Clean, but a reboot of the shared VM, and only if the distribution ships a
   kernel whose version string passes the check.
2. **Stay on 8.2.12 for now.** It runs; its risk is no more patches. Revisit when the kernel moves.
3. **The `rseq=1` setting on 8.3, tried on the server with the rollback ready.** The risk is bounded:
   if the check still refuses, the container loops exactly as on 2026-10-10 and the data files are
   untouched (FCV still 8.2), so `MONGO_IMAGE=mongo:8.2 docker compose up -d mongo-db` ends it in
   about a minute if someone is watching. If it starts, the crash that the check guards against cannot
   happen, since the allocator is not using rseq. Procedure:

   ```bash
   # .env on the server: add
   MONGO_GLIBC_TUNABLES=glibc.pthread.rseq=1
   # then, with the smoke test ready in another window
   MONGO_IMAGE=mongo:8.3 docker compose up -d mongo-db
   docker logs -f mongoDB            # "Waiting for connections" = started; the "cannot start" line = refused
   ```
   Then `docker compose ps` healthy, smoke test, and from an admin `mongosh`:
   `db.serverStatus().tcmalloc.usingPerCPUCaches` must be `false`. Continue with the FCV steps of the
   plan only after that. Keep the setting for 9.0 as well, until the kernel passes the check.

The `mongo_line_unchanged` guard in the update job is unrelated to this: it would have refused the line
change anyway; the manual procedure is where the check bit.

## Route B: a fresh 9.0 database from a dump (prepared and rehearsed 2026-10-10)

Instead of 8.2 → 8.3 → FCV → 9.0 → FCV in place, build a new 9.0 data directory from a dump and swap
directories. No intermediate version, no feature compatibility steps, no waiting periods, and the 8.2
data directory stays untouched as the rollback. Two scripts on `main` (`b8185d3`):

- `scripts/backup_mongo.sh <name> --dump-only --users`: the dump, now including the admin database
  (every user with roles, password hashes and IP restrictions). Needs root on the source.
- `scripts/restore_mongo.sh <name> --image mongo:9.0 --data-dir mongo/data-9.0`: starts a temporary
  9.0 on the empty directory, restores the data, restores the users the way mongorestore does
  internally (mongorestore's own user restore fails with 8.x dumps: they no longer carry the
  "authSchema" document it looks for), prints version, FCV, counts and users, and the cut-over
  commands. Nothing running is touched.

Rehearsal in the sandbox on the full production copy, with test users added (one with IP
restrictions): dump 2 s locally, restore 26 s, result 9.0.2 at FCV 9.0, every collection count equal
to the source, the users log in with their passwords, the IP-restricted user is refused from an
unlisted address, and the whole site on that database passes 29/29 smoke checks with all 40 captured
pages byte-identical to the live site. The 9.0 container ran with `glibc.pthread.rseq=1`
(per-CPU caches off), as it must on the server.

Still needed on the server: 9.0 has to start on the blocked kernel, so `rseq=1` is required and
untested there (see "Kernel check"). If 9.0 refuses even with it, the script says so and nothing has
changed.

### On the server

```bash
# 0. guard: compose.yaml's default is mongo:8.3 since ae9a767. Until the cut-over, any
#    "docker compose up" without MONGO_IMAGE=mongo:8.2 recreates MongoDB with 8.3 and fails again.
#    Put this in .env now:
MONGO_IMAGE=mongo:8.2
MONGO_GLIBC_TUNABLES=glibc.pthread.rseq=1

# 1. the scripts are on main:
git pull --ff-only && git submodule update --init --recursive

# 2. the dump, with users. The site keeps running. Nothing must write to the database between this
#    dump and the cut-over (the site only reads; make sure the update job is not running:
#    systemctl status site-update.service).
scripts/backup_mongo.sh before-9.0 --dump-only --users
#    "not authorized" means the user in .env is not root: put a root user's settings in a file
#    (MONGO_HOST, MONGO_USERNAME, MONGO_PASSWORD, CLIENT_TLS=true), chmod 600, and run with
#    BACKUP_ENV_FILE=that-file scripts/backup_mongo.sh before-9.0 --dump-only --users

# 3. the new database (about a minute); compare the counts with the dump's and the users with
#    production's list. "did not start" = the kernel check; then stop here, nothing has changed.
scripts/restore_mongo.sh before-9.0 --image mongo:9.0 --data-dir mongo/data-9.0

# 4. cut-over, a few seconds of downtime
docker compose stop mongo-db
mv mongo/data mongo/data-8.2 && mv mongo/data-9.0 mongo/data
MONGO_IMAGE=mongo:9.0 docker compose up -d mongo-db
docker compose ps mongo-db          # healthy
python3 scripts/smoke_test.py http://localhost

# 5. IMMEDIATELY: MONGO_IMAGE=mongo:9.0 in .env. Any "docker compose up" before that recreates MongoDB
#    with 8.2 against the 9.0 data directory, which refuses to start (exit 62; happened 2026-10-10,
#    a few minutes of outage). A restart does not fix it; "up -d mongo-db" after the .env change does.
#    Then the default in compose.yaml, commit, push.
#    Keep mongo/data-8.2 a few weeks, then delete it. The hysite-backup container stays at 8.2.
```

Rollback at any point after step 4:
```bash
docker compose stop mongo-db
mv mongo/data mongo/data-9.0 && mv mongo/data-8.2 mongo/data
MONGO_IMAGE=mongo:8.2 docker compose up -d mongo-db
```



## Earlier upgrade: 8.0 → 8.2 (2025)

The in-place procedure as it was done before the kernel check existed. Kept for reference.

To upgrade, we need to set the `featureCompatibilityVersion` appropriately. 

# Upgrade example: 8.0 to 8.2.3
 
We need to set `featureCompatibilityVersion` to 7.0-8.0 to upgrade to 8.1, 8.2, or 8.3 and perform some restarts. This allows us to gradually perform the upgrades.  Here is the documentation I used: https://www.mongodb.com/docs/upcoming/release-notes/8.2-upgrade-standalone/#std-label-8.2-upgrade-standalone.

I used MongoDB Compass to open the MongoDB shell (command-line interface). From there, I can get a set of system values on the running system.

The version that is running is given with:

```
> db.version()
< 8.0.17
```

The compatibility has been set since we started this database. We can see the compatibility version with: 
```
> db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})
< { featureCompatibilityVersion: { version: '7.0' }, ok: 1 }
```

To upgrade to 8.2, we must first set the compatibility version to 8.0, which matches the current version.

```
> db.adminCommand( { setFeatureCompatibilityVersion: "8.0", confirm: true } )
< { ok: 1 }
```

Then I need to restart the Docker container on the website.

```
cd HySite
docker compose restart mongo-db
```

Next, I will need to update the MongoDB version in the compose.yaml file. 


This is now up-to-date.

```
> db.version()
< 8.2.3
> db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})
< { featureCompatibilityVersion: { version: '8.2' }, ok: 1 } 
```

Also, we have pinned the server at the minor release version 8.2. From this, we understand that updates need to be applied manually.
