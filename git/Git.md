<br /> **Table of Contents** :
>
> *[1. Introduction to Git](#introduction_to_git)* <br />
> *[2. What is a Version Control System](#what_is_a_version_control_system)* <br />
> *[3. Why Do We Need a VCS](#why_do_we_need_a_vcs)* <br />
> *[4. Benefits of VCS](#benefits_of_vcs)* <br />
> *[5. Different VCS Available](#different_vcs_available)* <br />
> *[6. What is Git](#what_is_git)* <br />
> *[7. What is a Repository](#what_is_a_repository)* <br />
> *[8. Git Workflow and File States](#git_workflow_and_file_states)* <br />
> *[9. How to Use Git](#how_to_use_git)* <br />
> *[10. Basic Git Commands](#basic_git_commands)* <br />
> *[11. Branching](#branching)* <br />
> *[12. Comparing, Updating and Checking Commits](#comparing_updating_and_checking_commits)* <br />
> *[13. Submodules](#submodules)* <br />
> *[14. Git Checkout and Removing Files](#git_checkout_and_removing_files)* <br />
> *[15. .gitignore](#gitignore)* <br />
> *[16. Maintain Tags](#maintain_tags)* <br />
> *[17. Git Stash](#git_stash)* <br />
> *[18. Git Rename](#git_rename)* <br />
> <br />

# 1. Introduction to Git <a id="introduction_to_git"></a>

**Simply Remember** : Git is a version control system used by developers and also an integral part of DevOps.

<br />

# 2. What is a Version Control System <a id="what_is_a_version_control_system"></a>

**Simply Remember** : A Version Control System (VCS) allows you to revert files back to a previous state, and review changes made over time.

- These days when software is developed, it is not developed with the mind-set that there will only be one piece of code that will be deployed and that's it.
- These days smaller snippets of code are deployed in regular successions with regular feedback. This leads to many different versions of the code.
- And that creates a need to organize the code and all of its different versions of it. This is where Version Control comes in. It is a practice of managing and storing different versions of a source code.
- This is especially the case with larger companies that have multiple projects and multiple teams working within it.

<br />

# 3. Why Do We Need a VCS <a id="why_do_we_need_a_vcs"></a>

- The purpose of a VCS is, as the name suggests, it controls the different versions of the code.
- The idea of a VCS meshes very well with the DevOps ideology.
- It allows for quick delivery of code and automatic job triggering.
- This allows for easy automation of the whole software development pipeline.

<br />

# 4. Benefits of VCS <a id="benefits_of_vcs"></a>

- Control over your code.
- Security.
- Fast Delivery.
- Availability.

<br />

# 5. Different VCS Available <a id="different_vcs_available"></a>

- Git
- Mercurial

<br />

# 6. What is Git <a id="what_is_git"></a>

**Simply Remember** : Git is a Distributed Version Control System for tracking changes in computer files and co-ordinating work on those files among multiple people.

- Git is an open source version control system that allows the user to keep track of all the changes that have been made to the source code of the software.
- Git is a version control system.
- Git helps you to keep track of the changes you make to your code.
- Git also helps you synchronise code between multiple people.
- **Difference in Git and GitHub** : Git is a tool that helps you to track all changes like pushing and pulling. And GitHub is a dedicated storage repository to store versions of the system.
- Full form is Global Information Tracker. It is developed by a group of Linux developers.
- Having system compatibility and repository compatibility.
- It is much faster than any other VCS.

<br />

# 7. What is a Repository <a id="what_is_a_repository"></a>

**Simply Remember** : A repository, a.k.a. repo, is nothing but a collection of source code.

<br />

# 8. Git Workflow and File States <a id="git_workflow_and_file_states"></a>

- There are four fundamental elements in the Git workflow:
  - Working Directory
  - Staging Area
  - Local Repository
  - Remote Repository

- Untracked & Staged files.

![Git File States Diagram](./images/git-file-states-diagram.png)

1. **It can be staged** : Which means the files with the updated changes are marked to the committed to the local repository but not yet committed.
2. **It can be modified** : Which means the files with the updated changes are not yet stored in the local repository.
3. **It can be committed** : Which means that the changes you made to your file are safely stored in the local repository.

- `git add` is a command used to add a file that is in the working directory to the staging area.
- `git commit` used to add all files that are staged to the local repository.
- `git push` used to add all committed files in the local repository to the remote repository.
- `git fetch` used to get files from the remote repository to the local repository but not into the working directory.
- `git merge` used to get the files from the local repository into the working directory.
- `git pull` used to get the files from the remote repository directly into the working directory.

<br />

# 9. How to Use Git <a id="how_to_use_git"></a>

1. Install Git from // git-scm.com
2. Create account on GitHub or GitLab
3. After Git installation of Git, do verification
   - i) open Git bash.
   - ii) type
     ```bash
     git --version   // check version
     ```
4. Set username & email
   - i) type
     ```bash
     git config --global user.name "Yr User"
     ```
   - ii) type
     ```bash
     git config --global user.email "Yr email"
     ```

## Working with Git (Inside working directory)

- Create a folder and traverse to that folder using git bash.

```bash
ie $ cd h/assignments/assignment_3/MuskCult (master)
$ MuskCult (master)
$ git status.
$ git init.
```

## Add Files to the Staging Area for Commit

```bash
$ touch index.html        (create file)
$ touch [unclear].md      (create file)
```

- `git add .` // to add all the files in the local repo & stages them for commit.

```bash
$ git add .
or
$ git add READE.md
```

- Make changes and again type

```bash
$ git add .
```

## Now Commit Changes You Made to Your Git Repo

```bash
$ git commit -m "first commit"
```

## How to Check the Commit or Not

```bash
$ git log.
or
$ git log --oneline      // to see in oneline
or
$ git log --oneline -3   // to see only -3 commit
```

## Making Connection with Remote Repo and Push the Local Repo to the Remote Repo

- alias : origin

```bash
$ git remote add origin https://gitlab---
$ git remote
or
$ git remote -v
```

```bash
$ git push -u origin master
```

- `-u` : keep tracking between local & remote repo

<br />

# 10. Basic Git Commands <a id="basic_git_commands"></a>

## 1. Create New Repository

```bash
$ git init
```

## 2. Clone Remote Repository

```bash
$ git clone url.
```

## 3. Push Local Repo to Remote

```bash
$ git push -u <remote_name><local_branch_name>

$ git push -u origin master
```

## 4. Git Staging Area

```bash
$ git add.
```

- Here files handled which are going to be a part of the next commit.

## 5. Git Add File

```bash
$ git add.
$ git add 1.txt 2.txt
```

## 6. Git Discard File

```bash
$ git checkout -f
```

## 7. Git Commit Changes

```bash
$ git commit -m "gc"
```

## 8. Git Push Changes to Origin

```bash
$ git push -u origin master   for 1st time
$ git push   // By default / prevision defined path.

$ git push origin --delete branch_name
```

<br />

# 11. Branching <a id="branching"></a>

## Delete Remote Branch

```bash
$ git push <remote_name> --delete <branch_name>
or
$ git push <remote_name> :<branch_name>
```

## 9. Create New Branch

```bash
git checkout -b home_branch
```

## 10. Switch Between Branch

```bash
git checkout branch
```

## 11. Delete Branch

```bash
git branch -d local BranchName
or
git branch -D local BranchName
```

- `-d` : delete only if it has already pushed & merged
- `-D` : delete even if not pushed or merged to remote

## 12. Push Branch to Remote Repository

```bash
$ git push -u origin branch_name
```

## 13. Merge Change from Another Branch

```bash
$ git checkout BranchB   (destination branch)
$ git merge BranchA      (it will merge BranchB with BranchA, here you have merged code in branch B)
```

- If you want to push your branch code to remote repo then do

```bash
$ git push origin master
```

## 14. View Difference Between 2 Branches

```bash
$ git diff branch_1 .. branch_2
or
$ git diff branch_1 ... branch_2
```

- diff between common ancestor.

<br />

# 12. Comparing, Updating and Checking Commits <a id="comparing_updating_and_checking_commits"></a>

## 15. Compare Commits Between Branch

```bash
$ git diff log branch_1 ... branch_2
```

## 16. Update Local Repo with Remote Changes

```bash
$ git pull origin master
```

## 17. Check Commit Logs

```bash
$ git log   or   $ git log -2 master
```

## 18. Check Commit Status

```bash
$ git show <commit-id>
```

<br />

# 13. Submodules <a id="submodules"></a>

## Advance

## 19. Adding an Existing Git Repository as a Submodule

- Adding an Existing git repository as a submodule of the repository that we're working on.

```bash
$ git submodule add https://github.com/ etc /etc .
```

## 20. Pull with All Submodules

```bash
$ git pull --recurse-submodules
```

<br />

# 14. Git Checkout and Removing Files <a id="git_checkout_and_removing_files"></a>

## Git Checkout Command

- It match files with last / previous commit.

```bash
git checkout contact.html   -> for 1 file
git checkout -f             -> for all files.
```

## Git Removed Files from Staging Area

```bash
$ git rm --cached waste.html
```

## Remove File from Staging & Also from Working Directory

```bash
$ git rm waste.html
or
$ git rm -f waste.html
```

- `-f` : forced

<br />

# 15. .gitignore <a id="gitignore"></a>

## .gitignore.txt

| Pattern | Meaning |
| --- | --- |
| `mta/mylogs.log` | at particular path |
| `*.html` | all file .html outers |
| `css.cpp` | all css file in Repo |

<br />

# 16. Maintain Tags <a id="maintain_tags"></a>

## 1) Creating Tags

- You can create two types of tags : lightweight & annotated.

### i) Lightweight

- It is similar to a branch, it's just a pointer to a specific commit.

```bash
$ git tag v2.4-lightweight        - To create

$ git tag show v2.4-lightweight   - To show
```

### ii) Annotated

- In contrast, is stored as a full object in the Git database.

```bash
$ git tag -a v2.4 -m "This is my 2.4 version"
```

## 2) Listing Tags

```bash
$ git tag -
$ git tag -l "v12.*"
```

## 3) Pushing Tags

```bash
$ git push origin v2.4
$ git push origin --tags
```

## 4) Deleting Tags

```bash
$ git tag -d <tagname>
```

- Removing it from remote

```bash
$ git push origin :refs/tags/v2.4-lightweight
i.e
$ git push <remote> :refs/tags/<tagname>
```

## Checkout Tags

```bash
$ git checkout
          v2.4-lightweight
```

## Difference Between Two Tags

```bash
$ git diff tag1 tag2
$ git log tag1..tag2
```

<br />

# 17. Git Stash <a id="git_stash"></a>

**Simply Remember** : Stashing takes the dirty state of your working directory - that is, your modified tracked file and staged changes & saves it on a stack of unfinished changes that you can reapply at any time (even on a diff branch).

<br />

# 18. Git Rename <a id="git_rename"></a>

```bash
git mv foldername NewfolderName
```
