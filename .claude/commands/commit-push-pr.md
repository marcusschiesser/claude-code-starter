---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git push:*), Bash(git branch:*), Bash(git diff:*), Bash(git log:*), Bash(git checkout:*), Bash(gh pr create:*), Bash(gh pr view:*)
description: Commit changes, push to remote, and create or update a pull request
---

## Context

- Current git status: !`git status`
- Current git diff (staged and unstaged changes): !`git diff HEAD`
- Current branch: !`git branch --show-current`
- Recent commits: !`git log --oneline -5`

## Your task

Based on the above context, perform the following workflow:

1. **Verify branch**:
   - Check if currently on `main` branch
   - If on main, STOP and ask user to create a feature branch first
   - If not on a branch (detached HEAD), ask user what branch to create

2. **Stage all changes**: Add all modified files to staging

3. **Create commit**: Write a descriptive commit message that:
   - Summarizes the changes made
   - Uses imperative mood (e.g., "Add feature" not "Added feature")
   - Can include detailed description if changes are complex

4. **Push to remote**: Push the current branch to origin with `-u` flag

5. **Create or update PR**:
   - If a PR already exists for this branch, note that it's been updated
   - If no PR exists, create one with:
     - Title that summarizes the changes
     - Body that includes a summary and test plan
     - Target branch: main

Use clear, concise commit messages and PR descriptions.
