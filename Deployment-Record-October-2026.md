# Deployment Record, October 2026

*For the deployment session of the weekend of 2026-10-10. Amend as we go: tick the boxes, add what
happened. This is also the record for the automation decision (wiki page "Upgrade sequence, October 2026").*

Branch to deploy: `main`. Server: the Ubuntu AWS VM behind the HTTPS wrapper. Database: MongoDB
8.2.9 in the `mongoDB` container, to become 9.0.

## A. Before the session (Mac and sandbox)

- [x] Review the commits on `main` since the last deploy (`git log <deployed commit>..main`).
      Done 2026-10-10 (owner); `main` is at `6ec930e`, 33 commits past `main` (`f83c5f7`). Found during
      the review and fixed on `main`: the API crashed at start with two workers (static-file copy
      race, now done once in `docker-entrypoint.sh`); the "table too large" footer links the CSV download.
- [x] **HyRoute** (the HTTPS edge) has its own branch to merge and deploy: `claude/edge-hardening` at
      `248224f` (HSTS, nginx:alpine, 4 MB bodies, timeouts, reloads instead of restarts, a `mongo_ssl`
      volume). Review: `security-review/2026-10-10-hyroute-review.md`. **Deploy HyRoute before HySite**
      (section C0): HySite's `compose.yaml` now mounts the `hyroute_mongo_ssl` volume into MongoDB.
- [ ] `git push origin main`.
- [ ] Which branch does the server check out? If `main`, decide whether to merge `main` into `main`
      first or point the server at `main`.
- [x] Python 3.15: is `python:3.15-alpine` on Docker Hub? (`docker buildx imagetools inspect python:3.15-alpine`)
      **Not on 2026-10-10** ("not found"). Section E is skipped this time; `claude/python-3.15` stays unmerged.
      If yes: set both `BASE_IMAGE` defaults in `compose.yaml` to `python:3.15-alpine`, run the test stack
      (section F) in the sandbox, commit. Both services passed on `3.15-rc-alpine` on 2026-10-09.
      **Done 2026-10-30:** `python:3.15-alpine` (3.15.2) is on Docker Hub. Both services built and tested on
      the test stack in the sandbox: 29/29 smoke checks, all 45 captured pages and API responses identical to
      the same code on `python:3.14-alpine` (3.14.10). Merged into `caleb/build` (`claude/python-3.15`); the
      weekly update job deploys it after the merge to `main`.
- [x] Baseline of the live site, from the sandbox: smoke test and page capture of https://hypatiacatalog.com
      (section F). Keep the capture file; it is the "before" for every comparison below.
      Done 2026-10-10 12:05 sandbox time: `captures/2026-10-10-before-deploy.json` (40 pages,
      186 MB) and `2026-10-10-smoke-before-deploy.txt`: **25 of 29**. The four failures are the bugs that
      `main` fixes, so they double as the after-deploy check: the two `graph.load` POSTs (a large
      catalog selection and a long star list) return 500 on the live site; `graph_targets.load` has no plot
      and `table.load` lacks "38 Vir" because those two POSTs failed first. Expect 29/29 after section C.
- [ ] Sandbox: `sbx ports claude-HySite --publish 8080:80` on the Mac if the dev stack is wanted in a browser.

## B. On the server: look before touching anything

Record the answers here.

- [x] `uname -r` (kernel): **`7.0.0-1014-aws`** (2026-10-10), a blocked version string. **This decides whether 8.3/9.0 can start at all** (learned the hard way,
      section D): MongoDB 8.0.30+, 8.3.9+ and 9.0.x exit at startup on kernels 6.19 up to 7.0.13 and
      allow 7.0.14+ and 7.1+. 8.2.12 has no such check. The sandbox's kernel is 7.0.14, which is why
      the rehearsal passed.
- [ ] `free -g` (memory): ______. The deploy adds a second gunicorn worker per service: about +350 MB
      (API) and +200 MB idle, up to +1 GB on the largest table (frontend). MongoDB 9.0 limits a query
      to the larger of 1 GB or 20% of memory.
- [ ] `df -h` (disk): ______. Needed: images (3 MongoDB images about 1.3 GB each, two Python images),
      two database dumps (about 1 GB each), the backup container's volume (about 2.5 GB).
- [ ] `docker version`, `docker compose version`: ______.
- [ ] Repository: `git status`, `git branch --show-current`, `git log -1 --format=%H` → the deployed commit: ______.
      Local changes on the server? ______.
- [ ] `.env` on the server (do not paste secrets here): `COMPOSE_PROFILES=db,api`? `DEBUG=false`?
      `READ_ONLY`? `RESTART_POLICY=always`? `DATABASE_TYPE` (deploy)? MongoDB user used by the site: ______.
- [ ] Running images: `docker compose images` → ______.
- [ ] MongoDB, in `mongosh` as an admin user: `db.version()` → ______; FCV →
      `db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})` → ______ (expect "8.2").
- [ ] Anyone to warn? Collaborators and students who read the database directly; the NASA Exoplanet
      Archive's weekly cache (when does it run?).

## C0. HyRoute (the HTTPS edge) first

From the HyRoute directory on the server, after `claude/edge-hardening` is merged into HyRoute's `main`.

- [ ] `git pull --ff-only`. Commit: ______.
- [ ] If `.env` has `NGINX_IMAGE`, it now wins over the default `nginx:alpine`; leave it unset to follow
      the tag (the update job, once installed, sets it in `versions.env`).
- [ ] `docker compose config -q` (the config is read-only in the container now; `nginx -t` runs at start).
- [ ] `docker compose pull nginx && docker compose up -d nginx`. The image changes from `nginx:latest`
      (Debian) to `nginx:alpine`. Downtime: a few seconds. ______
- [ ] `bash/restart.sh` once: reloads nginx, fills the new `hyroute_mongo_ssl` volume (`docker volume ls`
      shows it), and tries MongoDB's `rotateCertificates` with the root credentials from the container's
      environment. If that prints an authentication error it restarts MongoDB instead, which is fine today
      because the files are the same ones MongoDB already runs with. Output: ______.
- [ ] From the sandbox: `curl -sI https://hypatiacatalog.com/ | grep -iE "server|strict"` → `server: nginx`
      with no version, and the `strict-transport-security` header. `https://hypatiacatalog.com/robots.txt`
      no longer 404 from the edge (the app answers now).
- [ ] The systemd units need no change (same script paths). `systemctl status cert_restart.path`.

## C. Deploy `main` (code, images, packages)

From the repository directory on the server. Time each step and note it.

- [ ] Keep what runs now, for rollback:
  ```bash
  for image in hysite-django-api hysite-web-to-py; do docker tag $image:latest $image:previous; done
  git log -1 --format=%H > .previous_commit
  ```
- [ ] Database backup (the site stays up): `scripts/backup_mongo.sh before-deploy` → dump folder and
      the `hysite-backup` container. Note the time: ______ and the counts it prints.
- [ ] `git pull --ff-only` (or fetch and check out the chosen branch). Commit now: ______.
- [ ] `docker compose pull` (nginx and MongoDB at their tags; MongoDB moves to 8.2.12 within the line).
- [ ] `docker compose up -d --build --remove-orphans`. Build time: ______. Downtime: ______ (MongoDB's
      container is recreated for the 8.2.12 patch and for the new `hyroute_mongo_ssl` mount, a few seconds).
      If compose stops with "external volume hyroute_mongo_ssl not found", section C0 was skipped.
- [ ] `docker compose ps`: all up, `mongoDB` **healthy** (the healthcheck works now; "unhealthy" means
      the TLS check failed: `docker inspect mongoDB --format '{{json .State.Health.Log}}'`).
- [ ] `docker logs frontend-web2py | grep "Booting worker"` → 2 workers; same for `backend`, and
      `docker logs backend | grep -c "Copied static files"` → 2 (once per directory, not once per worker).
- [ ] `python3 scripts/smoke_test.py http://localhost` → 29/29.
- [x] From the sandbox: smoke test and page capture of https://hypatiacatalog.com, compared with the
      baseline. Expected differences only: the table footer text, the hidden `toggle_vars` field and one
      script line on the three plot pages, nginx headers. Anything else: ______.
      **Done 2026-10-10, after the submodule fix: smoke 29/29** (`captures/2026-10-10-smoke-after-deploy.txt`);
      capture `2026-10-10-after-deploy.json`, comparison `2026-10-10-compare.txt`. All 40 pages differ in
      headers (HSTS, nosniff, Referrer-Policy added; `X-Powered-By: web2py` gone); 22 differ in body, all
      explained: Bokeh 3.9.0 → 3.10.0 from the rebuild (one script line on every page, the version string in
      every plot); the `toggle_vars` field and script line on launch/hist/targets (#40); the table footer
      now says "of N rows" (#43); the CSV/TSV downloads have every row (6,508 more lines) instead of 1000
      (#43); the two `graph.load` POSTs that returned 500 before now return plots, and the pages captured
      after them (targets plot, star-list table) show data instead of the failure. Nothing unexpected.
- [x] **What went wrong on the first `up`:** the frontend crash-looped with `ModuleNotFoundError: No module
      named 'cgi'`. Cause: `git pull` does not update the web2py submodule, so the image was built from
      the old web2py (v3.0.11, which imports `cgi`, removed in Python 3.13) with the new requirements
      (no `legacy-cgi`). Fix: `git submodule update --init --recursive`, then `docker compose up -d --build`.
      The site returned 502 from the edge meanwhile (a few minutes). **Add to the manual procedure and
      the wiki: pull and submodule update always go together** (the update job already does both).
- [ ] In a browser: Target Lists after a scatter change (#40); a large table's download has every row
      and the footer points to the downloads (#43); "Load All" on the default table still works;
      plot settings change the plot (#32).
- [ ] `docker stats --no-stream`: memory per container: ______.
- [ ] If anything is wrong, rollback (section G).

## D. MongoDB 8.2 → 9.0 (wiki page "MongoDB Upgrade Plan")

**Changed 2026-10-10 evening: route B.** The in-place path failed at its first step (kernel check,
below). The owner chose to build a fresh 9.0 database from a dump instead: `scripts/restore_mongo.sh`,
rehearsed in the sandbox, procedure in the plan's section "Route B". The in-place steps below are kept
as the record of the attempt. **Guard first:** `compose.yaml` now defaults to `mongo:8.3` (`ae9a767`), so
`MONGO_IMAGE=mongo:8.2` must be in the server's `.env` until the cut-over, or any `compose up` breaks
MongoDB again.

- [ ] `.env`: `MONGO_IMAGE=mongo:8.2` and `MONGO_GLIBC_TUNABLES=glibc.pthread.rseq=1`.
- [ ] merge `main` (`02ad55b`) into `main`; `git pull --ff-only && git submodule update --init --recursive`.
- [x] `scripts/backup_mongo.sh before-9.0 --dump-only --users`: the .env user is root, so no extra file.
      public 780M, metadata 172M, admin 24K (5 users).
- [x] `scripts/restore_mongo.sh before-9.0 --image mongo:9.0 --data-dir mongo/data-9.0`: 18:37:58 to
      18:38:12 UTC for the restore itself (about 25 s), plus the image pull. **9.0.2 started on kernel
      7.0.0-1014-aws with `glibc.pthread.rseq=1`**, per-CPU caches off. Every count equal to the dump. Users:
      all five production users, with their roles and IP restrictions.
- [x] Cut-over at about 18:40 UTC: stop 0.2 s, two renames, start 0.3 s; healthy within seconds. From the
      sandbox: the IP-restricted read-only user connects to 9.0.2 and sees 14,085 stars; smoke test **29/29**
      (`captures/2026-10-10-smoke-mongo-9.0.txt`); 40-page capture **identical** to after-reboot.
      Site downtime: a few seconds.
- [x] `compose.yaml` default is `mongo:9.0` (main, claude/mongo-9.0-default). **Still to do on the
      server:** `MONGO_IMAGE=mongo:9.0` in `.env` (or remove the 8.2 line once the new default is pulled);
      keep `MONGO_GLIBC_TUNABLES=glibc.pthread.rseq=1` until the kernel passes the check; keep
      `mongo/data-8.2` a few weeks; the `hysite-backup` container stays at 8.2.

### The in-place attempt (record)

Decide first how long to wait between the binary swap and the FCV step: the plan says an hour to a day
for 8.3 and a few days for 9.0; a single-session compression is possible since the full-data rehearsal
passed every step, but each FCV step is the point of no return. Decision: ______.

- [ ] Backup is current (section C) or run `scripts/backup_mongo.sh before-8.3` now.
- [ ] `compose.yaml`: `${MONGO_IMAGE:-mongo:8.3}`; commit, push, `git pull --ff-only` on the server.
- [x] `docker compose pull mongo-db && docker compose up -d mongo-db`. Downtime: ______ (6 s in the rehearsal).
      **2026-10-10 17:43 UTC: FAILED. `mongo:8.3` (8.3.11) refused to start, restart loop, site down**
      (smoke test 14/29, every database page a 500) until the rollback at about 17:55:
      `MONGO_IMAGE=mongo:8.2 docker compose up -d mongo-db` → 8.2.12 back on the untouched data files,
      smoke test 29/29. The log line:
      `MongoDB cannot start: Linux kernel versions 6.19 and newer has a known incompatibility with this
      version of MongoDB. See SERVER-121912`. Section B's kernel note was wrong: this is a hard startup
      check, not a tunable. See "MongoDB Upgrade Plan", section "Kernel check (2026-10-10)". The 8.3 and
      9.0 steps below are on hold until the server's kernel passes the check.
- [ ] `mongosh`: `db.version()` → 8.3.x; FCV still "8.2". Smoke test 29/29. `mongoDB` healthy.
- [ ] Wait (decision above). Then `db.adminCommand({setFeatureCompatibilityVersion: "8.3", confirm: true})`.
      Smoke test.
- [ ] `scripts/backup_mongo.sh before-9.0` (restores over the `hysite-backup` container; the
      `before-8.3` dump folder stays on disk).
- [ ] `compose.yaml`: `mongo:9.0`; commit, push, pull; `docker compose pull mongo-db && docker compose up -d mongo-db`.
      Downtime: ______. `db.version()` → 9.0.x; FCV "8.3". Smoke test. Page capture compared with the
      baseline: identical except the expected differences.
- [ ] Wait (decision above). Then `db.adminCommand({setFeatureCompatibilityVersion: "9.0", confirm: true})`.
      Smoke test. Page capture.
- [ ] Rollback points: before each FCV step, the previous image starts on the data (tested); after an
      FCV step, restore the matching dump folder into the previous image (section G).

## E2. Frontend to Python 3.14 (2026-10-10, instead of 3.15)

The owner's decision: both services on 3.14 today, 3.15 another time. `main` sets the frontend's
default to `python:3.14-alpine` (backend already 3.14). Sandbox test on the production copy: Python
3.14.8, smoke 29/29, 40 pages identical. On the server, after merge and pull:

- [x] Deployed 2026-10-10 about 18:55 UTC. **Outage of a few minutes on the way:** the compose up
      recreated MongoDB too, from the `.env` line that still said `MONGO_IMAGE=mongo:8.2`, and 8.2.12
      refused the 9.0 data directory ("Invalid feature compatibility version value 9.0", exit 62, no
      data touched). A container restart cannot fix that (same image); the fix was `.env` →
      `MONGO_IMAGE=mongo:9.0` and `docker compose up -d mongo-db`. Lesson for the procedure: change the
      `.env` image line in the same breath as the cut-over, before anything else runs compose up.
- [x] After the fix, from the sandbox: MongoDB 9.0.2 with 14,085 stars, smoke **29/29**
      (`captures/2026-10-10-smoke-frontend-3.14.txt`), 40 pages **identical** to the 9.0 capture.
- [x] `docker exec frontend-web2py python --version` → Python 3.14.8 (confirmed by the owner).
- [ ] Rollback: `docker tag hysite-web-to-py:previous hysite-web-to-py:latest` if tagged first, or
      `FRONTEND_BASE_IMAGE=python:3.13-alpine docker compose up -d --build web-to-py`.

## E. Python 3.15 (only if the image exists; otherwise next time)

- [ ] `compose.yaml` already updated and tested in the sandbox (section A); pull, then
      `docker compose up -d --build` for `django-api` and `web-to-py`. Build time: ______.
- [ ] Smoke test; page capture compared with the baseline; `python --version` in both containers.
- [ ] Rollback: `git revert` the compose change and rebuild, or the `:previous` images.

## F. Test commands (sandbox or server)

```bash
# the whole site on the sample database, no production access (27+ checks; on the server, needs port 8081 free)
COMPOSE_PROJECT_NAME=hysite-test COMPOSE_FILE=compose.yaml:compose.test.yaml COMPOSE_ENV_FILES=test.env \
    docker compose up -d --build && python3 scripts/smoke_test.py http://localhost:8081
COMPOSE_PROJECT_NAME=hysite-test COMPOSE_FILE=compose.yaml:compose.test.yaml COMPOSE_ENV_FILES=test.env \
    docker compose down --volumes

# the live site
python3 scripts/smoke_test.py https://hypatiacatalog.com
python3 scripts/compare_pages.py capture https://hypatiacatalog.com before.json
python3 scripts/compare_pages.py capture https://hypatiacatalog.com after.json
python3 scripts/compare_pages.py compare before.json after.json
```
The live-site smoke test and capture make about 45 requests, including the largest table requests;
the HTTPS wrapper's rate limit (10 r/s, burst 60) allows it.

## G. Rollback

- Code and images (section C or E):
  ```bash
  git checkout "$(cat .previous_commit)"
  for image in hysite-django-api hysite-web-to-py; do docker tag $image:previous $image:latest; done
  docker compose up -d --no-build --remove-orphans && python3 scripts/smoke_test.py http://localhost
  ```
- MongoDB before an FCV step: put the previous `mongo:` tag back in `compose.yaml` and `docker compose up -d mongo-db`.
- MongoDB after an FCV step: stop the site's use of the database, start the previous image on an empty
  data directory, and `mongorestore --drop` the matching dump folder (`mongo/backups/before-8.3` or
  `before-9.0`) into it; or point `.env` at the `hysite-backup` container (port 27018, no TLS) as a stopgap.

## H. Wiki changes (drafts in `wiki-drafts/`)

- [ ] "MongoDB Upgrade Plan": add what happened (times, downtime, the FCV wait decision); then it becomes
      the record and the procedure for 9.0 → 10.0.
- [ ] "Upgrade sequence, October 2026": tick the upgrades done; fill in the automation questions.
- [ ] "Keeping HySite Up to Date": mark the update job as **not yet installed**; it is the plan for after
      this session. Update the Python version line (3.14 → 3.15 if done) and the MongoDB line (9.0).
      The job now also recreates the edge nginx with the tested image (`HYSITE_EDGE_COMPOSE`); until the
      job is installed the edge image only changes by hand (HyRoute README, "The NGINX image").
- [ ] A short "Running HySite" note if none exists: the manual deploy and rollback commands (section C
      and G), the backup script, the test stack.
- [ ] README: version mentions, if any are added.

## I. Afterwards

- [ ] GitHub: close #32 (web2py upgrade, deployed), #40, #43; comment on #46 (two workers, timeouts;
      the 400 for long names did not reproduce, ask for an example request).
- [ ] Keep the `before-8.3` and `before-9.0` dumps and the `:previous` images for a few weeks, then
      `docker image prune`.
- [ ] `docker stop hysite-backup` when the copy is no longer needed (its volume stays).
- [ ] Record what each step needed in "Upgrade sequence, October 2026", then plan the update job session.
- [ ] Sandbox: the case study notes for LIGO (the sandbox case-study notes).

## J. The update job (installed 2026-10-10, same evening)

The owner chose to install it right after the manual upgrades. Setup as in "Keeping HySite Up to Date":
`hysite_updater` user (created from Compass), `/etc/hysite/update.env`, `install.sh`. Email (msmtp) not set
up yet. Two runs by hand:

- 19:27 UTC, first run: record step failed (`Authentication failed`: the password in `update.env` had
  stray characters from an editor exit; the job carries on with a warning), then resolved versions,
  tested on the sample stack and **deployed**: every image pinned to a digest, lock files written,
  all containers recreated once. Exit status 1 only because the run was not recorded.
- 19:34 UTC, second run after fixing the file: recorded, "unchanged", 16 s.
- From the sandbox afterwards: MongoDB 9.0.2, 14,085 stars; smoke 29/29
  (`captures/2026-10-10-smoke-update-job.txt`); 40 pages identical to the previous capture; edge
  headers unchanged.

Still open: msmtp/SES for the failure email; delete the January leftovers under `mongo/`; keep
`mongo/data-8.2` a few weeks; `.previous_commit` from section C can go.

**2026-10-30:** the failure email works: a Gmail account with an app password, sent by `scripts/send_mail.py`
(no mail program on the server), settings `ALERT_SMTP_*` in `update.env`, tested with
`systemctl start hysite-alert@test.service`. The first attempts failed on a typo in the address (a hyphen for a
dot); Gmail rejects the login and hangs up, which the script now reports as Gmail's own reply. The
MongoDB 8.2 data directory, the dumps and the backup volume were deleted the same day.

## K. CWSite joins the update job (2026-10-30)

The CWSite page (calebwheeler.com, container `cw-nginx`, port 3333) ran a `nginx:latest` pulled once in
January 2025 and never again; an nginx advisory in late October 2026 brought it up. Changes:

- CWSite `compose.yaml` (branch `claude/update-job` in the CWSite repository): `image: ${NGINX_IMAGE:-nginx:alpine}`.
- HySite `scripts/hysite_update.sh` (branch `claude/cwsite-in-update-job` → `caleb/build`): `HYSITE_EDGE_COMPOSE`
  becomes a list, `HYSITE_NGINX_COMPOSE` (default: HyRoute and CWSite), each recreated with the tested
  `NGINX_IMAGE` and checked to be running; `HYSITE_NGINX_CHECK_URLS` lists addresses that must answer 200.
  A failure rolls everything back, those sites included. `scripts/rollback.sh` recreates them too.

Server steps, in this order:

1. In `~/CWSite`: `git pull`, merge or check out the branch, then `docker compose up --detach` (pulls
   today's `nginx:alpine`; this is the vulnerability fix, before the job ever runs).
2. `/etc/hysite/update.env`: replace the `HYSITE_EDGE_COMPOSE` line with
   `HYSITE_NGINX_COMPOSE="/home/ubuntu/HyRoute/compose.yaml /home/ubuntu/CWSite/compose.yaml"` and add
   `HYSITE_NGINX_CHECK_URLS="https://calebwheeler.com/"`. No `install.sh` needed: systemd reads the file on
   every start.
3. After `caleb/build` reaches `main`: Monday's run (or `scripts/update.sh`) recreates `cw-nginx` with the
   pinned image and checks https://calebwheeler.com/ along with the production smoke test.

**2026-10-30, later:** the CWSite page is now a Next.js site (branch `claude/nextjs` in CWSite): `next build`
exports plain files, the Dockerfile builds them with Node.js and puts them on nginx, so nothing but nginx runs.
HySite's job (branch `claude/nginx-build` → `caleb/build`) now runs `build --pull` before `up` for each
sibling compose file, so CWSite is rebuilt on the tested nginx image; for HyRoute (no build section) that is a
no-op. Server steps: merge and pull both; in `~/CWSite` run `docker compose up --detach --build` once (or
let Monday's run do it).

**2026-10-30, night:** HyRoute and CWSite deploy by `git push server main` from the owner's computer (the
server's checkouts have `receive.denyCurrentBranch=updateInstead`; no token on the server). The job (HySite
`claude/sibling-sites` → `caleb/build`) counts a new commit there as a change, builds CWSite in the test step,
and on a failed deploy resets the checkout to the commit deployed before. READMEs of both repositories say
how (CWSite `claude/nextjs`, HyRoute `claude/push-deploy`, both to push from the owner's computer).

**2026-10-31, 21:19 UTC: deployment A (administration).** `main` at `afd88f56` = the sibling-site update job
(`8ca1975`, `a9d0f2f`), web2py at upstream master `abde274d`, the `.gitignore` reorganisation. The owner pushed
CWSite (`5bf49c4`, the Next.js site) and HyRoute (`51261a4`) into the server's checkouts with `git push server
main` (ssh alias `hysite`; an old full-address remote needed `git remote set-url`), pulled HySite by hand, then
ran `scripts/update.sh`: 2 min 8 s end to end; test step 76 s with the Node image download and a 22 s CWSite
build; 29 of 29 on the sample database and on production; frontend-web2py recreated (web2py), the edge and
cw-nginx recreated; report emailed to both addresses. From the sandbox afterwards: calebwheeler.com `/` and
`/cold-brew/` 200 as Next.js pages, `/nothing/` 404 from the exported page; hypatiacatalog.com 200 with HSTS.
The plotly work (deployment B) waits for the science team's review on `claude/plotly-build`.

**2026-10-31, late: the update job moves to HyRoute (deployment D, not yet on the server).** The orchestration
(`update/update.sh` with its helpers, units, settings template, installer) now lives in HyRoute, the server's
repository, deployed by push like the sites and never self-updating; HySite keeps the tools the job calls.
Settings `/etc/hyroute/update.env` with `UPDATE_NGINX_SITES` (directories), `UPDATE_CHECK_URLS`,
`UPDATE_REPORT_EMAIL`; units `site-update.*`; state `~/HyRoute/.update/`; `update/install.sh` moves settings
and state and retires the old units. Sandbox: the four scenarios (deployed, unchanged, test_failed,
rolled_back) passed through the relocated job between 21:50 and 21:55 UTC with CWSite as the nginx site.
Server steps: deploy plan section 9.

**2026-10-31, 22:03 UTC: deployment D, first attempt.** `sudo ~/HyRoute/update/install.sh` moved the settings
and state and retired HySite's units; the test email passed; `update/run.sh` pulled HySite `99a17cc` (the
job's files removed there), tested 29 of 29, deployed, then the cold brew page check failed (404) and the
job rolled back, CWSite to `5bf49c4`. Cause: the CWSite commit on the server was a test commit ("remove the
page") made by the agent in the shared checkout while rehearsing the rollback, and pushed by the owner
within its 80-second life. The rollback also reset HyRoute's checkout to `51261a4`, removing `update/`
under the running job: no end record, no report. Fix `6ff98d1`: the job never resets its own repository.
Recovery steps: deploy plan section 9. Lesson recorded: test commits only in throwaway clones.

**2026-10-31, 22:20 UTC: deployment D live.** After the fix (`6ff98d1`, the job never resets its own
repository) was merged and pushed into the server's HyRoute checkout, `~/HyRoute/update/run.sh` ran clean:
run `2026-10-31T22-20-07Z`, 1 min 14 s, HySite `99a17cc` deployed (the HyRoute commit was the change),
29 of 29 on the sample database and on production, recorded in `hysite_ops`, report emailed. The weekly
timer is `site-update.timer`, Monday 06:17 UTC. Deployment C (CWSite's single colour scheme) is not live
yet: the server's CWSite checkout is still at `5bf49c4` after the rollback; a push of `main` (`9013c11`)
and a run remain.

**2026-10-31, 22:24 UTC: deployment C live.** After `git push server main` put CWSite at `9013c11`,
`~/HyRoute/update/run.sh` (run `2026-10-31T22-24-32Z`, 1 min 44 s) built the site with its three routes,
recreated `cw-nginx`, passed 29 of 29 on the sample database and on production, and emailed the report.
calebwheeler.com serves the single brown/mint scheme (`color-scheme: dark`) whatever the visitor's system
prefers. With this, deployments A, C and D of 2026-10-31 are complete; B (plotly) waits for the review.
