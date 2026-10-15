# Git Basics

## Set up and clone

### 1. Create a Local Repository

```bash
git init
```

Initializes a new Git repository inside an existing local directory. Creates a hidden `.git` folder to track file history from that point forward.
### 2. Global User Configuration
If you want to commit/push from a local folder without setting these, git will complain and ask you to identify yourself.

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Sets global identity for all local repositories. Run this once per machine so commits are properly attributed on GitHub.

#### 2.1 Switching the identity for the selected repository

Inside the repository:
```bash
git config user.name "Your Work Name"
git config user. Email "work-email@company.com"
```

All commits to that repo will be signed with the 'work-email' now.

### 3. Establishing a connection between Local and Remote repositories

#### Scenario 1: Associating an existing local repo with a new/empty GitHub repo
##### Creating a new repository on GitHub
1. On github.com, click on a plus icon in the top-right toolbar.
2. Select "New repository"
3. Choose an owner (you/your organisation) and a name for the repository; select visibility (private/public).
4. Click on the green "Create repository" button at the bottom of the page. 
You can then use the HTTPS link on the next page to link your local repo to this GitHub repo.

##### Associating a local repository with the GitHub repository 
In your local repository, run:

```bash
git remote add origin <repository-url>
```

Sets the remote repository (e.g., a repo hosted on GitHub) for the local repo. `origin` is the standard shorthand name used to refer to the remote server. This does not copy any of the files to the remote repo. This can be done with *git push*. 
```bash
git push <remote> <branch>
```
Adding *-u* when you push sets the default remote and branch:
```bash
git push -u origin main
```
So that next time you push, you can just use:
```bash
git push
```
#### Scenario 2: Copying an existing GitHub repo into a local repo

```bash
git clone <repository-url>
```

Downloads a complete copy of an existing GitHub repository to your local machine. Automatically links the local repo to `origin`. This will also set the default *remote* and *branch*.



### 4.  Check Workspace Status

```bash
git status
```

Displays modified, staged, and untracked files in the working directory, all of which will be explained in the next sections.

***

## Make changes, commit and push

> **Action: Make some changes to the files in the local repository** 
### 1. Stage Changes

```bash
git add <filename>   # or git add . to stage everything
```

Adds modified or new files to the commit staging area (index).  Changes in the staged files will become part of the repository's history when committed.
### 2. Remove Files from Repo

```bash
git rm <filename>           # removes from disk & staging
git rm --cached <filename>  # keeps on disk, stops tracking
```

Deletes a tracked file from version control and stages the deletion. Use `--cached` if the file should remain locally but be ignored on GitHub.

### 3. Add Files to `.gitignore`


```plaintext
# inside .gitignore file:
*.log
.env
node_modules/
```

Prevents specified files, folders, or patterns from being tracked. Ideal for build artifacts (`dist/, build/, logs`), environment secrets (credentials, API keys), big datasets, local user configurations.

### 4. Commit Staged Changes

```bash
git commit
```
```
Type the commit message in the opened editor -> Save -> Close 
```
or you can commit in a single command by adding the commit message to the command line:

```bash
git commit -m "Clear descriptive commit message"
```

Saves the staged changes along with the commit message into the repository's history. Try to write meaningful messages explaining _why_ the change was made.
Each commit functions like a snapshot in time, giving you an opportunity to look at the state of the repository at a specific point in the repository's history. 

### 6. Unstage Changes

To remove the changed file from the commit. **NB!** Always include *--staged*, or all the changes to the file will be erased, and the file reverted to the most recent version in the history. 

```bash
git restore --staged <file>
```

To undo the changes introduced by a commit X:
```bash
git revert <commit-X-SHA>
```

### 7. View Commit Log


```bash
git log --oneline
```

Shows chronological commit history. Adding `--oneline` simplifies the output to single-line summaries with short hashes for quick scanning.

### 8. View Graphical Branch History

```bash
git log --graph --oneline --all
```

Renders an ASCII text graph in the terminal showing branch splits, history paths, and merge points across all branches.

### 9. Compare Two Commits
#### 9.1 Compare uncommitted changes to your latest commit
```bash
git diff           # shows unstaged changes
git diff --staged  # shows staged changes ready to commit
```
#### 9.2 Compare two specific commits

```bash
git diff <commit-hash-1> <commit-hash-2>
```

Displays line-by-line code differences between two specific commits. 

### 10. Amend the Most Recent Commit

```bash
git commit --amend -m "Updated commit message"
```

Modifies the most recent commit to update its message or include newly staged files. **NB! Only** use this for commits that have not been pushed yet.

### 11. Discard Local Working Changes

```bash
git restore .
```

Discards all uncommitted changes in tracked files, resetting them to the latest commit. Use `git clean -fd` to remove untracked files/directories.

### 12. Cherry-Pick Commits


```bash
git cherry-pick <commit-hash>
```

Applies the exact changes from a single commit on another branch onto your current branch without merging the whole branch.

### 13. Stash Work Temporarily

```bash
git stash       # save uncommitted changes
git stash pop   # re-apply saved changes
```

Shelves uncommitted working directory changes so you can switch branches or pull updates without committing unfinished work. `git stash pop` restores the stashed changes and removes them from stash list.

### 14. Push Changes to Remote


```bash
git push origin <branch-name>
```

Uploads local branch commits to the remote GitHub repository. Use `git push -u origin <branch-name>` the first time to set tracking defaults.


***


## Branches
### 1. Create a Branch

```bash
git switch -c <new-branch-name>
```

Creates a new independent line of development and immediately switches to it. (Can also use `git branch <new-branch-name>` to create without switching).

### 2. Switch Branches


```bash
git switch <branch-name>
```

Switches active working directory to another existing branch. 

### 3. Merge Branches

```bash
git switch main
git merge devel
```

Combines commit history from `devel` into your active branch (`main`). Run from the target branch receiving the changes.

### 4. Squash Commits

```bash
git merge --squash <branch-name>
# or interactively: git rebase -i HEAD~3
```

Combines multiple small or interim commits into a single clean commit. Useful for hiding messy development history before merging into `main`.

### 5. Rebase Branches

```bash
git switch feature
git rebase main
```

Re-applies feature branch commits on top of the latest `main` commit. Creates a linear, cleaner commit history compared to standard merge commits.

> ### Merge vs Rebase vs Squash
> Git **merge** gives us a complete picture of the commit history and branch evolution (i.e., preserving all the commits on development branches).
> Git **rebase** tidies up the commit history by moving commits to the main branch tip.
> **Squash and commit** consolidates all the branch commits into one and merges it into main (i.e., losing the detailed history, but more compact).

### 6. Pull a Specific Remote Branch

#### Scenario 1: You already have the local branch configured

```bash
git switch <branch-name>
git pull
```
Fetches remote updates and merges them directly into your current local branch.

#### Scenario 2: The branch exists on remote (e.g., GitHub), but not locally yet
```bash
git fetch origin
git switch <branch-name>
```
Git automatically detects `origin/<branch-name>`, creates an identical local branch, links it to track the remote branch, and switches to the branch.

### 7. Fetch Changes Without Merging

```bash
git fetch origin
```

Downloads remote commits, refs, and branches without altering your working directory. Allows safe inspection of incoming changes before integration.

### 8. Delete a Branch


```bash
git branch -d <branch-name>
```

Deletes a local branch once it has been merged. Use `-D` instead of `-d` to force-delete an unmerged branch.


