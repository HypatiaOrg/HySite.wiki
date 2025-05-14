> [!NOTE]
> Science data processing is described in section [backend/hypatia - Data Science and Pipeline](https://github.com/HypatiaOrg/HySite/wiki/Directory-and-File-Structure#backendhypatia---data-science-and-pipeline). 

# Root (Top Level) Files and Directories

The [root](https://github.com/HypatiaOrg/HySite/tree/main) layout of the HySite repository is chosen so that the *directories* either 
1. Contain all files for a single Docker container application
    * [**backend**](https://github.com/HypatiaOrg/HySite/wiki/Directory-and-File-Structure#backend---api-and-pipeline-python-container) Python-Django (API Pipeline)
    * [**frontend-web2py**](https://github.com/HypatiaOrg/HySite/wiki/Directory-and-File-Structure#frontend-web2py---user-facing-website-container) Python-Web2py (classic frontend)
    * **frontend** JavaScript-React-NEXT.js (experimental frontned)
    * [**mongo**](https://github.com/HypatiaOrg/HySite/wiki/Directory-and-File-Structure#mongo---persistent-storage-for-mongodb-database) (Database Files)
    * [**nginx**](https://github.com/HypatiaOrg/HySite/wiki/Directory-and-File-Structure#nginx---file-server-container-configuration) (Web server configuration)
2. Contain bash Scripts used for testing and deployments. 
    * [**scripts**](https://github.com/HypatiaOrg/HySite/tree/main/scripts) bash

Likewise, all *files* in the root directory are either:
1. Are scoped to act on the repository as a whole.
    * **.env** (unversioned file with HypataCatalog secrets and configurations)
    * [**example.env**](https://github.com/HypatiaOrg/HySite/blob/main/example.env) (versioned, showing examples of secrets and configurations)
    * [**compose.yaml**](https://github.com/HypatiaOrg/HySite/blob/main/compose.yaml) (A Docker file that orchestrates containers, passes configuration settings, sets network and file system configurations)
    * [**.gitignore**](https://github.com/HypatiaOrg/HySite/blob/main/.gitignore) (list files and directories that should not be version controlled)
    * [**.gitmodules***](https://github.com/HypatiaOrg/HySite/blob/main/.gitmodules) (list other git repositories used for HySite, web2py in this case.)
2. Are for people to read
    * [**CODE_OF_CONDUCT.md**](https://github.com/HypatiaOrg/HySite/blob/main/CODE_OF_CONDUCT.md) (The rules of decorum for participating in the HySite Repository)
    * [**LICENSE**](https://github.com/HypatiaOrg/HySite/blob/main/LICENSE) (The rules for using our code base)
    * [**README.md**](https://github.com/HypatiaOrg/HySite/blob/main/README.md) (More information and Links for the HySite repository)

<img width="339" alt="image" src="https://github.com/user-attachments/assets/6895965b-2d36-44fe-8c5c-455b9a39b641" />

---
<br>
<br>

# nginx - File-server Container configuration

The [nginx](https://github.com/HypatiaOrg/HySite/tree/main/nginx) directory only contains a single file, [default.conf](https://github.com/HypatiaOrg/HySite/blob/main/nginx/default.conf). This is a configuration file for NginX, a file server used to make the API and frontend containers appear to come from a single host URL.  The configurations for [default.conf](https://github.com/HypatiaOrg/HySite/blob/main/nginx/default.conf) are only the minimum needed to support the local test Hypatia website.

This file defines the URL routing that maps to the frontend and backend containers and the specific ports they use for communication. This few has a few extras, such as setting the maximum download size. Additianly, we are set to revalidate routes, which allow the containers to fail, automatically reset, and then be found again by NginX. 

The complete routing of the Hypatia Catalog is contained in a private repository [HyRoute](https://github.com/HypatiaOrg/HyRoute). This includes SSL certificates, throttling, security features, and support for multiple instances of our website for testing and development. 


> [!TIP]
> For more advanced web server examples, see our sibling website, [SpEoDisk's, NignX configuration](https://github.com/spexod/Portal/tree/main/nginx) or the bare example repo for SSL at https://git.ligo.org/caleb.wheeler/CertExample.

# mongo - Persistent storage for MongoDB Database

The [mongo](https://github.com/HypatiaOrg/HySite/tree/main/mongo) directory contains a single [.gitignore](https://github.com/HypatiaOrg/HySite/blob/main/mongo/.gitignore) file that instructs Git version control to ignore everything in this directory except the `.gitignore` file itself. We do not want any database files to be version-controlled, as we separate data and code management.

If you run a local MongoDB container instance, those files are configured to appear in this directory. This allows the database to persist between container deployments. When we make significant changes to the data structures, we typically run a local MongoDB instance for testing.


> [!TIP]
> You can delete the files in the `mongo` directory to reset the MongoDB databases and passwords (leave .gitignore).

<img width="377" alt="image" src="https://github.com/user-attachments/assets/12739133-1010-4631-b532-cd13359787c8" />

---
<br>
<br>

# frontend-web2py - User-facing Website container

The [frontend-web2py](https://github.com/HypatiaOrg/HySite/tree/main/frontend-web2py) directory contains Python, JavaScript, HTML, CSS, and Web2py template files needed to build the website that enables users to interact with HypatiaCatalog data. 

<img width="240" alt="image" src="https://github.com/user-attachments/assets/ee679fba-714f-4369-a0aa-3b0de95a343a" />

## Development and Debugging

The Dockerfile's last steps are adding the files to create the HypatiaCatalog Website, so if you only change these files and call `docker compose up --build`, all the other steps will be cached, and the build will happen rapidly. For debugging, you can all add `from warnings import warn` and then use the `warn("Your custom warning message here")` function to add a test to the Docker logs for debugging.

If you find yourself making enough changes, you should have the files automatically get updated in the running container. This is done by uncommenting the line `# - "./Web2Hy/app:/home/python_kid/web2py_app/applications/hypatia:rw"` in the [compose.yaml](https://github.com/HypatiaOrg/HySite/blob/0c1c006eb6b60e31f8037157fc2322e98e015839/compose.yaml#L37C13-L37C83). This creates a volume with the local file system where you are making changes that will be used each time you refresh the webpage or system you are working on.

### Running Web2py on Your Local System's Python

If things are confusing and you need more debugging help, it is possible to run web2py natively in your system's Python and see the issue tickets that the Python exceptions generate. Starting from the `HySite/frontend-web2py` directory, use the following to copy files to the required paths:

```
pip install -r requirements.txt
cp -R ./app ./web2py/applications/hypatia
cp ./configs/* ./web2py/.
```

And then run web2py's development server with:

```
python web2py/web2py.py
```

A window will pop up, and you must create an admin password or get locked out of the ticket system. This starts a debug session you can see in your browser at http://127.0.0.1:8000/

Remove files when you are done debugging with:

```
rm -rf ./web2py/applications/hypatia ./web2py/routes.py ./web2py/logging.conf web2py.log
```

Look for any extra files that we don't want to interfere with web2py's version control:

```
cd web2py
git status
```

And delete (`rm`) any files you find not part of Web2py's repository. 

# backend - API and Pipeline Python container

The [backend](https://github.com/HypatiaOrg/HySite/tree/main/backend) directory contains all the Python files to build the Django API, as well as the data-science processing pipeline (see section [backend/hypatia](https://github.com/HypatiaOrg/HySite/wiki/Directory-and-File-Structure#backendhypatia---data-science-and-pipeline) below).

# backend/hypatia - Data-science and pipeline

[backend/hypatia](https://github.com/HypatiaOrg/HySite/tree/main/backend/hypatia) is the core of the Hypatia Catalog and contains all the Python data analysis, processing, validation, and visualization tools we use to deliver data to our public-facing website, hypatiacatalog.com. It has a long and storied history worth a separate page; we consider this the fourth version of the code base.




