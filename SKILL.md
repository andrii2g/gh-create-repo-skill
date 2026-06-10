---
name: gh-create-repo
description: Create a new GitHub repository and bind the current local folder to it as the repository root. Use when Codex needs to create a public or private GitHub repo for a specific owner, initialize Git in the current folder, ensure the default branch is `main`, add an initial commit when needed, connect `origin`, push the branch, and resolve Windows `safe.directory` issues if they block Git operations.
---

# Gh Create Repo

Create the repository end to end instead of stopping after partial setup. Prefer a normal initialized state that GitHub Desktop or VS Code will recognize immediately.

## Inputs

Expect these parameters in the user request or infer them from nearby context:

- `<github-username>`: required owner for the new repository
- `<repo-name>`: required repository name
- visibility: default to public unless the user says private
- source folder: default to the current working directory

## Workflow

1. Verify the target account.

- Check whether the active GitHub connector account matches `<github-username>`.
- If it does not match, verify whether local `gh` CLI is authenticated as `<github-username>`.
- Use the auth path that actually matches the requested owner. Do not silently create the repository under a different account.

2. Inspect the current folder.

- Check whether the folder is already a Git repository.
- If Git is not initialized, run `git init -b main`.
- If Git is initialized on another default branch and there are no commits yet, switch to `main`.
- Check whether the folder is empty except for `.git`.

3. Make the repository look initialized to normal tools.

- If the folder has no tracked files yet, add a minimal `README.md`.
- Create an initial commit so GUI tools such as VS Code detect a normal repository state.
- If the folder already contains user files, do not add placeholder files unnecessarily.

4. Create the remote repository.

- Create `<github-username>/<repo-name>` with the requested visibility.
- If the repository already exists, do not recreate it; instead, wire the local repository to the existing remote after confirming that this is intended.

5. Wire local and remote together.

- Add `origin` pointing to the new repository URL if it is missing.
- If `origin` exists but points somewhere else, stop and confirm before changing it.
- Push `main` with upstream tracking.

6. Resolve Windows ownership friction when needed.

- If push or other Git operations fail with a dubious ownership or `safe.directory` error, add the current repository path to Git's global `safe.directory` list for the real Windows user.
- Retry the blocked Git command after fixing trust.

7. Verify the final state.

- Confirm the repository root path with `git rev-parse --show-toplevel`.
- Confirm the active branch and upstream with `git status --short --branch`.
- Confirm `origin` with `git remote -v`.
- Report the GitHub repository URL.

## Guardrails

- Preserve existing user files and unrelated Git state.
- Never use a different GitHub owner than `<github-username>` without explicit confirmation.
- Prefer `main` as the default branch.
- If the folder is empty and the user wants a visibly initialized repository, create the initial commit before finishing.

## Output

Report:

- the repository URL
- whether Git was newly initialized or already present
- whether an initial commit was created
- whether `origin` was added or reused
- whether any `safe.directory` fix was required

## Example Prompt

Use $gh-create-repo to create a new public GitHub repository named `<repo-name>` under `<github-username>` and initialize the current folder as its root.
