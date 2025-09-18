
📌 Basic Git Commands

What command initializes a new Git repository?
(Expected: git init)

How do you clone a remote repository to your local system?
(Expected: git clone <repo_url>)

What’s the difference between git pull and git fetch?

How do you check the current status of your Git repository?
(Expected: git status)

Which command shows the commit history of a repository?
(Expected: git log)

How do you stage a file for commit?
(Expected: git add <filename> or git add .)

What command is used to commit staged changes with a message?
(Expected: git commit -m "message")

📌 Branching and Merging

How do you create a new branch in Git?
(Expected: git branch <branch_name>)

How do you switch to an existing branch?
(Expected: git checkout <branch_name> or git switch <branch_name>)

How do you merge one branch into another?
(Expected: git merge <branch_name>)

What’s the difference between git merge and git rebase?

How do you delete a branch locally and remotely?

Local: git branch -d <branch_name>

Remote: git push origin --delete <branch_name>

📌 Undoing Changes

How do you unstage a file after adding it with git add?
(Expected: git reset <filename>)

How do you discard changes in a working directory file?
(Expected: git checkout -- <filename> or git restore <filename>)

How do you reset a repository to a previous commit?
(Expected: git reset --hard <commit_id>)

What’s the difference between git reset, git checkout, and git revert?

📌 Remote Repositories

How do you add a new remote repository?
(Expected: git remote add origin <url>)

How do you push local changes to a remote repository?
(Expected: git push origin <branch_name>)

What command is used to see all remote URLs?
(Expected: git remote -v)

How do you fetch all remote branches?
(Expected: git fetch --all)

📌 Advanced & Useful Commands

How do you view differences between commits or branches?
(Expected: git diff, git diff <commit1> <commit2>)

What command allows you to interactively edit commits before pushing?
(Expected: git rebase -i)

How do you stash and reapply changes?

Stash: git stash

Apply: git stash apply

How do you squash multiple commits into one?
(Expected: git rebase -i HEAD~n)

How do you see who modified a particular line in a file?
(Expected: git blame <file>)

How do you clean untracked files from the working directory?
(Expected: git clean -f)

How do you cherry-pick a commit from another branch?
(Expected: git cherry-pick <commit_id>)

How do you amend the last commit?
(Expected: git commit --amend)

What’s the difference between git reflog and git log?

How do you tag a commit and push tags to remote?

Create: git tag v1.0

Push: git push origin v1.0

👉 Would you like me to also create sample answers (with explanations and examples of when to use each command), so you can use them for interview prep?
