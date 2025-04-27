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

After entering your password, you can see the new key with

```
ls
```

The file `hypatiacat` is the private key, never share that with anyone. The file `hypatiacat.pub` is a public key; it will be uploaded to GitHub, and if other people get your private key, they will be unable to calculate the private key. This is an example of asymmetric encryption. 

We can read the contents of the public key without opening the file. To print this file to the terminal (or Powershell) screen use:

```
cat hypatiacat.pub
```

From here, copy the printed line for the next step.

## SSH key installation on GitHub

Go to github.com. log in, and navigate to the settings for your user.

![image](https://github.com/user-attachments/assets/5afcdd2f-d48c-4786-ba14-af9bcadd0e26)

From here you can select "SSH and GPG Keys"

![image](https://github.com/user-attachments/assets/2157e5e6-a73a-42d2-abe0-1ba91e68b587)

Then look for a green button that says "New SSH Key".

In this next screen, we need to add the Title of the Key. In the example, it is "Windows Desktop". In the dropdown menu, we want to make this an "Authentication Key". Now we are ready to paste the SSH public key that we printed to the screen in the previous step. When that is completed, click "Add SSH Key". You are now ready for the next step. 

![image](https://github.com/user-attachments/assets/ba9a31fa-ea70-46c4-ba9c-654a15af1370)

> [!TIP]
> You can delete SSH Keys at any time from this same menu.
> This way, you can safely deactivate any SSH key pairs if your private key is ever exposed.  


## Making a new config file

As a final step, you will need to add the path to your SSH private key to the file `~/.ssh/config` in your user's home directory. 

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


Open the config file (possibly again) and add the following, remembering to:

1. replace *albert.einstein* with your GitHub username.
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
git clone git@github.com:HypatiaOrg/HySite.git --recurse-submodules
```

> [!Warning]
> If you already cloned HySite using `https`, then you need to switch to `ssh` for push access.
> From the HySite directory, run:
> ```
> git remote set-url origin git@github.com:HypatiaOrg/HySite.git
> ```

# Optional: Clone the HyData repository

This is a private repository; you will need to be added to the HypatiaOrg organization to access it.

This is necessary for the operation and development of the Hypatia Catalog data processing pipeline.

```bash
cd HySite/backend/hypatia
git clone git@github.com:HypatiaOrg/HyData.git
cd ../../
```

The first time you clone a private repo with your SSH key, you will get a message about adding this Host to the known hosts file. In this case, you will type `yes` and continue.

![image](https://github.com/user-attachments/assets/d921b7e6-e4fb-4ca2-87ea-8777f0224ae5)

If this is a new SSH key on a host you have previously connected to, you will get a message saying that the identity file has changed. If you did not change your SSH key, this could be an attempt to impersonate GitHub and steal your data.

However, if you did change your key, then you will need to go to the known_hosts file and delete the line for GitHub.

```
nano ~/.ssh/known_hosts
```

or on Windows

```
Notepad ~\.ssh\known_hosts
```






