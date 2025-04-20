You should be in the HySite directory that has the Docker `compose.yaml` file

# Optional: Local Frontend (Web2py) update

Our Main repository, HySite, uses submodules to include the [web2py](https://www.web2py.com/) framework,
update the submodule with the following command:
```bash
git submodule update --recursive
```

> [!WARNING]
> This command is part of the update script that the server runs,
> so it is best practice also to run this locally before
> updating the server.

# Update 1/4: Run the data upload Python script

To see all the options for this script,
add the help flag, for example:
```bash
python backend/update.py --help
```

Note that the `--no-refresh-exo` flag is used to prevent the script from downloading 
The exoplanet data from the NASA exoplanet archive.
Instead, a cached copy of the data is used.

## Docker environment (option 1)
```bash
docker compose run --build --rm django-api python update.py
```

## Python environment (option 2)
```bash
python backend/update.py
```

## View the test version of the website on your local computer
```bash
docker compose pull
```

and then

```bash
docker compose up --build
```

Use `control-c` to stop the server and free up the terminal

# Update 2/4: Commit and push the changes to the repository in GitHub
Before rebuilding containers on the server,
all changes must be pushed to the GitHub Repository and must be on the main branch
or the caleb/no-api branch for the Web2py repository.

## Optional: switch to a new branch
```bash
git checkout -b <branch-name>
````

for example, to switch to a branch called `update-data`
```bash
git checkout -b update-data
```

## check file changes with git status
```bash
git status
```

## Add the changes to the git repository
`<files>`  is a list of files that you want to commit,
these could be changed files, new files, or deleted files.
```bash
git add <files>
```

## Verify that the changes have been staged (added)
```bash  
git status
```

## commit the changes with a message
```bash
git commit -m "A message about the changes"
```

## push the changes to the repository
```bash
git push
```

> [!Note]
> You can confirm your changes by looking at the recent changes
> for the branch you pushed to on GitHub at https://github.com/HypatiaOrg/HySite/branches

## optional 1: make a pull request on GitHub
Go to the GitHub repository and make a pull request from the branch you pushed to the main branch.
https://github.com/HypatiaOrg/HySite/pulls

You can follow the prompts to create the pull request.

It is possible to merge the changes directly from the GitHub interface,
and then delete the branch after the changes have been merged.

## optional 2: merge the changes into the main branch
```bash
git checkout main
git merge <branch-name>
```
And then push the changes to the repository
```bash
git push
```

# Update 3/4: Publish the data to a public database

The public is the database used by the live website. 
It makes a copy of the data in the test database 
and moves it to the public database.

This creates duplicate database entries that were created in the previous step.
We run the same update script, but now we add the `--publish` flag to the command
to run a separate definition that updates the public database.


## Docker environment (option 1)
This requires that any changes have been pushed to the repository
and are on the main branch or the caleb/no-api branch for the Web2py repository.

```bash
docker compose run --rm django-api python update.py --publish
```

## Python environment (option 2)

```bash
python backend/update.py --publish
```

# Update 4/4: Finish the Update database

## SSH into the server

```bash
ssh hysite
```

The following commands for options 1 and 2 are run on the server. 

## rebuild the Docker containers (option 1)

Have your GitHub username and token ready for the prompts.
```bash
/home/ubuntu/HySite/scripts/update.sh
```

## restart the containers only (option 2)
Consider this option if you have already run the `update.sh` script
and do not want to rebuild the containers.

```bash
ssh hysite "docker compose --file /home/ubuntu/HySite/compose.yaml restart"
```

## exit the connection

```bash
exit
```