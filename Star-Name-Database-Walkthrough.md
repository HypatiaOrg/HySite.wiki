# The HypatiaCatalog Star Names Database

One of the problems that we needed to solve to create the HypatiaCatalog was how to associate data across different sources that used various names to refer to the same stars. We called this *the star name problem*. We got our best results when we stopped trying to solve the problem ourselves and instead leveraged the work by [SIMBAD](https://simbad.cds.unistra.fr/simbad/), a pillar of the astronomy database community. When we get star name information from SIMBAD, we save it locally in our database. The next time we run the HypatiaCatalog pipeline, we can use our database to make name associations for star names our pipeline has already encountered. This way, we only query SIMBAD when encountering new star names from additional data. This keeps us from spamming SIMBAD and dramatically increases the speed of name associations without our pipeline. At the time of writing, we have 46,055 star name records in the HypatiaCatalog star names database.

We find this tool *very* helpful, and other astronomers might also find it useful. This guide aims to help other astronomers create their own star names database and leverage the public HypiataCatalog code we use to take any star name and return the default SIMBAD name for a given star. This simplifies the process of cross-matching stars across multiple datasets and can help astronomers avoid potential target list duplicates where the same star is listed twice under different names.

# Recommended software

This guide uses Docker to deploy our MongoDB database and Python environment. Still, this process will also work if you manage and install MongoDB and Python locally on your computer.

* [Docker](https://github.com/HypatiaOrg/HySite/wiki/Recommended-Software#docker) continer management software
* [MongoDB Compass](https://github.com/HypatiaOrg/HySite/wiki/Recommended-Software#mongodb-compass) is an optional graphical user interface for viewing and querying MongoDB data.

# .env file confguration


