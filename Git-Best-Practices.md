We present practices for contributing code to the HySite repository. Consider this a checklist for fixing a single bug or adding a new feature.

> [!TIP]
> Merging and managing changes is much easier when only a few files are changed.
> Try to limit the scope of changes to fewer than five files per Pull Request/Merge with the `main` branch.
> For bigger structural changes involving many files in the repository, it will be important to notify and plan with the rest of the development team that might also be editing those same files. 


# Check file changes with git status

This is an excellent command to call anytime. It will display file changes and indicate which branch you are currently on. 
 
```bash
git status
```

<img width="602" alt="image" src="https://github.com/user-attachments/assets/4342df1b-c672-4278-81f9-f1e7b1e13bbe" />

# Update from GitHub (the remote repository)

> [!NOTE]
> This commands update all the branches that are available on the remote repository, not just the branch that you are currently on. 

## Option 1: Get Updates and apply them

To check for updates on the remote repository and apply them to the code in the local version of the repository, you can use the `pull` command to *go to the Head of the current branch*.

```bash
git pull
```

## Option 2: get updates but *not* apply them

Sometimes, you may not be ready to have new updates applied, but you may want to see what changes were made on the remote branch (Maybe you have uncommitted changes). You can use the `git fetch` command to get the remote changes, but not apply them to the local repository.

```bash
git fetch
```

If you find that there are conflicting changes, you can always create a new branch and make a merge request to get help from other HypatiaCatalog developers to merge the changes safely. 

# Check out the `main` branch (or any other branch)

Switching branches is easy after calling a `pull` or `fetch` to get the latest updates from the remote repository to the local repository.

## Seeing local branches

First, you can look at all the available local branches to checkout with

```bash
git branch
```

## Checkout an existing branch

To checkout the main branch, we can use:

```bash
git checkout main
```

But we can also checkout any branch that is available by calling that branch's name:

```bash
git checkout terry/homepage-button-bug
```

## Deleting a branch

So, you might need to do a minor cleanup of all the extra branches that can get created.
Deleting a branch on the remote repository is typically done after a completed pull request. However, each developer must manually delete any unwanted branches from their local repository. 

```bash
git branch -d <branch-name>
```

For Example, after completing a pull request and deleting a remote branch, Jesse might want to do a cleanup locally with:

```bash
git branch -d jesse/docker-security-upgrades
```

> [!WARNING]
> It is never appropriate to delete the `main` branch. 


# Switch to a new branch

This command is generally described as:
```bash
git checkout -b <branch-name>
```

We also recommend adding your name (or other moniker), followed by a `/` and a brief description of the feature or bug that this bench is about. Spaces are not allowed, and hitting Shift feels like too much work, so use the `-` character for spaces and make all parts lowercase. For example, a developer named Tyler is working on a new diagnostic plot, and might make a new branch with a command like:

```bash
git checkout -b tyler/rug-plot
```

# Add the changes to the git repository

## See the current changes.
Running `git status` will display all the files that have been changed on the current branch.

## Staging files
> [!TIP]
> Use `git status` to show the files that have changes and highlight the path/filename to copy and paste the file paths into the git add command. 

To commit those files that have changes, they first need to be staged using the `git add` command. 

```bash
git add <files>
```

> [!Note]
> <files>` is a list of files that you want to commit, separated by spaces. 
These could be changed files, new files, or deleted files.

The example below adds two files to be staged for commit. 
```bash
git add README.md backend/api/views.py
``` 

## Verify that the changes have been staged (added)
```bash  
git status
```

# commit the changes with a message

After staging files and making changes that you want to save in a checkpoint, it is time to make a commit. 

> [!TIP]
> The most important part of this writing is the commit message. This should be about why you are making a commit or why you have made these specific changes. It is much less important to list all your changes. Exactly what was changed can be read using `git diff` for a given file or commit. 

```bash
git commit -m "A message about the changes"
```

# `push` the changes to the repository

Pushing your commits to the remote repository is essential for backing up your work and communicating to the HypatiaCatalog development team about your progress.

```bash
git push
```

> [!Note]
> You can confirm your changes by looking at the recent changes
> for the branch you pushed to on GitHub at https://github.com/HypatiaOrg/HySite/branches

## Making a new remote branch 

If the local branch is not yet added to the remote branch, you may get an error saying that you first need to add the new branch.

<img width="1008" alt="image" src="https://github.com/user-attachments/assets/8e81372f-8ae2-4851-8d0d-3850c7998309" />

Luckily, this error gives you the exact command you need to run. To add a new branch on the remote repo called `docs` (like in the error above), use:

```bash
git push --set-upstream origin docs
```

# Make a pull request on GitHub
Go to the GitHub repository and make a pull request from the branch you pushed to the main branch.
https://github.com/HypatiaOrg/HySite/pulls

If you do not see a prompt for the recent branch you pushed to, you can click the **New Pull Request** button shown in the image below. 
<img width="1321" alt="image" src="https://github.com/user-attachments/assets/fbe0d12a-cffc-4c54-a863-cafba470a230" />

You'll be able to follow the prompts to create the pull request.

> [!NOTE]
> It is possible to make a pull request into branches other than main using the dropdown menu shown in the image below. 

<img width="932" alt="create pull request screen" src="https://github.com/user-attachments/assets/c6af60c5-1a62-447b-985d-c91d953fee03" />

Creating a pull request now opens a dashboard view that can be used to notify the rest of the team. This allows for a review and additional changes or testing before merging the pull request. This allows you to request code reviews and for others to make comments and discuss any changes or other impacts; This is where we all come together to make the HySite repository something we are proad to show the world. It is possible to merge the changes directly from the GitHub interface.

<img width="1369" alt="image" src="https://github.com/user-attachments/assets/f50b8de1-14b6-4030-847c-27d36527080c" />

Once a pull request is accepted and merged into the target branch (often `main`), we will delete the feature branch.

# Merge the changes into another branch locally. 

I often need to do this when there are changes in the main branch that I want to ensure I have in my feature branch. My feature branches that take a long time to complete can get far behind the main branch, and I will want to have all those changes on the main included in my feature branch. 

```bash
git checkout main
git pull
git checkout caleb/new-feature-name
git merge main
```

And then push the changes to the repository.

```bash
git push
```
# Maintenance

## Clean up git branches

These instructions are based on this Medium post:
[A simple way to clean up your git project branches](https://medium.com/@FlorentDestrema/a-simple-way-to-clean-up-your-git-project-branches-283b87478fbc)

There can be a lot of local branches in the repository
that were merged into the `main` branch
and are no longer needed.

```bash
git branch -d $(git branch --merged=main | grep -v main)
```


Then, remove the branches that are not in the remote GitHub repository with:
```bash
git fetch --prune
```