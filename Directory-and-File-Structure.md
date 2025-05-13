# Root (Top Level) Files and Directories

The root layout of the HySite repository is chosen so that the *directories* either 
1. Contain all files for a single Docker container application
    * **backend** Python-Django (API Pipeline)
    * **frontend-web2py** Python-Web2py (classic frontend)
    * **frontend** JavaScript-React-NEXT.js (experimental frontned)
    * **mongo** (Database Files)
    * **nginx** (Web server configuration)
2. Contain bash Scripts used for testing and deployments. 
    * **scripts** bash

Likewise, all *files* in the root directory are either:
1. Are scoped to act on the repository as a whole.
    * **.env** (unversioned file with HypataCatalog secrets and configurations)
    * **example.env** (versioned, showing examples of secrets and configurations)
    * **compose.yaml** (A Docker file that orchestrates containers, passes configuration settings, sets network and file system configurations)
    * **.gitignore** (list files and directories that should not be version controlled)
    * **.gitmodules*** (list other git repositories used for HySite, web2py in this case.)
2. Are for people to read
    * **CODE_OF_CONDUCT.md** (The rules of decorum for participating in the HySite Repository)
    * **LICENSE** (The rules for using our code base)
    * **README.md** (More information and Links for the HySite repository)

<img width="339" alt="image" src="https://github.com/user-attachments/assets/6895965b-2d36-44fe-8c5c-455b9a39b641" />

# nginx - File-server Container configuration

The `nginx` folder only contains a single file, [default.conf](https://github.com/HypatiaOrg/HySite/blob/main/nginx/default.conf). This is a configuration file for NginX, a file server used to make the API and frontend containers appear to come from a single host URL.  The configurations for [default.conf](https://github.com/HypatiaOrg/HySite/blob/main/nginx/default.conf) are only the minimum needed to support the local test Hypatia website.

This file defines the URL routing that maps to the frontend and backend containers and the specific ports they use for communication. This few has a few extras, such as setting the maximum download size. Additianly, we are set to revalidate routes, which allow the containers to fail, automatically reset, and then be found again by NginX. 

The complete routing of the Hypatia Catalog is contained in a private repository [HyRoute](https://github.com/HypatiaOrg/HyRoute). This includes SSL certificates, throttling, security features, and support for multiple instances of our website for testing and development. 


> [!TIP]
> For more advanced web server examples, see our sibling website, [SpEoDisk's, NignX configuration](https://github.com/spexod/Portal/tree/main/nginx) or the bare example repo for SSL at https://git.ligo.org/caleb.wheeler/CertExample.

# mongo - Persistent storage for MongoDB Database

From the HySite repository, this directory contains a single `.gitignore` file that instructs Git version control to ignore everything in this directory except the `.gitignore` file itself. This is because we do not want any database files to be version-controlled, as we separate data and code management.

If you run a local MongoDB container instance, those files are configured to appear in this directory. This allows the database to persist between container deployments. When we make significant changes to the data structures, we typically run a local MongoDB instance for testing purposes.

> [!TIP]
> You can delete the files in the `mongo` directory to reset the MongoDB databases and passwords (leave .gitignore). 

# frontend-web2py - User-facing Website container

# backend/hypatia - Data-science and pipeline

# backend - API and Pipeline Python container 


