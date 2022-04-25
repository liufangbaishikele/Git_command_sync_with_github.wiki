# Git: sync_local_with_github

This is a note to give you a quick tour to walk you through several main steps when you want to git both locally and remotely and make sure they Sync with each other.

##### Step #1 First, you need to make sure you have registered a GitHub account and you know how to code in terminal
##### Step #2 Seconda, set up your SSH key for git clone via SSH link
```
vim ssh-keygen -o -t rsa -C "fliu21@vols.utk.edu"
```
>NOTE: it will ask you for a file name to store this SSH key as a long string instead of the cute figure it prints onto the screen. During this setup, you will be asked for a password, you can definitely skip and confirm no password. Then it will automatically output the SSHbkey within the file you give it. Now, you copy and paste the key into your GitHub SSH Key (setting > SSH key >add new SSH key)

##### Step #3 Third, create a new GitHub repo, during this creation of a new repo from GitHub, it will ask you whether a README, license is needed. You can add both at your preference.
 
### Step #4 Git clone 

 