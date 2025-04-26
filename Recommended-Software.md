There is no wrong way to use Python or the HySite rep, but here, you can find the software and applications that the Hypatia Catalog team uses. Use what you like, or see some of our favorite tools below.

Hypatia supports all major operating systems (Mac, Windows, and Linux flavors), so please follow the installation instructions specific to your computer. 
> [!TIP] 
> Windows users have a few additional steps and should begin with our [Windows Software](https://github.com/HypatiaOrg/HySite/wiki/Windows-Software) wiki pages before proceeding here. 


# Python
Python is essential for scientists and data pipeline developers. However, you can also use Docker to run Python without installing it on your system. Docker instructions are below.

> [!TIP]
> Most of the HySite instructions will include methods for running commands in Python natively on your machine and the Docker commands to run Python within a container.

We love Python and eagerly await the newest releases each October. Treat yourself to the latest release from the Python website.

https://www.python.org/

We use Python installers that provide instructions and options. We select all add-ons that are offered (Debug binaries, Tk, and others), which differ by operating system. 

## Mac notes
At the end of the installation, you must install the certificates by running the `Install Certificates.command` Script; otherwise, you will get an error when you run anything with Python. We all recommend running the `Update Shell Profile.command`. Install both/either by double-clicking on the file icon in the pop-up Finder window.
 
<img width="770" alt="image" src="https://github.com/user-attachments/assets/702ffae5-487b-405d-887f-6c67ec5f0002" />

# Docker

> [!NOTE]
> Windows users are recommended to start by installing [WSL](https://github.com/HypatiaOrg/HySite/wiki/Windows-Software#wsl)

Docker has excellent instructions and documentation. You will install the Docker-Desktop application if you are a Windows or Mac user. If you are Linux-person then you will install it from the command line and use it from the command line. 

https://docs.docker.com/engine/install/

> [!TIP]
> If you use Docker often, consider enabling it to start with your computer.

# Editors
Consider picking a code editor to help you write and execute your code. The code in HySite is a text file, so there are many options and no wrong answers. 

## PyCharm
Pycharm is a Python-specific editor from JetBrains. This is the default editor for the HypatiaCatalog scientists and developers. The major downside to PyCharm (and JetBrains products) is their cost. However, you can [apply for a free license](https://www.jetbrains.com/shop/eform/students) if you are a student or teacher using your **.edu** email address. After obtaining a license, download [Pycharm-Professional](https://www.jetbrains.com/pycharm/download).

## VScode

[VScode](https://code.visualstudio.com/) is free and has many features and plugins professional developers use. It is a good, fully-featured alternative to PyCharm.

# Git
Git is version control software, a tool to track changes made to code, allowing many people to edit and share code without safely overwriting changes made by others. It also allows you to go back to previous versions of your code, eliminating the need to save multiple versions of the same file with only minor changes. This reduces the complexity of code file management, which means more time for fun and less time searching through files looking for what you need.

For more motivation, see:
[Why-Git-and-GitHub?](https://github.com/HypatiaOrg/HySite/wiki/Why-Git-and-GitHub%3F)

Or to jump into installation and configuration:
[Initial Setup Git and GitHub](https://github.com/HypatiaOrg/HySite/wiki/Initial-Setup-Git-and-GitHub)

> [!TIP]
> A Git-**repository** is a collection of files that are version-controlled by Git

# GitHub
You may notice that this Wiki page is on GitHub. GitHub is a web-based service that hosts git repositories. The main problem GitHub solves for the HypatiaCatalog team is how to synchronize the git-repositories (code files) across multiple computers and users. However, GitHub does a lot more and enables us to share (and showcase) the HypatiaCatalog code with the rest of the world. Sign up at [github.com/](https://github.com/)

> [!WARNING]
> Pick a username that does not reveal too much personal information. 
> People will see this name and associate it with your work.

# MongoDB Compass

The HypatiaCatalog Database-software is [MongoDB](https://www.mongodb.com/). We interact with this database many through Python functions with the package [pymongo](https://pymongo.readthedocs.io/en/stable/). However, Sometimes, using other tools to visualize data is helpful, and we use the free GUI software [MongoDb Compass](https://www.mongodb.com/try/download/compass).



