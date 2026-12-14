# Keeping the server up to date

> Installed on the production server on 2026-10-10; the weekly run is Monday 06:17 UTC. See
> [Deployment Record October 2026](Deployment-Record-October-2026) for the first runs.

HySite is designed to stay continuously up to date: Python packages, the Python base images, MongoDB
and nginx (including the HTTPS edge in the HyRoute repository and the CWSite page, which share the server) move to their newest versions every week. To keep that from breaking the website, a job on
the production server **tests the new versions before deploying them**, rolls back if production
doesn't pass its check afterwards, and records every run in the database.

The short version: **git says what to follow; the server tests, deploys and records the exact versions.**

Moving to a new Python minor version (for example 3.14 → 3.15) is a manual, once-a-year decision; see
[Moving to a new Python version](#moving-to-a-new-python-version).

## How it works

Every Monday at about 06:17 UTC, `site-update.timer` starts `site-update.service`, which runs
`update/update.sh` in the server's repository, HyRoute (the job moved there from HySite's `scripts/` on
2026-11-01; HySite keeps its own tools, which the job calls):

```
1. code       git fast-forward to origin/main
2. versions   scripts/refresh_versions.py: newest image digests + package lock files
3. changed?   nothing new since the last deploy → record "unchanged", stop
4. test       build the whole site, run it on the sample database, run the smoke tests
                 fail → put the previous versions back, record "test_failed", email, stop
5. deploy     rebuild production, recreate changed containers (old images kept as :previous),
              smoke test production
                 fail → roll back to the previous images and versions, record "rolled_back", email
6. record     every step goes to the hysite_ops.deployments collection
7. report     a summary of the run by email, if UPDATE_REPORT_EMAIL is set
8. next       while the Next.js frontend is switched on: smoke test new.hypatiacatalog.com
                 fail → record "demo_failed", email; production stands and is not rolled back
```

Production is never changed unless the tests passed, and a failed deploy undoes itself.

Step 8 runs only while the `next` profile is in the server's `.env` (see
[The Two Frontends](https://github.com/HypatiaOrg/HySite/wiki/The-Two-Frontends)). The Next.js frontend is then a container of the production
stack, built and started by step 5 with the rest, and step 8 checks its pages after production is deployed or
found unchanged, never after a rollback.

## Where the job lives

The job is part of HyRoute, the server's repository (the HTTPS edge, the domains' certificates, and now the
update job), in its `update/` directory; its state (run records, the backup of the pinned files, the lock)
is `~/HyRoute/.update/` on the server. HyRoute is private and the server holds no token for it, so the job
is deployed like the sites: a change to `update/` is pushed into the server's checkout from your computer
(`git push server main`, HyRoute's README) and the next run uses it. The job never updates itself, and
never pulls HyRoute or CWSite; it pulls HySite, the public application repository, which keeps the tools
the job calls (`scripts/refresh_versions.py`, `compose.test.yaml`, `scripts/smoke_test.py`).

## Where versions live

| What | Where | Edited by |
|---|---|---|
| Packages each service needs, **unpinned** | `backend/requirements.txt`, `frontend-web2py/requirements.txt` (git) | People |
| Image tags to follow | `compose.yaml` (git): `BACKEND_BASE_IMAGE`, `FRONTEND_BASE_IMAGE`, `NEXT_BASE_IMAGE`, `MONGO_IMAGE`, `NGINX_IMAGE`, e.g. `${BACKEND_BASE_IMAGE:-python:3.15-alpine}`, `${MONGO_IMAGE:-mongo:9.0}` | People |
| Exact image versions (tag@sha256 digest) | `versions.env` on the server (not in git) | The update job |
| The nginx sites' images (the HTTPS edge in HyRoute, the CWSite page) | Their `compose.yaml` files follow `nginx:alpine` with `${NGINX_IMAGE:-nginx:alpine}`; the job recreates each `nginx` service with the `NGINX_IMAGE` it tested and checks that the sites answer (`UPDATE_NGINX_SITES` and `UPDATE_CHECK_URLS` in `update.env`) | The update job |
| Exact package versions | `backend/requirements.lock`, `frontend-web2py/requirements.lock` on the server (not in git) | The update job |
| Every run: versions, lock files, installed packages, test results, status | `hysite_ops.deployments` in MongoDB | The update job |

Without `versions.env` (for example on a laptop), the site builds from the tags and the newest packages,
like it always has.

## Other files

| File | What it is |
|---|---|
| HyRoute `update/update.sh` | The update job |
| `scripts/refresh_versions.py` | Resolves the newest versions into `versions.env` and the lock files |
| HyRoute `update/deployments.py` | Records, lists and restores runs in `hysite_ops.deployments` |
| `compose.test.yaml`, `test.env` | Run the whole site against the sample database, next to production: the web2py frontend on port 8081, the Next.js frontend on port 8083 |
| `mongo/test_data/` | The sample database: the summary document, 30 stars and their exoplanet data |
| `scripts/make_test_data.py` | Exports the sample database (read-only) |
| `scripts/smoke_test.py` | Checks the pages, API endpoints and large requests of a running site: `smoke_test.py <url>` for the web2py frontend, `smoke_test.py next <url>` for the Next.js one |
| HyRoute `update/run.sh` | Run the update job now and follow its log |
| HyRoute `update/rollback.sh` | Roll production back by hand |
| HyRoute `update/send_alert.sh` | Emails the log when the job fails |
| HyRoute `update/send_report.py` | Emails a summary of every run, when `UPDATE_REPORT_EMAIL` is set |
| HyRoute `update/systemd/`, `update/update.env.example`, `update/install.sh` | The systemd units, the settings template, the installer |

## Everyday use (on the server)

```bash
systemctl list-timers site-update.timer          # when it runs next
systemctl status site-update.service             # how the last run ended
journalctl --unit site-update.service --invocation 0   # the last run's full log
~/HyRoute/update/run.sh                          # run the update now and follow it
~/HyRoute/update/rollback.sh --list              # recent runs from the database
```

To work with the production stack by hand, include `versions.env` so compose uses the tested versions.
Add this to `~/.bashrc` on the server:

```bash
export COMPOSE_ENV_FILES=.env,versions.env
```

### The other sites on the server: HyRoute and CWSite

The HTTPS edge (HyRoute) and the CWSite page run on the same nginx image as HySite. Their compose files
are listed in `UPDATE_NGINX_SITES` (their directories, in deploy order); each has a `compose.yaml` that names its service `nginx` and uses `${NGINX_IMAGE:-nginx:alpine}`,
HyRoute as the image, CWSite as the base of a build that puts its pages on nginx. On every run the job:

- builds CWSite's image on the tested nginx during the **test** step, so a page that does not build is a
  `test_failed` with production untouched;
- recreates both nginx containers in the **deploy** step and checks that the addresses in
  `UPDATE_CHECK_URLS` answer;
- counts a new commit in either checkout as a change, so a push alone is deployed on the next run;
- on a failed deploy, puts a checkout back to the commit deployed before (only when it is clean) and rebuilds.

The job never pulls those repositories: they are private, and the server holds no token. Their code is
**pushed into the server's checkout** from the owner's computer over SSH (the checkouts have
`receive.denyCurrentBranch=updateInstead`, so a push updates the working tree; a hand-edited checkout refuses
the push). Once per repository on the computer:

```bash
git remote add server ubuntu@hypatiacatalog.com:CWSite     # or HyRoute
```

then `git push server main` to deploy, on Monday or at once with `~/HyRoute/update/run.sh`.
A new domain on the server is one more directory in `UPDATE_NGINX_SITES` and its address in `UPDATE_CHECK_URLS`.

### The weekly report email

With `UPDATE_REPORT_EMAIL` set in `update.env` (one address or several, comma-separated), every run ends
with a short email, including the runs where nothing changed, so the report is also the sign that the job
ran. It lists the status, the commit, which images and packages changed (each package with its old and
new version), the smoke test results on the sample database and on production, the Python version in
each service, and the times of each step. It goes through the same account as the failure alert; without
`UPDATE_REPORT_EMAIL` there is no report. To see what the last run's report looks like, on the server:

```bash
python3 ~/HyRoute/update/send_report.py ~/HyRoute/.update/runs/<run id> --print
```

### When you get a failure email

The subject says which unit failed, and the first lines give the status:

- **test_failed:** the new versions broke the sample-database tests. Production was not changed.
  The email has the smoke test results; the full container logs are in
  `~/HyRoute/.update/runs/<run id>/test-logs.txt` on the server. Usually one package update
  caused it: compare `installed` in this run's database record with the last `deployed` one. To hold a
  package back until it's fixed, give it an upper limit with a comment in `requirements.txt`:
  ```
  numpy<3  # 3.0 changes array printing; remove when hypatia/plots is updated
  ```
- **rolled_back:** the new versions passed the tests but production failed its check, so the job went
  back to the previous versions. The website is up. Logs: `~/HyRoute/.update/runs/<run id>/production-logs.txt`.
- **rollback_failed:** production failed and the rollback did not fix it. **The website needs attention
  now.** Try `~/HyRoute/update/rollback.sh <run id>` with the id of the last `deployed` run.
- **git_failed:** the server's checkout has local changes or has diverged from `origin/main`.
  Run `git status` in the repository on the server.
- **mongo_version_blocked:** `compose.yaml` follows a different MongoDB release line (major.minor) from
  the one production runs, and the job refuses to deploy that: MongoDB's data files must be converted one
  release at a time, by hand, with backups. Either put the running line back in `compose.yaml`, or do the
  procedure in the wiki page "MongoDB Upgrade Plan". Nothing else is deployed until the lines match.
- **refresh_failed:** newest versions could not be resolved, usually a network or Docker Hub problem.
  The next run will try again.

## Rolling back by hand

```bash
~/HyRoute/update/rollback.sh              # the images and versions from before the last deploy
~/HyRoute/update/rollback.sh --list       # recent runs, newest first
~/HyRoute/update/rollback.sh <run id>     # rebuild exactly the versions recorded for that run
```

The git checkout is not changed. The next weekly run moves to the newest versions again; if the
problem is a package, hold it back in `requirements.txt` first.

## Moving to a new Python version

Once a year, when a new Python minor version is released:

1. Try it without changing anything (here, on a laptop, or on the server):
   ```bash
   docker compose -p hysite-test --env-file test.env -f compose.yaml -f compose.test.yaml build \
       --build-arg BASE_IMAGE=python:3.15-alpine
   docker compose -p hysite-test --env-file test.env -f compose.yaml -f compose.test.yaml up --detach
   python3 scripts/smoke_test.py http://localhost:8081
   docker compose -p hysite-test --env-file test.env -f compose.yaml -f compose.test.yaml down --volumes
   ```
   (`--build-arg` applies to both services; to try one, change its tag in `compose.yaml` instead.)
2. When it passes, change the tag in `compose.yaml` (e.g. `python:3.14-alpine` → `python:3.15-alpine`),
   commit and push to `main`. The next weekly run tests and deploys it like any other update.

## Setting it up on the server (once)

### 1. A database user for the update job

The job writes to its own database, `hysite_ops`, with its own user. The website keeps its read-only
user, so it still can't write anywhere, and the job can't touch the catalog data. In `mongosh`, as an
admin:

```js
use admin
db.createUser({
  user: "hysite_updater",
  pwd: passwordPrompt(),
  roles: [{ role: "readWrite", db: "hysite_ops" }]
})
```

Like the website's user, it can also be limited to the server's address with
`authenticationRestrictions: [{ clientSource: ["<address>"] }]`. Check which address MongoDB sees for
connections from the server's containers before adding this.

### 2. Settings

```bash
sudo install -D --mode 600 --owner root --group root \
    ~/HyRoute/update/update.env.example /etc/hyroute/update.env
sudo nano /etc/hyroute/update.env      # set OPS_PASSWORD and ALERT_EMAIL
```

Every setting starts with `HYSITE_`, `OPS_` or `ALERT_`. **Don't add settings that `compose.yaml`
uses** (such as `MONGO_HOST` or `CLIENT_TLS`): Docker Compose gives environment variables priority over
`.env` files, so they would change the website's and the test stack's database settings. The job checks
for this and refuses to start.

### 3. Email

When a run fails, `site-alert@.service` runs `update/send_alert.sh`, which emails the status and the
last 150 log lines through the SMTP account in `update.env` (`update/send_mail.py`, standard library;
no mail server on the machine). A Gmail account works:

1. Make a Google account for the alerts (or use one you have) and turn on 2-step verification.
2. Make an app password at https://myaccount.google.com/apppasswords (name it "HySite server").
3. In `/etc/hyroute/update.env`:
   ```
   ALERT_EMAIL=you@example.edu,colleague@example.edu
   ALERT_SMTP_HOST=smtp.gmail.com
   ALERT_SMTP_PORT=587
   ALERT_SMTP_USER=hysite.alerts@gmail.com
   ALERT_SMTP_PASSWORD=abcd efgh ijkl mnop
   ALERT_FROM=hysite.alerts@gmail.com
   ```
4. Send a test:
   ```bash
   sudo systemctl start site-alert@test.service
   journalctl --unit site-alert@test.service --invocation 0
   ```

The file is root-only; systemd hands the settings to the alert unit, so the password is never readable
by the `ubuntu` user. Gmail allows about 500 messages a day, which the job never approaches: it sends
one per failed run. To use a mail program on the machine instead (msmtp-mta, Amazon SES, ...), leave
`ALERT_SMTP_HOST` out and the message goes to `/usr/sbin/sendmail`.

The SES sender address (or domain) must be verified in SES.

### 4. Install the systemd units

```bash
sudo ~/HyRoute/update/install.sh
```

This copies the units to `/etc/systemd/system/`, reloads systemd and turns on the weekly timer.
Rerun it after the unit files change. To test the email alert:

```bash
sudo systemctl start site-alert@site-update.service.service
```

The first run deploys even if nothing changed, since there is no earlier deploy to compare with.

## Refreshing the sample database

The sample in `mongo/test_data/` only needs refreshing when the database **structure** changes, for
example a new field the website reads. With a stack running against the full database:

```bash
docker compose exec -T django-api python - < scripts/make_test_data.py > mongo/test_data/test_data.json
```

It only reads from the database. If the smoke test's named star (`TEST_STAR` in
`scripts/smoke_test.py`) is no longer in the sample, update it.

## Known issues

- web2py is pinned by its git submodule (`frontend-web2py/web2py`), so the weekly job does not update
  it. Update it by hand, and check with the smoke tests: they include a check for issue #32 (new plot
  settings must change the plot). Since the update to web2py master in October 2026, the frontend also
  runs on Python 3.14.
- Opening `/hypatia/default/table` directly, without first visiting another page in the same browser
  session, gives an error (500), because the page expects session settings made by the other pages.
- If the MongoDB image changes (a patch release in the same line, e.g. 9.0.2 → 9.0.4), the weekly deploy
  restarts the database container, a brief outage. A new release line is never deployed by the job
  (`mongo_version_blocked` above); see the wiki page "MongoDB Upgrade Plan".
