# About
In git, there are many commands and options available.
But it will be very hard for new users to learn ALL commands.
So in this document, I will only list up commands and options that are frequently used in development.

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
## Clone (download) project from GitLab.
Cloning repository.
```git clone <clone-url>```

2. Move to develop branch (working copy).
Command to move to existing branch.
```git checkout <branch-name>```

3. Create and move to new branch for your issue.
Command to make new branch and move to that branch.
```git checkout -b <branch-name>```

4. Develop.
No command, just code as usual with your editor.

5. Add your updates to commit target.
Command to check your change status.
```git status```

Command to add your specific file to commit target.
(All the file not set to commit target, will never be committed)
```git add <file-path>```

Command to add ALL file to commit target.
**(MAKE SURE YOU ARE NOT ADDING NON-NEEDED FILES)**
```git add .```

6. Commit (save).
7. Push (upload).
8. Create Merge request.
9. Be reviewed / update based on review feedback.
10. Merge.
11. Close issue.
