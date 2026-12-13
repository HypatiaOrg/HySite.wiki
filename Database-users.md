# Database users

The MongoDB database has one login that can do everything, kept by the maintainers and used only from a
maintainer's own computer, and a few users that can each do one narrow thing. `backend/db_admin.py` in HySite
makes and deletes the narrow ones.

## Who uses what

| User kind | Can do | Used by | Where its settings go |
|---|---|---|---|
| Website user | read the `public` database, nothing else | the website's API, on the server | `MONGO_USERNAME`, `MONGO_PASSWORD` in the server's `.env` |
| Certificate user | tell MongoDB to re-read its certificate (`rotateCertificates`), nothing else: it can read no data | the server's certificate script (HyRoute `bash/restart.sh`) | `MONGO_CERT_USERNAME`, `MONGO_CERT_PASSWORD` in the server's `.env` |
| Update job user | read and write the `hysite_ops` database (the deployment records) | the weekly update job | `/etc/hyroute/update.env` (see "Keeping the server up to date") |
| Read-only user | read every database, or only the databases and collections named | people and tools that only look | their own `.env` |
| Pipeline user | read and write the catalog and the `metadata` database | the data pipeline, on a maintainer's computer | that computer's `.env` |

The server's `.env` holds the website user and the certificate user and nothing more: no login on the server
can write catalog data or make users.

## Making a user

Run these from `backend/` of a checkout whose environment can reach the database, as a login that may create
users. Add `--admin-login` to be asked for that login's name and password instead of using the environment's;
they are used for that run and kept nowhere.

```bash
python db_admin.py <user_name> --website                 # the website's user
python db_admin.py <user_name> --cert-reload             # the certificate user
python db_admin.py <user_name>                           # reads every database
python db_admin.py <user_name> --read public metadata.tic   # reads only what is named
python db_admin.py <user_name> --delete                  # removes the user and its role
```

Add `-o <folder>` to choose where the settings file goes. Each run writes `<user_name>.env` (readable only by
you) with the lines to copy into a `.env`, and never prints the password. Passwords are 100 letters and digits:
punctuation does not survive a Docker Compose `.env` file.

## Changing the server's users

1. Make the new user under a **new name**, so the site keeps running on the old one meanwhile.
2. On the server, replace the two lines in `~/HySite/.env` with the new file's `MONGO_USERNAME` and
   `MONGO_PASSWORD`. Copy only those two: the file's `MONGO_HOST` is your computer's view of the database.
3. `cd ~/HySite && docker compose up --detach`, then check that every container that reads `.env` was
   recreated (names only, no values):
   `docker compose exec django-api sh -c 'echo $MONGO_USERNAME'` and
   `docker compose exec mongo-db sh -c 'echo ${MONGO_CERT_USERNAME:-NOT SET}'`.
4. `python3 scripts/smoke_test.py http://localhost` should pass every check.
5. For the certificate user, run `~/HyRoute/bash/restart.sh`: it prints `1`, and `docker ps` shows the
   database was not restarted.
6. Delete the old user from your own computer, and delete the settings files.

## The test stack

The test stack (`compose.test.yaml`, `test.env`) makes its own website user with the same narrow permission,
so a change that makes the API read anything outside the `public` database fails the smoke test before it
reaches the server.
