The most recommended workflow in most project using Git, is git-flow.

# Git-flow
<img src="https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F53309%2F06140121-a0b6-427f-c149-6858c149738e.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=ad570ed30807a4971b82546f6c4f8892" width="400">

# Naming / Operation Rules
In using git-flow, there are some rules that needs to be followed.  
Especially for branches.  

## Branch
### master
**Branch name: ```master```**  
Branch to manage codes that are ready to deliver or released codes.  
Nobody is allowed to directly edit this branch.  

### develop
**Branch name: ```develop```**    
Branch to manage in-develop codes.  
Nobody is allowed to directly edit this branch.  

### feature
**Branch name: ```feature/<issue-number>```**  
Branch to manage main developing tasks.  
1 feature branch should be made for 1 issue.  
All feature branches are to be created from develop branch, and merged into develop branch.  

#### release
**Branch name: ```rel/<version-name>```**  
Branch to manage release tasks.  
All updates for release, such as updating version info, should be done in this branch.  
All release branches are to be created from develop branch, and merged into BOTH develop and master branch. 

#### hot-fix
**Branch name: ```hotfix/<issue-number>```**  
Branch for urgent bug-fix and updates of released version.  
All hot-fix branches are to be created from master branch, and merged into BOTH develop and master branch.   

## Commits
When you make any updates with codes/files, you will need to commit your changes, and then push to server.
Every commit MUST have comment that can understand the change, and have ```#<issue-number>``` at the end to link with each issue.

Example: ```Update BaseUnit members to match new spec updates #10```


## Issue
Issue is basically "tasks" for project.  
Whenever there is new tasks, new issue must be created in GitLab.  
And within each issue, there are several rules that must be followed to manage issues.  

### Keep title clear
Is the issue content understandable with just title?  
Make sure EVERYBODY (including non-developer, non-team member) can understand what the issue is.

### Keep the content clear with info
Is the issue content clear with enough information?  
EVERYBODY needs to be able to understand "what the problem is", "what the goal is" and "how it can be achieved".

### Clarify related issue
For issue that are related with other issue, clarify it with writing ```Related: #<issue-number>``` within description.
So everybody can know that issue is related with the specified issue.

### Set assignee
Issue is basically TODO list.  
So when making issue, make sure assignee is set.  
IF the PIC is not decided yet, assignee can be left empty.

### Managing estimate and actual spent time.
In GitLab, estimate can be registered by adding following comment.  

- ```/estimate <○h>```  

And also spent time can be added on every time adding following comment.  

- ```/spend <○h>```  

## Pull Request
Pull request is a request for reviewing and merging branches.
When pull request is made and assignee is set, reviewer is expected to check all code diffs, comment if any update or checks are needed, and merge if the code is perfect and ready for merge.
Also in pull request, there are several rules that must be followed.

### Set assignee
Since pull request is request for review and merge, you MUST set assignee every time.

### Clarify linked issue
Pull request should be based on 1 issue.
So for each pull request, it must be clarified "which issue this pull request is linked to" and "which issue this pull request will close".

To specify these, add following contents to pull request description.

#### Related Issue
- ```Related: #<issue-number>```

#### Closes Issue
- ```Closes: #<issue-number>```

---

# Words
## Git
## GitHub
## GitLab
## バージョン管理システム
## 分散型バージョン管理システム
## 集中型バージョン管理システム
## Repository
## Issue
## Branch
## Commit
## Push
## Local
## Remote

---

## Templates
### Issues
