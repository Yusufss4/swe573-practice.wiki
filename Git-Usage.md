# Git

## What is Git

Git is a **distributed version control system** developed by Linus Torvalds in 2005.  
It lets multiple collaborators track changes to files, branch and merge development lines, and maintain a history of all changes.  

Key features of Git:
- Local commits and complete history on each developer’s machine  
- Branching and merging are fast and cheap  
- Supports multiple workflows (feature branching, Gitflow, trunk-based)  
- Tools like GitHub, GitLab, Bitbucket build on top of it  

---

## How Git is Used

Typical usage of Git involves:

1. **Initializing or cloning** a repository  
2. **Work on feature / changes** in a branch  
3. **Stage** (`git add`) and **commit** (`git commit`) changes  
4. **Push** changes to remote (`git push`)  
5. **Open pull request / merge request** to integrate into main branch  
6. **Merge**, **rebase**, or **squash-merge** depending on the team workflow  
7. **Handle merge conflicts** if they arise  
8. **Review history**, roll back if needed, and keep the repository clean  

---

## My Git Usage

Explain this later, but we basically use Gitflow with releases. Also we use conventional commits for Git. Mention our tag usage here also.

---

## Gitflow

To learn more about Gitflow, I followed the video below and read the given doc.

Basically Gitflow is a branching model that organizes work around *feature*, *release*, *hotfix*, *develop*, and *main* branches.    

### How Gitflow works (overview)

- `main` (or `master`): the production-ready branch  
- `develop`: the integration branch where features are merged  
- `feature/*`: branches for individual features, branched off `develop`  
- `release/*`: branches for preparing a release (bug fixes, final adjustments)  
- `hotfix/*`: branches branched from `main` to address urgent fixes  

Typical flow:
1. Create feature branch from `develop`  
2. Work, commit changes, push  
3. Merge feature back into `develop`  
4. When ready for release, fork a `release` branch  
5. Merge `release` into `main` and tag version  
6. If a bug is found in `main`, create a `hotfix` branch, fix, merge back to both `main` and `develop`  

For us Gitflow helps structure our development cycles and release management. With this flow, it is also really easy for new members of our team to understand how we use git. 

---

## Squash Merge

The main reason I studies this special topic is it is so hard to read our git history because of the vast number of commits. Because we close the PRs without squashing the full history is preserved which actually could not be needed.

For the Squash Merge strategy, I read the given doc.
Squash Merge is a method of combining a series of commits into a single commit when merging a branch.  

### What is Squash Merge

- It **condenses multiple commits** from a feature/topic branch into **one single commit** when merging into the target branch  
- The commit history of the source branch is “squashed” for a cleaner target branch history  
- After merging, the source branch’s individual commit structure is not preserved  
- Squash merges help simplify history, making `main` or `develop` branches easier to read :contentReference[oaicite:6]{index=6}  

### Example of usage

```bash
# Suppose you're on the target branch:
git checkout main  

# Merge feature branch with squash
git merge --squash feature-branch  

# Now commit the combined changes
git commit -m "Implement feature X (squashed)"
