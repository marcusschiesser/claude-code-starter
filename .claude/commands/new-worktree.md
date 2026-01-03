---
allowed-tools: Bash(git fetch:*), Bash(git worktree:*), Bash(git branch:*), Bash(git status:*), Bash(pwd:*), Bash(ls:*)
description: Create a new git worktree based on the latest main branch
---

## Context

- Current directory: !`pwd`
- Current branch: !`git branch --show-current`
- Existing worktrees: !`git worktree list`
- Latest main commit: !`git log origin/main -1 --oneline`

## Your task

Create a new git worktree based on the latest main branch. Follow these steps:

1. **Fetch latest changes**:
   - Run `git fetch origin main` to ensure we have the latest main branch

2. **Ask for worktree name**:
   - Ask the user for a branch name for the new worktree
   - Suggest a descriptive name like `feature/new-feature` or `fix/bug-name`
   - The branch name will also be used for the worktree directory name

3. **Determine worktree location**:
   - Create the worktree as a sibling to the current worktree directory
   - If current path is `/path/to/project-main-worktree`, create new worktree at `/path/to/project-[branch-name]`
   - Extract the parent directory and project prefix from current directory

4. **Create worktree**:
   - Run `git worktree add -b [branch-name] ../[directory-name] origin/main`
   - This creates a new branch based on latest origin/main
   - The worktree will be created in a sibling directory

5. **Confirm success**:
   - List all worktrees to confirm creation
   - Provide the full path to the new worktree
   - Suggest the user can `cd` to the new worktree directory

## Important notes

- Each worktree is an independent working directory with its own branch
- Changes in one worktree don't affect others until pushed/merged
- The new worktree will be based on the latest `origin/main`
