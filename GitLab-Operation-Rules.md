The most recommended workflow in most project using Git, is git-flow.

# Git-flow
![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F53309%2F06140121-a0b6-427f-c149-6858c149738e.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=ad570ed30807a4971b82546f6c4f8892)

# Naming / Operation Rules
In using git-flow, there are some rules that needs to be followed.
Especially for branches.

## Branch
### master
**Branch name: master**  
Branch to manage codes that are ready to deliver or released codes.  
Nobody is allowed to directly edit this branch.  

### develop
**Branch name: develop**  
Branch to manage in-develop codes.  
Nobody is allowed to directly edit this branch.  

### feature
**Branch name: feature/<issue-number>**  
Branch to manage main developing tasks.  
1 feature branch should be made for 1 issue.  
All feature branches are to be created from develop branch, and merged into develop branch.  

#### release
**Branch name: rel/<version-name>**  
Branch to manage release tasks.  
All updates for release, such as updating version info, should be done in this branch.  
All release branches are to be created from develop branch, and merged into BOTH develop and master branch. 

#### hot-fix
**Branch name: hotfix/<issue-number>**  
Branch for urgent bug-fix and updates of released version.  
All hot-fix branches are to be created from master branch, and merged into BOTH develop and master branch.   


- branch-name : <branch-type>/<issue#>-<issue-content>
## Issue
- 1 issue 1 branch
- If issue is related with other issue, add “related: #<issue#>
- Always write content of issue. All reference, concerns, goals must be clear.
- When starting issue, comment “/estimate <○h>“
- When closing issue, comment “/spend <○h>”
- 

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
