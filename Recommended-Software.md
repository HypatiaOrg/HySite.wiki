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

The HypatiaCatalog Database-software is [MongoDB](https://www.mongodb.com/). We interact with this database many through Python functions with the package [pymongo](https://pymongo.readthedocs.io/en/stable/). However, sometimes, using other tools to visualize data is helpful, and we use the free GUI software. 

## Installation

See the official instructions and download link at 
[MongoDb Compass](https://www.mongodb.com/try/download/compass).

## Connecting to a MongoDB instance

### The connection string components

There are four components to a MongoDB connection string 
1. `MONGO_USERNAME`
2. `MONGO_PASSWORD`
3. `MONGO_HOST`
4. `MONGO_PORT`

In Python, we can write the connection string as a formatted string:
```
f'mongodb://{MONGO_USERNAME}:{MONGO_PASSWORD)@{MONGO_HOST}:{MONGO_PORT}'
```

> [!NOTE]
> For passwords with non-URL-safe characters (`; / ? : @ = & < > # % { } | \ ^ ~ [ ]`), we want to encode them to be used in a URL, so you may notice your connection string has encoded your passwords to using only URL safe charters.  

For Hypatia Catalog development, you are likely connecting to a local MongoDB instance on your computer at `localhost` or to our production database at `hypatiacatalog.com`; these are the MongoDB host domain names. By default, MongoDB connections are on port `27017`. For information on the username and password, see your database administrator or use the values in the [`.evn`](https://github.com/HypatiaOrg/HySite/wiki/.evn-file-configuration) file for `MONGO_USERNAME` and `MONGO_PASSWORD`.  

> [!NOTE]
> If you did not set `MONGO_USERNAME` and `MONGO_PASSWORD` in the `.evn` file for your `localhost` MongoDB instance, the defaults were used as shown below. 
> ```
> MONGO_USERNAME=admin
> MONGO_PASSWORD=super-not-secure
> ```

### Production database connection string

Hypatia Catalog administrators provide this; you will be given an `.evn` file with your users' unique credentials.

### Local databases on your computer

On your computer, you choose the username and password, so a typical connection string is formatted in Python as:

```
f'mongodb://{MONGO_USERNAME}:{MONGO_PASSWORD}@localhost:27017'
```

Or if using the default, it is simply:

```
'mongodb://admin:super-not-secure@localhost:27017'
```


## Adding a MongoDB Compass connection.

Open the MongoDB Compass application and in the left pane for `CONNECTION`, click the plus `+` icon to *Add a new connection* as seen in the screenshot below.

![image](https://github.com/user-attachments/assets/212c3f40-fc77-4029-b3e6-effc925f58f6)

---
<br>
<br>

Then paste in your connection string as shown in the screenshot below, and press the `Save and Connect` button.

<img width="952" alt="image" src="https://github.com/user-attachments/assets/e8c66e65-abc4-4493-ad99-d5152d5a5051" />

<br>

> [!TIP]
> If you get the following error, it can mean that the Docker container is not currently running. Try to
> 1. Start Docker, or Docker Desktop
> 2. Start the MongoDB container with `docker compose up --build mongo-db` in the `HySite` directory. 
> <img width="453" alt="image" src="https://github.com/user-attachments/assets/49331ba3-0d13-453f-a8c9-9d084c737945" />

---
<br>
<br>

## Reconnecting to an Existing Database

Saved connections are visible in the left connection plane, hover over the desired connection's name, and a `connect` button will appear; press it to start that connection.

<img width="304" alt="image" src="https://github.com/user-attachments/assets/f1bb85cc-ad35-4634-b20c-a19b2210106f" />

---
<br>
<br>

## Finding Star Data

In this example, we will navigate to the `stars` *collection* in the `metadata` *database*. First, start by expanding the `metadata` database by clicking on the arrow to the left of the database name, as shown below. 

<img width="303" alt="image" src="https://github.com/user-attachments/assets/57f56aa0-c621-4d68-a7ca-57d13061ffb1" />

---
<br>
<br>

Then click on the `stars` *collection* and notice that a number of *documents* in this collection are now visible. 
<img width="1426" alt="image" src="https://github.com/user-attachments/assets/c55223a4-f3e0-4b37-b471-10d8fb688ff1" />

---
<br>
<br>

## The Find tool

MongoDB Compass allows us to query the documents in a collection using the Find tool. A primer on this tool is found at https://www.mongodb.com/docs/compass/current/query/filter/

For example, we can find and return all documents with the `params` attribute (indicating stellar parameters from SIMBAD are available) using.

```
{params: {$exists: 1}}
```
As shown in the image below.

<img width="1022" alt="image" src="https://github.com/user-attachments/assets/2383ce69-cf38-4d20-a3ee-d91620e3cdb1" />

---
<br>
<br>



