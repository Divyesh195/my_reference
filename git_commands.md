# Use this commands to use Git

## 1. Push code to Github
```
git remote add origin repo_url

git branch -M main

git push -u origin main
```

To remove files from stating area
>git reset HEAD --

To remove origin 
>git remote remove origin

To see current origin
>git remote -v

If problem in push
>git pull --rebase origin main

## 2. clone a Repository

>git clone repo_url

## 3. Git Ignore commands

This command will ignore all .txt files in repository
> *.txt

This command will ignore all folders named "node_modules"
>node_module

This commands will ignore all png files by not in "screenshots" folder
>*.png

>!/screenshots/*.png

## 4. To create another branch or chnage branch

This command will move to the other existing branch
>git checkout branch-name

Thiw command will create a new branch and move to it
>git checkout -b new-branch-name

## 5. Restoring commands

This command will restore the modified file to its previous state (as per last commit). File should not be commited or in staging area.
```
git checkout file.txt
```


## 6. GIT user/accounts

Check current Git identity
```
git config --global user.name

git config --global user.email
```

Change the git identity
```
git config --global user.name "Your Name"

git config --global user.email "your-email@example.com"
```

To remove looged github account

```
1. search Credential Manager
2. Open Windows Credentials
3. Find an entry such as git:https://github.com , and remove it
4. On next push it will ask for login
```

## Learn GIT with GUI

#### https://learngitbranching.js.org/
