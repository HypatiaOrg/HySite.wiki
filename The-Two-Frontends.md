# The Two Frontends

The `main` branch holds both frontends, and they share one API and one database:

- the web2py site ([frontend-web2py](https://github.com/HypatiaOrg/HySite/tree/main/frontend-web2py)), which is **hypatiacatalog.com**;
- the Next.js site ([frontend](https://github.com/HypatiaOrg/HySite/tree/main/frontend)), which is shown at **new.hypatiacatalog.com** for a week at a time while it is tried out.

A fix goes to both frontends in one commit.

# Switching the Next.js frontend on and off

The Next.js frontend is a container of the same Docker Compose stack as everything else. It runs only while
the word `next` is in the `COMPOSE_PROFILES` line of the `.env` file (see
[The .env File](https://github.com/HypatiaOrg/HySite/wiki/.evn-file-configuration)). A script changes that one
line for you and starts or stops the one container; the web2py site is not touched either way. From the
HySite directory:

```bash
scripts/next_frontend.sh on        # build and start it
scripts/next_frontend.sh off       # stop and remove it
scripts/next_frontend.sh status    # what .env asks for, and whether the container is running
```

Because the choice is a line in the `.env`, it also holds for every later `docker compose up` and for the
server's weekly update job.

While it is off, new.hypatiacatalog.com sends visitors to the main site with a temporary redirect.

# Seeing each frontend on your computer

| Stack | web2py | Next.js |
|---|---|---|
| The default stack (`docker compose up --build`) | `LOCAL_PORT` (port 80 unless set) | `NEXT_PORT`, when the `next` profile is on; unless it is set, Docker picks a free port that only your computer can reach, and `docker compose port nginx-hysite 8082` names it |
| The test stack (`compose.test.yaml` with `test.env`, the sample database) | http://localhost:8081 | http://localhost:8083 |

# Testing

The smoke test checks either frontend of a running site:

```bash
python3 scripts/smoke_test.py http://localhost:8081           # the web2py frontend
python3 scripts/smoke_test.py next http://localhost:8083      # the Next.js frontend
```

On the server, the weekly update job checks new.hypatiacatalog.com after it deploys production, while the
Next.js frontend is switched on. A failure there is reported by email and does not roll production back; see
[Keeping the Server Up to Date](https://github.com/HypatiaOrg/HySite/wiki/Keeping-the-Server-Up-to-Date).
