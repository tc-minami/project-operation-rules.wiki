# About
In git, there are many commands and options available.
But it will be very hard for new users to learn ALL commands.
So in this document, I will only list up commands and options that are frequently used in development.

For widows user, please install Ubuntu terminal or GitBash.
(Ubuntu terminal is more preferred since it supports more linux commands.)
https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/

## Project Flow
Before we go in detail of command, I will share the basic flow of project.

1. Clone (download) project from GitLab.
2. Move to develop branch (working copy).
3. Create and move to new branch for your issue.
4. Develop.
5. Add your updates to commit target.
6. Commit (save).
7. Push (upload).
8. Create Merge request.
9. Be reviewed / update based on review feedback.
10. Merge.
11. Close issue.


---

## Commands  
## 1. Clone (download) project from GitLab.  
Cloning repository.  
```git clone <clone-url>```  
  
## 2. Move to develop branch (working copy).  
Command to move to existing branch.  
```git checkout <branch-name>```  
  
## 3. Create and move to new branch for your issue.  
Command to make new branch and move to that branch.  
```git checkout -b <branch-name>```  

### TIP: Branch name.
Branch name must follow following rules.
1. For usual develop branch.
 - ```feature/<issue-number>-<issue-content>```
2. For hot-fix branch.
 - ```hotfix/<issue-number>-<issue-content>```
3. For release branch.
 - ```rel/<release-name>```

## 4. Develop.
No command, just code as usual with your editor.

## 5. Add your updates to commit target.  
Command to check your change status.  
```git status```  
  
Command to add your specific file to commit target.  
(All the file not set to commit target, will never be committed)  
```git add <file-path>```  
  
Command to add ALL file to commit target.  
**(MAKE SURE YOU ARE NOT ADDING NON-NEEDED FILES)**  
```git add .```  
  
## 6. Commit (save). 
Command to commit your files that are added to commit target.
```git commit -m "<commit-message> #<issue-number>"```

Also, you can omit option ```-m``` and write as following.
In this case, editor will be shown to enter commit message.
```git commit```

### TIPS: Commit message.
ALL commit MUST have commit message and issue number.
So please keep all commit message in following format.

```<some kind of commit message> #<issue-number>```

## 7. Push (upload).  
Command to push your branch and commits.
(origin specifies name of server to upload, which is usually origin)
```git push origin <branch-name>```

## 8. Create Merge request.  
No command is needed for this.

Make sure you clarify close/related issue.
Make sure you set assignee.

## 9. Be reviewed / update based on review feedback.  
No command is needed for this.

Make sure reviewer goes through every code.
If any update is needed, redo step 4 to 7.

## 10. Merge.  
No command is needed for this.

Reviewer will merge once your branch is ready for merge.

## 11. Close issue.  
No command is needed for this.

Make sure you (person who developed for issue) closes issue.
OR add ```Closes: #<issue-number>``` in merge request description, so issue gets closed automatically.
