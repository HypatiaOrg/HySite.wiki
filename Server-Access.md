Developers need access to the Hypatia Website server to perform updates.

# SSH config file

The ssh command `ssh hysite`, used in this file expects that you have the server in your ssh config file
at `~/.ssh/config` with the following lines

```
Host hysite
    User ubuntu
    Hostname hypatiacatalog.com
    ForwardX11 yes
    IdentityFile ~/.ssh/hysite-ssh-key.pem
```

Open the file with the editor and add the lines above.

# SSH key file
The key file is not included in the repository. You will need to get it from the server administrator.

The Key file may not come with the correct permissions. Please set it to be read-only with the following command

```bash
sudo chmod 400 ~/.ssh/hysite-ssh-key.pem
```

# SSH into the server

```bash
ssh hysite
```

The first time you connect, you will be asked to accept the server key.
Select `yes` to continue.

Log out with the command `exit`.