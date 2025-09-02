# Git Workflow Guide

This guide outlines the Git workflow for this project.

# 1. Getting Started

## 1.1. Global Git Configuration

Before you start working with Git, you should configure your username and email address. This information will be used in every commit you create.

1.  **Set your username:**
    ```bash
    git config --global user.name "Your Name"
    ```

2.  **Set your email address:**
    ```bash
    git config --global user.email "your.email@example.com"
    ```

## 1.2. Creating a Repository

This section guides you through creating a new local repository, connecting it to a remote repository, and pushing your first commit.

1.  **Initialize a new Git repository:**
    This creates a new `.git` directory in your project folder.
    ```bash
    git init
    ```

2.  **Add your project files to the staging area:**
    This prepares your files for the first commit.
    ```bash
    git add .
    ```

3.  **Make your first commit:**
    ```bash
    git commit -m "Initial commit"
    ```

4.  **Create a new repository on a remote hosting service (like GitHub, GitLab, or Bitbucket).**
    After creating the repository, you will get a URL for it.

5.  **Connect your local repository to the remote repository:**
    Replace `<remote-repository-url>` with the URL you got in the previous step.
    ```bash
    git remote add origin <remote-repository-url>
    ```

6.  **Verify the remote connection:**
    ```bash
    git remote -v
    ```

7.  **Push your initial commit to the remote repository:**
    This command pushes the commits from your local `main` branch to your remote repository named `origin`. The `-u` flag sets the remote `main` branch as the upstream branch for your local `main` branch.
    ```bash
    git push -u origin main
    ```

# 2. Core Git Workflow

## 2.1. Branching Strategy

We use a branching model based on Gitflow.

### 2.1.1. Main Branches

The main branches are:

*   `main`: This branch represents the production-ready state of the project.
*   `develop`: This is the main development branch where all completed features are merged.

### 2.1.2. Feature Branches

*   All new features should be developed in a feature branch.
*   Feature branches should be branched off of the `develop` branch.
*   The naming convention for feature branches is `feature/<feature-name>`.

### 2.1.3. Release Branches

*   When the `develop` branch has enough features for a release, a release branch is created.
*   The naming convention for release branches is `release/<version-number>`.
*   No new features should be added to a release branch. Only bug fixes and documentation generation should be done here.

### 2.1.4. Hotfix Branches

*   If a critical bug is found in production, a hotfix branch is created from the `main` branch.
*   The naming convention for hotfix branches is `hotfix/<hotfix-name>`.
*   Once the hotfix is complete, it is merged into both the `main` and `develop` branches.

## 2.2. Development Workflow

1.  **Create a feature branch:**
    ```bash
    git checkout develop
    git pull
    git checkout -b feature/<feature-name>
    ```

2.  **Develop the feature:**
    *   Make commits to the feature branch.
    *   Push the feature branch to the remote repository.

3.  **Create a pull request:**
    *   When the feature is complete, create a pull request to merge the feature branch into the `develop` branch.
    *   The pull request should be reviewed by at least one other developer.

4.  **Merge the pull request:**
    *   Once the pull request is approved, it can be merged into the `develop` branch.
    *   Delete the feature branch after it is merged.

## 2.3. Commit Messages

*   Commit messages should be clear and concise.
*   They should follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

## 2.4. Viewing History and Changes

*   **`git log`**: View the commit history. Some useful flags include:
    *   `--oneline`: Shows a compact, one-line history.
    *   `--graph`: Displays the commit history as a graph.
    *   `--decorate`: Shows where branches and tags point.
*   **`git diff`**: View changes between commits, branches, or files.
*   **`git blame <file>`**: See who last modified each line of a file.

## 2.5. Stashing Changes

Use `git stash` to temporarily save changes that are not ready to be committed.

*   **`git stash`**: Save your modified and staged changes.
*   **`git stash list`**: List all your stashes.
*   **`git stash pop`**: Re-apply the most recent stash and remove it from the stash list.

# 3. Advanced Git Workflow

## 3.1. Undoing Changes

*   **Discard local changes in a file:**
    ```bash
    git checkout -- <file>
    ```
*   **Unstage a file:**
    ```bash
    git reset HEAD <file>
    ```
*   **Revert a commit (creates a new commit that undoes the specified commit):**
    ```bash
    git revert <commit-hash>
    ```
*   **Reset to a previous commit (can be dangerous, especially with `--hard`):**
    *   `--soft`: Moves the branch pointer but keeps your changes staged.
    *   `--hard`: Discards all changes since the specified commit.
    ```bash
    git reset --soft <commit-hash>
    git reset --hard <commit-hash>
    ```

## 3.2. Resolving Merge Conflicts

When a merge or rebase fails, it's often due to a merge conflict. Here's how to resolve one:

1.  **Identify the conflicting files** (`git status`).
2.  **Open the files and look for the conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`).
3.  **Edit the files to resolve the conflicts**, keeping the parts you want and removing the markers.
4.  **Stage the resolved files** (`git add <file>`).
5.  **Continue the merge or rebase** (`git merge --continue` or `git rebase --continue`).

## 3.3. Interactive Rebase

Use interactive rebase to clean up your commit history before creating a pull request.

```bash
git rebase -i HEAD~<number-of-commits>
```

This will open an editor where you can:

*   `squash`: Combine multiple commits into one.
*   `reword`: Change a commit message.
*   `edit`: Stop to edit a commit.
*   `reorder`: Change the order of commits.

## 3.4. Cherry-Picking Commits

Apply a specific commit from one branch to another.

```bash
git cherry-pick <commit-hash>
```

## 3.5. Tagging for Releases

Create tags to mark specific points in history, like a version release.

*   **Create an annotated tag:**
    ```bash
    git tag -a v1.0.0 -m "Version 1.0.0"
    ```
*   **Push tags to the remote repository:**
    ```bash
    git push --tags
    ```

# 4. Submodule Management

## 4.1. Adding a Submodule

To add a new submodule to this repository, follow these steps:

1.  **Add the submodule:**
    ```bash
    git submodule add <repository-url> <path>
    ```
    For example:
    ```bash
    git submodule add https://github.com/example/project.git sub/project
    ```

2.  **Commit the changes:**
    ```bash
    git commit -m "Add <submodule-name> submodule"
    ```

3.  **Push the changes:**
    ```bash
    git push
    ```

## 4.2. Updating a Submodule

To update a submodule to the latest commit on its remote branch, follow these steps:

1.  **Navigate to the submodule directory:**
    ```bash
    cd <path-to-submodule>
    ```

2.  **Switch to the desired branch and pull the latest changes:**
    ```bash
    git checkout main
    git pull
    ```

3.  **Return to the parent repository and commit the changes:**
    ```bash
    cd ..
    git add <path-to-submodule>
    git commit -m "Update <submodule-name> submodule"
    ```

4.  **Push the changes:**
    ```bash
    git push
    ```

## 4.3. Updating a Submodule with Local Changes

If you have made local changes to a submodule and want to incorporate updates from the submodule's upstream repository, you'll need to rebase your changes.

1.  **Navigate to the submodule directory:**
    ```bash
    cd <path-to-submodule>
    ```

2.  **Commit your local changes:**
    Make sure all your work is committed.
    ```bash
    git add .
    git commit -m "My local changes"
    ```

3.  **Fetch the latest changes from the submodule's remote:**
    ```bash
    git fetch
    ```

4.  **Rebase your local commits on top of the upstream changes:**
    Let's say the submodule's main branch is `main`.
    ```bash
    git rebase origin/main
    ```

5.  **Handle any merge conflicts:**
    If there are conflicts, Git will pause the rebase and ask you to resolve them.
    *   Edit the conflicting files.
    *   Use `git add <file>` to stage the resolved files.
    *   Continue the rebase with `git rebase --continue`.

6.  **Return to the parent repository:**
    ```bash
    cd ..
    ```

7.  **Commit the updated submodule:**
    The parent repository will now see that the submodule is pointing to a new commit.
    ```bash
    git add <path-to-submodule>
    git commit -m "Update submodule with local changes"
    ```

8.  **Push your changes:**
    ```bash
    git push
    ```