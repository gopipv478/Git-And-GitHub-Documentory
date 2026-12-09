# Version Control with Git and GitHub: A Complete Guide

*A practical, end-to-end reference, from first commit to publishing your project on GitHub.*

## 1. What Is Version Control?

Version control is a system that records changes to files over time so you can recall specific versions later. Instead of saving copies like `report_final_v2_REAL.docx`, you keep one project and a complete history of how it evolved.

**Why it matters**

- **History:** see who changed what, when, and why.
- **Undo:** roll back mistakes safely.
- **Collaboration:** many people can work on the same codebase without overwriting each other.
- **Branching:** experiment with features in isolation.
- **Backup:** every clone is a full copy of the project history.

**Types of version control systems**

1. **Local:** history kept on one machine (for example RCS).
2. **Centralized (CVCS):** one central server holds the history (SVN, Perforce). If the server goes down, nobody can commit.
3. **Distributed (DVCS):** every developer has the full repository and history (Git, Mercurial). Work offline, commit locally, sync later.

## 2. Git vs. GitHub

| | Git | GitHub |
|---|---|---|
| What it is | Open-source version control tool | Cloud platform that hosts Git repositories |
| Where it runs | Your computer (command line) | In the browser / cloud |
| Purpose | Track changes, branch, merge | Collaborate, review code, manage issues, automate |
| Alternatives | Mercurial, SVN | GitLab, Bitbucket, Gitea |

Git is the engine; GitHub is the shared garage where people park, review, and discuss their projects.

## 3. Installing and Configuring Git

**Install**

- **Windows:** download from git-scm.com (includes Git Bash).
- **macOS:** `brew install git` or install Xcode command line tools.
- **Linux (Debian/Ubuntu):** `sudo apt install git`

**Verify**

```bash
git --version
```

**One-time configuration**

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"   # optional: VS Code
git config --list                                 # review settings
```

## 4. Core Concepts

- **Repository (repo):** a project folder plus its hidden `.git` directory containing the full history.
- **Commit:** a snapshot of your project with a message, author, timestamp, and a unique hash (for example `a1b2c3d`).
- **Working directory:** the files you are editing right now.
- **Staging area (index):** a holding area where you choose what goes into the next commit.
- **Branch:** a movable pointer to a commit; lets you develop in parallel.
- **HEAD:** a pointer to the commit/branch you currently have checked out.
- **Remote:** a version of the repo hosted elsewhere (usually named `origin`).
- **Merge:** combining the histories of two branches.

**The three areas of Git**

```text
Working Directory  --git add-->  Staging Area  --git commit-->  Local Repository  --git push-->  Remote (GitHub)
```

## 5. Everyday Git Workflow

### 5.1 Create or clone a repository

```bash
git init                       # start a new repo in the current folder
git clone <url>                # copy an existing repo from a remote
```

### 5.2 Check status and view changes

```bash
git status                     # what's changed / staged
git diff                       # unstaged changes
git diff --staged              # staged changes
```

### 5.3 Stage and commit

```bash
git add file.txt               # stage one file
git add .                      # stage everything in the folder
git commit -m "Add login form validation"
```

### 5.4 View history

```bash
git log                        # full history
git log --oneline --graph --all   # compact, visual
git show <commit-hash>         # details of one commit
```

### 5.5 Writing good commit messages

- Use the imperative mood: "Fix bug" rather than "Fixed bug".
- Keep the subject line to about 50 characters.
- Add a blank line, then a body explaining *why* if needed.
- One logical change per commit.

Example:

```text
Add password strength meter

Users were choosing weak passwords. The meter gives live feedback
and blocks submission below a minimum score.
```

## 6. Branching and Merging

Branches let you work on features or fixes without disturbing the main line of development.

```bash
git branch                     # list branches
git branch feature/login       # create a branch
git switch feature/login       # move to it (older: git checkout)
git switch -c feature/login    # create and switch in one step
git branch -d feature/login    # delete a merged branch
```

**Merging**

```bash
git switch main
git merge feature/login
```

- **Fast-forward merge:** main has no new commits, so Git just moves the pointer forward.
- **Three-way merge:** both branches have diverged; Git creates a merge commit.

**Resolving merge conflicts**

Conflicts happen when two branches change the same lines. Git marks them:

```text
<<<<<<< HEAD
your version
=======
their version
>>>>>>> feature/login
```

Steps: open the file, choose or combine the correct content, delete the markers, then:

```bash
git add file.txt
git commit
```

## 7. Working with Remotes

```bash
git remote -v                              # list remotes
git remote add origin <url>                # connect a remote
git push -u origin main                    # first push, sets upstream
git push                                   # later pushes
git fetch                                  # download changes, don't merge
git pull                                   # fetch + merge
```

**fetch vs. pull:** `fetch` is safe and only updates your view of the remote; `pull` also merges into your current branch.

## 8. Undoing Things

| Goal | Command |
|---|---|
| Discard unstaged changes in a file | `git restore file.txt` |
| Unstage a file | `git restore --staged file.txt` |
| Fix the last commit message / add files | `git commit --amend` |
| Undo a commit safely (new commit that reverses it) | `git revert <hash>` |
| Move branch back, keep changes staged | `git reset --soft <hash>` |
| Move branch back, discard changes | `git reset --hard <hash>` *(destructive)* |
| Recover "lost" commits | `git reflog` |

**Rule of thumb:** use `revert` on shared history and `reset` only on local, unpushed work.

## 9. Useful Extras

**.gitignore**

Tells Git which files to never track (build output, secrets, dependencies).

```text
node_modules/
__pycache__/
*.log
.env
.DS_Store
dist/
```

**Stashing:** temporarily shelve uncommitted work.

```bash
git stash
git stash list
git stash pop
```

**Tags:** mark releases.

```bash
git tag -a v1.0.0 -m "First release"
git push origin v1.0.0
```

**Rebase:** replay your commits on top of another branch for a linear history.

```bash
git rebase main
```

Never rebase commits that others have already pulled.

**Cherry-pick:** apply a single commit to the current branch.

```bash
git cherry-pick <hash>
```

## 10. Branching Strategies

- **GitHub Flow (simple, popular):** `main` is always deployable; create a short-lived branch, open a pull request, review, merge, deploy.
- **Git Flow:** long-lived `main` and `develop` branches plus feature, release, and hotfix branches. Suits scheduled releases.
- **Trunk-based development:** very short-lived branches merged to `main` often, backed by strong automated tests and feature flags.

## 11. GitHub Essentials

**Key features**

- **Repositories:** public or private hosting.
- **Pull requests (PRs):** propose changes, discuss, and review before merging.
- **Issues:** track bugs, tasks, and ideas.
- **Projects:** kanban-style planning boards.
- **Actions:** CI/CD automation (tests, builds, deployment).
- **Pages:** free static website hosting from a repo.
- **Releases:** package and publish versions.
- **Forks:** your own copy of someone else's repo, the basis of open-source contribution.
- **Security:** Dependabot alerts, secret scanning, code scanning.

**Authentication**

GitHub no longer accepts account passwords for Git over HTTPS. Use one of:

1. **Personal Access Token (PAT):** generate under Settings, Developer settings, Personal access tokens; use it in place of a password.
2. **SSH keys:** generate with `ssh-keygen -t ed25519 -C "you@example.com"`, then add the public key (`~/.ssh/id_ed25519.pub`) under Settings, SSH and GPG keys.
3. **GitHub CLI:** run `gh auth login` and follow the prompts.

## 12. The Pull Request Workflow

1. Fork the repo (or clone it if you have write access).
2. Create a branch: `git switch -c fix/typo-in-readme`.
3. Make changes and commit.
4. Push the branch: `git push -u origin fix/typo-in-readme`.
5. On GitHub, click **Compare & pull request**, describe the change, and submit.
6. Respond to review comments by pushing more commits.
7. A maintainer merges the PR (merge commit, squash, or rebase).
8. Delete the branch and sync your local `main` with `git pull`.

## 13. Publishing Your Application on GitHub (Step by Step)

This is the process for taking a project on your computer and putting it on GitHub. You do this on your own machine, signed in to your own GitHub account.

### Step 1: Prepare the project

Add these files to the project root:

- **README.md:** what the app does, how to install and run it, screenshots, license.
- **.gitignore:** exclude dependencies, build output, and secrets.
- **LICENSE:** for example MIT, so others know how they may use your code.

Never commit passwords, API keys, or `.env` files.

### Step 2: Initialize and commit locally

```bash
cd path/to/your-app
git init
git add .
git commit -m "Initial commit"
git branch -M main
```

### Step 3: Create the repository on GitHub

**Option A: browser**

1. Sign in at github.com and click **+**, then **New repository**.
2. Enter a name, choose Public or Private.
3. Do **not** tick "Add a README" (you already have one).
4. Click **Create repository** and copy the URL shown.

**Option B: GitHub CLI (one command)**

```bash
gh repo create your-app --public --source=. --remote=origin --push
```

### Step 4: Connect and push (browser route)

```bash
git remote add origin https://github.com/<your-username>/your-app.git
git push -u origin main
```

Enter your username and your Personal Access Token when prompted (or use SSH: `git@github.com:<your-username>/your-app.git`).

### Step 5: Verify

Refresh the repository page on GitHub. Your files, commit history, and README should appear.

### Step 6: Optional publishing extras

- **Host a static site or web app:** repo Settings, **Pages**, choose branch `main` and folder `/ (root)` or `/docs`. Your site goes live at `https://<your-username>.github.io/your-app/`.
- **Tag a release:** `git tag -a v1.0.0 -m "First release"` then `git push origin v1.0.0`, and publish it under **Releases**.
- **Add CI:** create `.github/workflows/ci.yml` to run tests on every push.
- **Add topics and a description** so others can discover the project.

Sample minimal CI workflow:

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test
```

## 14. Best Practices

- Commit early and often, with small focused commits.
- Write meaningful messages.
- Pull before you push to reduce conflicts.
- Use feature branches; keep `main` stable.
- Protect `main` with branch protection rules and required reviews.
- Never commit secrets; if you do, rotate them immediately, because deleting the file does not remove it from history.
- Review your own diff (`git diff --staged`) before committing.
- Keep a clear README and CONTRIBUTING guide.

## 15. Troubleshooting

| Problem | Fix |
|---|---|
| `fatal: not a git repository` | Run `git init` or `cd` into the repo folder. |
| `remote origin already exists` | `git remote set-url origin <url>` |
| Push rejected (non-fast-forward) | `git pull --rebase`, then push again. |
| `Authentication failed` | Use a PAT or SSH key rather than your password. |
| Committed a large or secret file | Remove it and rewrite history with `git filter-repo` or BFG, then rotate the secret. |
| Detached HEAD | `git switch -c new-branch` to keep your work. |

## 16. Quick Command Cheat Sheet

| Task | Command |
|---|---|
| Start repo | `git init` |
| Clone | `git clone <url>` |
| Status | `git status` |
| Stage all | `git add .` |
| Commit | `git commit -m "msg"` |
| New branch | `git switch -c name` |
| Merge | `git merge name` |
| Push | `git push` |
| Pull | `git pull` |
| History | `git log --oneline --graph` |
| Undo commit safely | `git revert <hash>` |
| Stash | `git stash` / `git stash pop` |

## 17. Further Learning

- Pro Git (free book): git-scm.com/book
- GitHub Docs: docs.github.com
- Interactive practice: learngitbranching.js.org
