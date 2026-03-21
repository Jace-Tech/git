# Git Basics

## 1. Version Control

Version Control is a system that track changes to files over time. It allows you to "time travel" by viewing or reverting to previous versions of your code, see who made specific changes, and collaborate with others without overwriting their work.

## 2. Git vs. GitHub

- **Git**: A distributed version control system (software) that runs locally on your machine to manage your code history.
- **GitHub**: A cloud-based hosting service that allows you to store your Git repositories online, share them with others, and use extra features like issue tracking and pull requests.

## 3. GitHub Alternatives

1. **GitLab**
2. **Bitbucket**
3. **Gitea**

## 4. Git Fetch vs. Git Pull

- **`git fetch`**: Only "looks" at the remote repository. It downloads the latest changes from the server to your local machine but **does not** merge them into your current working files.
- **`git pull`**: Downloads the changes and **automatically merges** them into your current branch.

## 5. Git Rebase

Rebasing is the process of moving a sequence of commits onto a new base commit. It helps keep your project history clean and linear.

- **Command**: `git rebase <target-branch>`

## 6. Git Cherry-pick

Cherry-picking allows you to pick a single specific commit from one branch and apply it to another. This is useful when you want a specific fix or feature without merging the entire branch.

- **Command**: `git cherry-pick <commit-hash>`
