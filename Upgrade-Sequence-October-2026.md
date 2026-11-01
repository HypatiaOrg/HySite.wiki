# Upgrade sequence, October 2026

> **Outcome (2026-10-10):** all of it was done in one day, by hand, with the agent checking each step
> from a second machine: the code deploy, the HTTPS edge, MongoDB 8.2 → 9.0 (by a fresh restore, after
> the in-place attempt hit the kernel check), and Python 3.14 for both services. Python 3.15 waits for
> its image. The weekly update job was then installed the same evening; its first run deployed cleanly.
> The decisions below were answered by that day: patch updates stay automatic, with the sample-stack
> tests before and the production check and rollback after; release lines and Python minor versions stay
> manual. Details in [Deployment Record October 2026](Deployment-Record-October-2026).

*Drafted 2026-10-09. The order agreed with the owner: do the upgrades by hand first, then install the
weekly update job, shaped by what the upgrades showed can reasonably be automated.*

## Why this order

The update job (then in HySite's `scripts/`, since 2026-10-31 in HyRoute's `update/`; wiki page "Keeping the
server up to date") is written and tested in a
sandbox but not installed on the server. Installing it first would mean automating steps we have not yet
done by hand on this server. Doing the upgrades first gives three things: the upgrades themselves, a
record of what each one needed (commands, checks, surprises, time), and the evidence to decide what
the job should do on its own, what it should only test and report, and what stays manual.

## The upgrades

| # | Upgrade | Now | Target | Rehearsed | Notes |
|---|---|---|---|---|---|
| 1 | MongoDB | 8.2.9 (end of life) | 9.0 (supported to 2031) | Yes, on a full copy of production | Must go through 8.3. Wiki page "MongoDB Upgrade Plan". |
| 2 | Python packages and base images (rebuild) | whatever the last build installed | newest | Partly: the sandbox builds use today's packages and pass | Every rebuild is this upgrade, since `requirements.txt` is unpinned. |
| 3 | Dockerfile housekeeping | | | No | Small fixes found in the survey (below). Goes with #2. |
| 4 | Python 3.14 → 3.15 (backend), 3.13 → 3.15 (frontend) | 3.14 / 3.13 | 3.15 | Backend on 3.15rc: same API output as 3.14 | No `python:3.15-alpine` image on Docker Hub yet (checked 2026-10-09). Wait for it. **Done 2026-10-30:** image available (3.15.2); tested in the sandbox (29/29, 45/45 pages identical to 3.14) and merged into `caleb/build`. |
| 5 | web2py | master (Oct 2026) | | Done | Upgraded and hardened in `main`; nothing more this round. |
| 6 | nginx | `nginx:alpine` (floats) | | | Comes with #2; the security headers and limits are already in `main`. |
| 7 | Server: Ubuntu, kernel, Docker | unknown from here | | No | Owner's check (`uname -r`, `docker version`); see the MongoDB plan's kernel note. |

Suggested order: **1, then 2 + 3 together, then 4 when the image exists**, then the update job. MongoDB
first because it is the only one with an end-of-life version, it is fully rehearsed, and it is
independent of the others (the clients already support 9.0).

### Housekeeping (#3)

From the survey of 2026-10-08, still open:
- `frontend-web2py/Dockerfile`: `PYTHONNUNBUFFERED` is misspelled (double N), so it does nothing.
- `backend/Dockerfile`: `build-base` (compilers) stays in the final image; a build stage would make the
  image smaller. Low priority.
- The images are unpinned: a rebuild installs the newest packages that day. This is by design until the
  update job pins them, but it means a rollback by rebuilding is not exact (see below).

## Doing an upgrade by hand on the server

Until the update job is installed there is no script for this; the steps are the ones the job
automates, done one at a time. From the repository directory on the server:

```bash
# 0. keep the running images, so a rollback does not need a rebuild
for image in hysite-django-api hysite-web-to-py; do docker tag $image:latest $image:previous; done
git log -1 --format=%H > .previous_commit

# 1. the new code (merged into the branch the server follows). The submodule step is not optional:
#    without it the frontend is built from the old web2py and does not start (seen 2026-10-10)
git pull --ff-only && git submodule update --init --recursive

# 2. build and start; nginx and MongoDB images are pulled at their tag
docker compose pull
docker compose up -d --build --remove-orphans

# 3. check
python3 scripts/smoke_test.py http://localhost
```

If the check fails:
```bash
git checkout "$(cat .previous_commit)"
for image in hysite-django-api hysite-web-to-py; do docker tag $image:previous $image:latest; done
docker compose up -d --no-build --remove-orphans
python3 scripts/smoke_test.py http://localhost
```
`:previous` holds the images exactly as they ran, which a rebuild cannot promise while packages are
unpinned. The `pull` also moves MongoDB to the newest patch of its line (8.2.9 → 8.2.12 today) and
`up` recreates its container, a few seconds of downtime; the release line changes only through the
procedure and backups in the wiki page "MongoDB Upgrade Plan".

**Record what happened** after each upgrade, for the automation decision: what was run, how long the
site was down, what the smoke test said, anything unexpected, and whether a human needed to decide
anything. A few lines in the wiki or an issue is enough.

## Then: what to automate

Questions to answer with those records before installing the update job:

- **Patch updates** (newest `python:3.14-alpine`, `nginx:alpine`, `mongo:9.0.x`, Python packages): the
  job's design automates these weekly, with the sample-database tests before and the production check
  after. Is that still the right default, or should it test and email, and let a person deploy?
- **MongoDB release lines, Python minor versions, web2py**: manual by design. The job refuses MongoDB
  line changes (`mongo_version_blocked`) and never touches the submodule; Python minor versions change
  only when someone edits `compose.yaml`.
- **Pinning**: the job's lock files make a rebuild reproducible and a rollback exact. Did the manual
  rollbacks above ever need that?
- **Downtime**: each deploy recreates changed containers. Was the measured downtime acceptable for a
  Monday 06:17 UTC run, given the NASA Exoplanet Archive's weekly cache of the API?
- **Alerts**: an email on failure only. Did the manual upgrades show anything that needs a success
  notice too (for example a record of which versions went live)?

The job's code already in `main` can be changed to match the answers before it is installed.
