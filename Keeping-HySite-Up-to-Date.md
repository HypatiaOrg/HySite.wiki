# Keeping HySite Up to Date

> Installed on the production server on 2026-10-10; the weekly run is Monday 06:17 UTC. See
> [Deployment Record October 2026](Deployment-Record-October-2026) for the first runs.

HySite is designed to stay continuously up to date: Python packages, the Python base images, MongoDB
and nginx (including the HTTPS edge in the HyRoute repository) move to their newest versions every week. To keep that from breaking the website, a job on
the production server **tests the new versions before deploying them**, rolls back if production
doesn't pass its check afterwards, and records every run in the database.

The short version: **git says what to follow; the server tests, deploys and records the exact versions.**

Moving to a new Python minor version (for example 3.14 → 3.15) is a manual, once-a-year decision; see
[Moving to a new Python version](#moving-to-a-new-python-version).

## How it works

Every Monday at about 06:17 UTC, `hysite-update.timer` starts `hysite-update.service`, which runs
`scripts/hysite_update.sh`:

```
1. code       git fast-forward to origin/main
2. versions   scripts/refresh_versions.py: newest image digests + package lock files
3. changed?   nothing new since the last deploy → record "unchanged", stop
4. test       build the whole site, run it on the sample database, 27 smoke tests
                 fail → put the previous versions back, record "test_failed", email, stop
5. deploy     rebuild production, recreate changed containers (old images kept as :previous),
              smoke test production
                 fail → roll back to the previous images and versions, record "rolled_back", email
6. record     every step goes to the hysite_ops.deployments collection
```

Production is never changed unless the tests passed, and a failed deploy undoes itself.

## Where versions live

| What | Where | Edited by |
|---|---|---|
| Packages each service needs, **unpinned** | `backend/requirements.txt`, `frontend-web2py/requirements.txt` (git) | People |
| Image tags to follow | `compose.yaml` (git): `BACKEND_BASE_IMAGE`, `FRONTEND_BASE_IMAGE`, `MONGO_IMAGE`, `NGINX_IMAGE`, e.g. `${BACKEND_BASE_IMAGE:-python:3.14-alpine}`, `${MONGO_IMAGE:-mongo:9.0}` | People |
| Exact image versions (tag@sha256 digest) | `versions.env` on the server (not in git) | The update job |
| The HTTPS edge's nginx image | HyRoute's `compose.yaml` follows `nginx:alpine`; the job recreates that nginx with the `NGINX_IMAGE` it tested (`HYSITE_EDGE_COMPOSE` in `update.env`) | The update job |
| Exact package versions | `backend/requirements.lock`, `frontend-web2py/requirements.lock` on the server (not in git) | The update job |
| Every run: versions, lock files, installed packages, test results, status | `hysite_ops.deployments` in MongoDB | The update job |

Without `versions.env` (for example on a laptop), the site builds from the tags and the newest packages,
like it always has.

## Other files

| File | What it is |
|---|---|
| `scripts/hysite_update.sh` | The update job |
| `scripts/refresh_versions.py` | Resolves the newest versions into `versions.env` and the lock files |
| `scripts/deployments.py` | Records, lists and restores runs in `hysite_ops.deployments` |
| `compose.test.yaml`, `test.env` | Run the whole site against the sample database, on port 8081, next to production |
| `mongo/test_data/` | The sample database: the summary document, 30 stars and their exoplanet data |
| `scripts/make_test_data.py` | Exports the sample database (read-only) |
| `scripts/smoke_test.py` | Checks 27 pages, API endpoints and large requests |
| `scripts/update.sh` | Run the update job now and follow its log |
| `scripts/rollback.sh` | Roll production back by hand |
| `scripts/send_alert.sh` | Emails the log when the job fails |
| `deploy/systemd/` | The systemd units, the settings template, and `install.sh` |

## Everyday use (on the server)

```bash
systemctl list-timers hysite-update.timer        # when it runs next
systemctl status hysite-update.service           # how the last run ended
journalctl --unit hysite-update.service --invocation 0   # the last run's full log
scripts/update.sh                                # run the update now and follow it
scripts/rollback.sh --list                       # recent runs from the database
```

To work with the production stack by hand, include `versions.env` so compose uses the tested versions.
Add this to `~/.bashrc` on the server:

```bash
export COMPOSE_ENV_FILES=.env,versions.env
```

### When you get a failure email

The subject says which unit failed, and the first lines give the status:

- **test_failed:** the new versions broke the sample-database tests. Production was not changed.
  The email has the smoke test results; the full container logs are in
  `.update/runs/<run id>/test-logs.txt` in the repository on the server. Usually one package update
  caused it: compare `installed` in this run's database record with the last `deployed` one. To hold a
  package back until it's fixed, give it an upper limit with a comment in `requirements.txt`:
  ```
  numpy<3  # 3.0 changes array printing; remove when hypatia/plots is updated
  ```
- **rolled_back:** the new versions passed the tests but production failed its check, so the job went
  back to the previous versions. The website is up. Logs: `.update/runs/<run id>/production-logs.txt`.
- **rollback_failed:** production failed and the rollback did not fix it. **The website needs attention
  now.** Try `scripts/rollback.sh <run id>` with the id of the last `deployed` run.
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
scripts/rollback.sh              # the images and versions from before the last deploy
scripts/rollback.sh --list       # recent runs, newest first
scripts/rollback.sh <run id>     # rebuild exactly the versions recorded for that run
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
    deploy/systemd/update.env.example /etc/hysite/update.env
sudo nano /etc/hysite/update.env      # set OPS_PASSWORD and ALERT_EMAIL
```

Every setting starts with `HYSITE_`, `OPS_` or `ALERT_`. **Don't add settings that `compose.yaml`
uses** (such as `MONGO_HOST` or `CLIENT_TLS`): Docker Compose gives environment variables priority over
`.env` files, so they would change the website's and the test stack's database settings. The job checks
for this and refuses to start.

### 3. Email

The alert script uses `sendmail`. One way, with Amazon SES:

```bash
sudo apt install msmtp-mta
sudo nano /etc/msmtprc
```
```
defaults
auth           on
tls            on
logfile        /var/log/msmtp.log
account        ses
host           email-smtp.<region>.amazonaws.com
port           587
from           hysite@hypatiacatalog.com
user           <SES SMTP username>
password       <SES SMTP password>
account default : ses
```
```bash
sudo chmod 644 /etc/msmtprc      # readable by the ubuntu user, which sends the alerts
echo "Subject: HySite test" | sendmail you@example.edu
```

The SES sender address (or domain) must be verified in SES.

### 4. Install the systemd units

```bash
sudo deploy/systemd/install.sh
```

This copies the units to `/etc/systemd/system/`, reloads systemd and turns on the weekly timer.
Rerun it after the unit files change. To test the email alert:

```bash
sudo systemctl start hysite-alert@hysite-update.service.service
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
