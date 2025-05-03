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

## From Pycharm (all repos)

All repos (HySite, HyData, web2py, etc.) are updated using the PyCharm Git -> Update Project option

<img width="865" alt="image" src="https://github.com/user-attachments/assets/6a4a7137-fbb6-4d36-961c-c70b63c81679" />

## From the command line (web2py only)
```bash
git submodule update --recursive --remote
```

> [!NOTE]
> More on git submodules can be found at 
> [git-scm.com/book/en/v2/Git-Tools-Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).
> Submodules can be initialized with `git submodule add <repository> <path>`, for example:
> ```bash
> git submodule add https://github.com/web2py/web2py frontend-web2py/web2py
> ```