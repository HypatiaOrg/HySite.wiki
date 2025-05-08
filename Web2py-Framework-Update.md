> [!WARNING]
> This broke the website in May 2025. See [issue report #32](https://github.com/HypatiaOrg/HySite/issues/32).
> Don't commit an update to the Web2py framework without rigorous testing. 


# Initialize the submodules for Web2py

The HySite repository uses submodules to include the web2py framework,
and so does [web2py](https://www.web2py.com/) ([github.com/web2py/web2py](https://github.com/web2py/web2py)) itself.

> [!WARNING]
> Web2py is an outdated framework, 
> but in 2025 it is still being maintained.
> The successor to web2py is [Py4Web](https://py4web.com/).
> However, the HypatiaCatalog project 
> may upgrade to a JavaScript framework in the future
> (see [Issue 19](https://github.com/HypatiaOrg/HySite/issues/19)),
> or use the Django-Python framework that is currently being used for the API.


# From the command line (web2py only)

## Preparation for the update.

> [!Warning] 
> This step should be a commit separate from all other file changes, so it is easy to revert if breaking changes occur from the wb2py framework update.
> It may take time to see breaking changes, so we might need to revert days or weeks later. 

Check that there are no other changes with

```
git status
```
Which might look like this.

<img width="613" alt="image" src="https://github.com/user-attachments/assets/a245088b-b52b-4f6a-b81e-92413ea56232" />

Then be sure to check for any changes on GitHub with

```
git pull
```

## Update the framework

```bash
git submodule update --recursive --remote
```

## Test framework changes

We want to look at the framework changes and ensure they did not break the website. We can build the website in the usual way with" 


```
docker compose up --build
```

Now, verify all the pages and make sure everything looks correct.

## Commit the updates 

Then you must add changes to the folders in the HYSite Git repo. The changes are Git hashes that point to updated repo versions.

> [!TIP]
> The following steps can also be done in the PyCharm commit menu.

First, see what files need to be added.
```
git status
```

Then add the changed files

```
git add [files/to/add mulitple/file/seporated/with/spaces]
```

then commit

```
git commit -m "Updating web2py and its submodules to the latest version"
```

A screenshot of these first three commands.

<img width="811" alt="image" src="https://github.com/user-attachments/assets/bb56b58e-3b6a-4cbe-99a8-edf87ebaa406" />


and push

```
git push
```

# Update Local Git Repo

Other team members can get the updates you just pushed with:

```
git submodule update --recursive
```

> [!NOTE]
> More on git submodules can be found at 
> [git-scm.com/book/en/v2/Git-Tools-Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).
> Submodules can be initialized with `git submodule add <repository> <path>`, for example:
> ```bash
> git submodule add https://github.com/web2py/web2py frontend-web2py/web2py
> ```