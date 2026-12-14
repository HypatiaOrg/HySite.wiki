# Data Pipeline When a Service is Down

A pipeline run asks four outside services: SIMBAD (star names), the Gaia archive, the NASA Exoplanet Archive
and MAST (the TESS Input Catalog). On 2026-12-13 three of them were down or slow at once. This is what the
pipeline does now, and what you can choose.

## Where the settings go

The two settings on this page, `SIMBAD_SERVER` and `GAIA_ARCHIVE_OFF`, are lines in the `.env` file at the top
of your HySite checkout, the file that holds your database login. Add the line, save, and start the run the way
step 2 says, with Docker or with Python: both read the file. `example.env` shows each line.

Each is a choice for the runs of one day, and the pipeline never makes it on its own. When the service is back,
delete the line, or put a `#` in front of it.

## SIMBAD is down

The run stops with one message: `The SIMBAD server simbad.cds.unistra.fr is not answering queries. Its mirrors
are ...`. To use a mirror, add this line to the `.env` and start the run again:

```bash
# .env: add
SIMBAD_SERVER=simbad.harvard.edu
```

The run prints `SIMBAD queries go to simbad.harvard.edu (SIMBAD_SERVER is set)` at its start; if that line is
missing, the setting was not read. The mirrors are `simbad.harvard.edu` and `simbad.idia.ac.za`. A mirror is a
copy and can be behind: on 2026-12-13 the second one did not hold the newest objects, so new planet hosts can
be missing from it or resolve to another object. Prefer the first, do not switch mirrors in the middle of a set
of runs, and take the line out when the main server is back.

## A planet host's names point at two SIMBAD objects

The planet table refresh stops with `List indexes {...} have more than one oid from the SIMBAD API` and lists,
for each host, which names found which object. Look the objects up in SIMBAD, decide which name is wrong for
that host, and add it to `nea_names_that_cause_wrong_simbad_references` in
`backend/hypatia/configs/source_settings.py`, with a comment naming the host. This list is the science team's.

## The Gaia archive is slow

The archive stops a query that runs longer than 60 seconds. The pipeline then asks for the same stars again in
a batch half the size, down to one star at a time, and keeps the size that worked for the rest of the run:

```
Gaia DR2 slow mode: the archive stopped a job for 500 stars at its time limit; asking again in batches of 250.
```

Each step down costs a minute. If even one star cannot be answered, the run stops and says so. To run without
asking about a data release at all, add this line to the `.env` and start the run again:

```bash
# .env: add (1 is Data Release 1; for two releases, GAIA_ARCHIVE_OFF=1,2)
GAIA_ARCHIVE_OFF=1
```

The run prints `Gaia DR1 is switched off (GAIA_ARCHIVE_OFF): ...` with the number of stars it did not ask
about. Gaia records already stored are still used. A star without one gets no values from that release, and it
is asked about again when the line is taken out.

## MAST cannot resolve a name

MAST turns a star's name into a position before it searches the TESS Input Catalog, and it leans on SIMBAD to
do so. The pipeline tries each of the star's names in turn (Gaia DR2, 2MASS, Tycho, Hipparcos). If none can
be resolved it prints `MAST could not resolve any name of main_star_id: ...; the TIC was not searched and
nothing is recorded`, and asks again in the next run. "Not in the TIC" is stored only when MAST found the
position and no star there.

## After the run

A run that uploads the catalog also prints `Exported N planet hosts from metadata.nea to <database>.nea` and
`Uploaded N rows of <catalog file> to metadata.catalogs`. The website reads the planet table from its own
database, so check the first line names the database you mean to publish from.
