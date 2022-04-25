# Git: sync_local_with_github

This is a note to give you a quick tour to walk you through several main steps when you want to git both locally and remotely and make sure they Sync with each other.

### Step #1 Prep yourself four the tour
Registered a GitHub account and make sure you know how to code in terminal

### Step #2 Set up your SSH key for git clone via SSH link
```
ssh-keygen -o -t rsa -C "fliu21@vols.utk.edu" # This is used for UNIX Ubuntu users
ssh-keygen -t ed25519 -C "fliu21@vols.utk.edu" # This is used for my MacPro as the above one failed
```
>NOTE: it will ask you for a file name to store this SSH key as a long string instead of the cute figure it prints onto the screen. During this setup, you will be asked for a password, you can definitely skip and confirm no password. Then it will automatically output the SSHbkey within the file you give it. Now, you copy and paste the key into your GitHub SSH Key (setting > SSH key >add new SSH key)

### Step #3 Create a repo from github

Create a new GitHub repo, during this creation of a new repo from GitHub, it will ask you whether a README, a license is needed. You can add both in your preference.
 
### Step #4 Git clone your remote github repo to local directory

```
git clone git@github.com:liufangbaishikele/root_microbiome.git
cd root_microbiome
```
### Step #5 Git config within the cloned git repo

```
git config --global user.name "liufangbaishikele"
git config --global user.email XXXX@you_email

```

### Step #6 Create a new file locally and push it to GitHub

```
echo "Hello there" > Hello.sh
git add Hello.sh
git status # this to check if the above file is staged for commit
git remote -v # this will show you origin is the name for connecting the remote repo with this local repo
git commit -m "Add Hello script"
git push origin main
```

### Step #7 Change existing README or scripts and push to Github

```
sed 's,README,ReadMe,g' > README.sh
git add README.sh
git commit -m "Change README to ReadMe"
git push origin main
```

### Step #8 Locally remove, change file names and sync with Remote repo

```
rm license
mv README.sh README.md
git add .
git commit -m 'update files'
git push origin main
```

> /////// Alternatively, we can locally generate a repo and git push to remote repo /////////

#### create a new repo locally

```
echo "# Git_command_sync_with_github" >> README.md
git init
git add README.md
git commit -m "init commit"
git branch -M main
git remote add origin git@github.com:liufangbaishikele/Git_command_sync_with_github.git
git push -u origin main

```

#### Git push an existing repository from the command line

```
git remote add origin git@github.com:liufangbaishikele/Git_command_sync_with_github.git
git branch -M main
git push -u origin main
```



 