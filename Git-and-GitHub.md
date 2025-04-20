# Why use Git and GitHub

Version control, including version control software ([Git](https://git-scm.com/)) and online repository systems (GitHub), is a vast topic and a source of many opinions and debates. We will begin by discussing a few issues that Version control using git, and publishing to GitHub sovle for the HypatiaCatalog team.

## 1. We can write new code without losing the functionality we have established in the past. 

When we started, we would create many new versions with slightly different code files. This was hard to keep track of what happened when, and what was working and what wasn't. This system was okay for one or two files, but the project now has over 100 Python. With Git, we can commit changes to our files and then return to that point in time to read or run code. Are we making commits, and are we attaching messages that help us document and understand: "why did we make these changes?" The image below displays some logs generated from Git commit messages. 

<img width="755" alt="Git hishory of commits " src="https://github.com/user-attachments/assets/a8b60baf-b562-4f36-bdaa-97e53f370269" />

Instead of multiple copies of a file, we see the progression of changes as differences from one commit to the next, as seen in the image below. We can view the repository at any point in the past using the `git checkout` command, and the [git hash](https://graphite.dev/guides/git-hashing). We can run or read code from that point and safely return to the most recent commit (called the `Head`); on the branch named `main`, we would use `git checkout main` to reset the repo to the most recent commit at the Head of the main branch. Alternatively, we could create a new branch after checking out a past commit with the command `git checkout -b my-new-branch-name`.

<img width="1301" alt="Git difference 'diff' view of committed files. " src="https://github.com/user-attachments/assets/c94a9e4f-b093-4595-a73c-8605ac578aa7" />

Git provides us with tools to navigate our code at the commits. This makes us less afraid to make mistakes and eliminates the need to keep multiple versions of files.

## 2. We back up our code online.
Consider yourself lucky if you have never lost days, weeks, or months of work because your computer experienced a disk failure or you accidentally deleted your work. It's a terrible sinking feeling, and a prime reason to have an online copy of your local Git repository, which we call a remote repository on a service like GitHub. Besides a backup copy, this also provides a way for you to get your code onto other computers. It also provides a way to look at code from any computer, including phones.
 
Having code on GitHub requires some extra steps; after committing your code, you then need to perform a `git pull` to look for any updates on the remote repository, and then do a `git push` to publish your code. 

## 3. We Work on our Project as a Team.

The remote repository on GitHub is how we share our code with the rest of the Hypatia team. However, when both local changes to a file and changes in the remote repository occur, conflicts may arise that need to be resolved. We can avoid many conflicts by following some best practices.

One best practice is to strive to maintain high standards for quality and testing in the default branch, `main`. We try not to push directly to the `main` branch and instead make a copy, working on a new branch. For example, a developer named Kelly would checkout a new branch using `git checkout -b kelly/the-name-of-a-new-feature-or-bug-fix`. Once the feature or bug fix was completed, we would create a [Pull Request](https://docs.github.com/en/pull-requests) on GitHub to merge the feature branch back into the main branch. This online interface can be used to check for merge conflicts and to request a review from other HypatiaCatalog developers.

