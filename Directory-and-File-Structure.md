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


