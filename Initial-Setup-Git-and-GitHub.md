# Install Git

## Mac
On a Mac, it is installed and updated with Xcode. Open the App Store, search for "Xcode", click "Get", then "Install". You may need to sign in with your Apple ID and confirm the installation with your password.

## On Windows

The Windows installation interactions are covered in the [Windows Software](https://github.com/HypatiaOrg/HySite/wiki/Windows-Software#git) wiki page under the **Git** section. 

# Create a GitHub User account

Go to github.com and create an account. Use two-factor authentication to keep the account secure. Choose a username that will not be embarrassing in 20 years or more. 

# Create SSH Keys for access to GitHub

The following is based on GitHub's Documentation: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

## SSH Directory setup

These instructions apply to both Windows (PowerShell) and Mac (terminal). You may need to create a new directory in your user's home directory

First, you can get to this by using the change directory command's default.

```
cd
```

Then check if you have a directory called `.ssh` with

```
ls .ssh
```

ig there is nothing, create a new directory with

```
mkdir .ssh
```

And finally, enter that directory with

```
cd .ssh
```

```
nano ~/.ssh/config
```
## SSH key creation

> [!TIP]
> We are going to use OpenSSH tools. 
>If you are a Windows user and do not have these tools installed, see the SSH section of our [Windows Software](https://github.com/HypatiaOrg/HySite/wiki/Windows-Software#ssh) wiki page. 

SSH keys are more cryptographically secure than a password; you can create new pairs and deactivate then individually.

> [!TIP]
> Learn more about SSH keys at https://www.sectigo.com/resource-library/what-is-an-ssh-key

We will create a new SSH key pair in the .ssh directory (use `cd ~/.ssh`). The following command will need you to replace **albert.einstien@ligo.org** with your email address. 

```
ssh-keygen -t ed25519 -C albert.einstien@ligo.org
```

You will be prompted to enter a file name. In this documentation, we use `hypatiacat`.

Next, you will be prompted for a password. You should protect your SSH key with a password, especially if anyone else has access to your computer, such as a shared server.

After entering your password you can see the new key with

```
ls
```

The file `hypatiacat` is the private key, never share that with anyone. The file `hypatiacat.pub` is a public key; it will be uploaded to GitHub, and if other people get your private key, they will be unable to calculate the private key. This is an example of asymmetric encryption. 

We can read the contents of the public key without opening the file. To print this file to the terminal (or Powershell) screen use:

```
cat hypatiacat.pub
```

From here, copy the printed line. 



## Making a new config file

As a final step, you will need to add this SSH key to the file `~/.ssh/config` in your user's home directory. 

Use an editor like nano or Vim to open the file for editing, or Notepad on Windows. Something that can save the file as plain text.

Check for an existing config file with

```
ls ~/.ssh/config
```

### Mac and Linux

Create a blank config file inside the .ssh directory (use `cd ~/.ssh/`)

```
touch config
```

Now open it with a simple editor (Or Pycharm or VScode), here we will use **nano**

```
nano config
```

Once you are done with the step below, save the config file with `Control + o` and exit with `Control + x`

### Windows

You can use Notepad to edit files on Windows. We will start by creating a blank file inside the .ssh directory (use `cd ~\.ssh`)

```
New-Item -ItemType file -Name "newfile.txt"
```

Then open the file with Notepad

```
Notepad config
```

When you finish the step below, use `Control + s` to save and close the Notepad window to exit.

> [!WARNING]
> Notepad can add a `.txt` extension to the end of the config file, which prevents it from functioning properly.
> If you see this with `ls ~\.ssh`,
> Then you can rename the file with the mv command as `mv config.txt config`


## config file setup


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





