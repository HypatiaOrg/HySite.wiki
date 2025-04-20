# Install Git

## Mac
On a Mac, it is installed and updated with Xcode. Open the App Store, search for "Xcode", click "Get", then "Install". You may need to sign in with your Apple ID and confirm the installation with your password.

## On Windows

There are a lot of options to consider with Windows, but it starts with downloading the `.exe` file directly from Git's website. https://git-scm.com/downloads

# Create a GitHub User account

Go to github.com and create an account. Use two-factor authentication to keep the account secure. Pick a username that will not be embarissing in 20+ years. 

# Create SSH Keys for access to GitHub

Read GitHub's Documentation for this here https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

As a final step, you will need to add this SSH key to the file `~/.ssh/config` in your user's home directory. 

Use an editor like *nano*, or *vim* to open the file for editing, or Notepad on Windows. Something that can save the file as plain text.

```
nano ~/.ssh/config
```

Then add the following and remember to:

1. replace *albert.einstien* with your GitHub username.
2. replace `~/.ssh/hypatiacat` with the file name for the private key (the one not uploaded to git.ligo.org) with the location of your key file.

```
Host github.com
    User albert.einstien
    PreferredAuthentications publickey
    IdentityFile ~/.ssh/hypatiacat
```

Save the file and exit.

# Clone this repository via SSH.

```bash
git clone ssh://github.com/HypatiaOrg/HySite --recurse-submodules
```

# Optional: Clone the HyData repository

This is a private repository; you will need to be added to the HypatiaOrg organization to access it.

This is necessary for the operation and development of the Hypatia Catalog data processing pipeline.

```bash
cd HySite/backend/hypatia
git clone ssh://github.com/HypatiaOrg/HyData
cd ../../
```





