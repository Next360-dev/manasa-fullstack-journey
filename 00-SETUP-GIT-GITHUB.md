# PHASE 0 — Setup, Git & GitHub

**Duration:** 1 week
**Goal:** Your machine is ready. You push your first file. You feel like a developer.

---

## 📋 WHAT'S IN THIS PHASE

- [Terminal Basics](#concept-1-what-even-is-a-terminal)
- [VS Code Setup](#concept-2-what-is-vs-code)
- [Git Fundamentals](#concept-3-what-is-git)
- [6 Core Git Commands](#concept-4-the-6-git-commands-youll-use-forever)
- [GitHub & Authentication](#-deep-dive-how-github-authentication-works)
- [Git Branches & Merging](#-deep-dive-how-git-branches-really-work)
- [npm & package.json](#-deep-dive-npm--more-than-just-install)
- [PATH Explained](#concept-7-what-is-path)
- [Installation Steps](#-installation--step-by-step)
- [Tasks](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

Raise your hand if you've ever:

- Found cool code on GitHub and had no clue what to do with it
- Wanted to save your work without having 47 files named `final_v2_actuallyfinal.html`
- Seen developers typing in a black window and thought "what sorcery is this"

Yeah. We've all been there.

By the end of this week, you'll be the one typing in that black window. You'll understand what GitHub actually is (it's not just a place to stare at other people's code). And you'll push your first file like it's nothing.

Let's go.

---

## 🧠 THE ANALOGY

The tools you're about to install are your developer kitchen:

| Tool | What it's like | Why you need it |
|------|---------------|-----------------|
| **VS Code** | Your kitchen counter — where you prep and cook code | You write all your code here |
| **Git** | Save system — like checkpoints in a game | You can go back to any version of your work |
| **GitHub** | Google Drive for code + your dev portfolio | Backs up everything + shows employers you build stuff |
| **Node.js** | The engine that makes JavaScript run outside a browser | You'll need it for the backend later |

You don't need to memorize this table. Just know that these 4 tools are the foundation of everything you'll do for the next 8 months.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: What even is a terminal?

The terminal (also called "command line", "CLI", or "shell") is a way to talk to your computer using words instead of clicking.

**Analogy:** Imagine your computer is a genie. The terminal is the lamp. You rub it by typing commands. The genie listens and does what you say — literally.

**Windows terminals explained:**
- You probably have **Command Prompt** (`cmd`) or **PowerShell** built in
- But we're going to use something better: **Git Bash** (installs with Git)
- Git Bash gives you Linux-style commands on Windows — and that's what most tutorials and devs use

**Common terminal commands you'll use every day:**

```
pwd         →  "Print Working Directory" — shows where you are in the file system
                 Example output: /c/Users/manasa/projects

ls          →  "List" — shows all files and folders in the current directory
                 Example: Documents  Downloads  projects  music

ls -la      →  List ALL files (including hidden ones) with details
                 Hidden files start with a dot (like .git or .gitignore)
                 The -la flag combines "-l" (long format) and "-a" (all)

cd <folder> →  "Change Directory" — move into a folder
                 cd Documents  → goes into the Documents folder

cd ..       →  Go UP one folder (to the parent folder)
                 If you're in projects/folder1, cd .. takes you to projects/

cd ~        →  Go to your HOME folder (your user folder)

mkdir <name> →  "Make Directory" — create a new folder
                 mkdir my-project  → creates a folder called "my-project"

touch <name> →  Create a new empty file
                 touch index.html  → creates an empty index.html file

rm <file>   →  "Remove" — DELETE a file (⚠️ permanently! No recycle bin!)
                 rm index.html  → deletes index.html

rmdir <folder> →  Delete an EMPTY folder
                 rmdir old-folder  → deletes the folder (if it's empty)

rm -rf <folder> →  Delete a folder AND everything inside it (⚠️ careful! This is dangerous!)
```

**Make a mental note:** The terminal has NO undo button. `rm -rf` deletes forever. Double-check before pressing Enter.

---

### Concept 2: What is VS Code?

VS Code (Visual Studio Code) is an editor where you write code. But calling it an "editor" is like calling a chef's knife "a blade."

**What makes it special:**
- It highlights your code in colors so you can read it easier (called **syntax highlighting**)
- It suggests what to type next (**autocomplete**)
- It knows when you messed up before you even run the code
- You can add **extensions** to make it do more things (like Prettier for formatting)

**VS Code shortcuts that save hours:**
- `Ctrl+S` — Save (do this constantly. Muscle memory.)
- `Ctrl+Z` — Undo
- `Ctrl+Shift+P` — Command Palette (search any VS Code action)
- `Ctrl+` ` — Open/close terminal inside VS Code
- `Ctrl+B` — Toggle sidebar
- `Ctrl+P` — Quick file search (type a filename and jump to it)

---

### Concept 3: What is Git?

Git is a **version control system**. That's a fancy way of saying: it tracks every change you make, forever.

**Think of it like this:**
You're writing an essay. You save `essay.docx`. Then you rewrite the intro. You save `essay_v2.docx`. Then you delete a paragraph and regret it. Now you have 12 files and you're confused.

Git fixes this:
- One file. One command (`git add .` + `git commit -m "message"`). Every version saved.
- You can go back to any version anytime. No more `_final_v2_actuallyfinal.docx`.

**Key Git concepts:**
- **Repository (repo)** — a project folder that Git is tracking
- **Working directory** — the files you see and edit right now
- **Staging area** — files that are "packed up" and ready to be committed (after `git add`)
- **Commit** — a saved checkpoint with a message describing what changed
- **Branch** — a separate line of development (your own copy to experiment in)
- **Remote** — the version of your repo on GitHub (called "origin" by default)

```
Working Directory  ── git add ──→  Staging Area  ── git commit ──→  Local Repo  ── git push ──→  GitHub
     (your files)               (packed up)                    (saved checkpoint)              (backed up)
```

---

### Concept 4: The 6 Git commands you'll use forever

These 6 commands are 95% of what you'll ever do with Git. Learn them now and they'll be muscle memory by next week.

```
git clone <url>    →  Download a repo from GitHub to your computer
git status         →  Check what files have changed since the last commit
git add .          →  Stage all changes (pack them up for commit)
git commit -m "msg" →  Save a permanent checkpoint with a description
git push           →  Upload your checkpoints to GitHub
git pull           →  Download the latest version from GitHub
```

**Let's walk through each one with the actual terminal output you'll see:**

**1. `git clone <url>`**
```bash
$ git clone https://github.com/username/manasa-fullstack-journey.git
Cloning into 'manasa-fullstack-journey'...
remote: Enumerating objects: 15, done.
remote: Counting objects: 100% (15/15), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 15 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (15/15), done.
```
You now have a folder called `manasa-fullstack-journey` with all the files.

**2. `git status`**
```bash
$ git status
On branch manasa
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   about-me.md

no changes added to commit (use "git add" and/or "git commit -a")
```
Red files = unstaged (Git knows they changed but they're not packed yet).

**3. `git add .`**
```bash
$ git add .
$ git status
On branch manasa
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   about-me.md
```
The period (`.`) means "everything." Now the file is green — staged and ready to commit.

**4. `git commit -m "message"`**
```bash
$ git commit -m "add about-me.md with 5 things about me"
[manasa a1b2c3d] add about-me.md with 5 things about me
 1 file changed, 5 insertions(+)
 create mode 100644 about-me.md
```
The `a1b2c3d` is a commit hash — a unique ID for this checkpoint. You can go back to it later with `git checkout a1b2c3d`.

**5. `git push`**
```bash
$ git push origin manasa
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 315 bytes | 315.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), reused 0 (delta 0)
To https://github.com/username/manasa-fullstack-journey.git
 * [new branch]      manasa -> manasa
```

**6. `git pull`**
```bash
$ git pull
Already up to date.
```
If there's nothing new, it says "Already up to date." If someone else pushed changes:
```bash
$ git pull
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
Unpacking objects: 100% (4/4), 312 bytes | 1024 bytes/s, done.
From https://github.com/username/manasa-fullstack-journey
 * branch            main     -> FETCH_HEAD
Updating a1b2c3d..d4e5f6
Fast-forward
 README.md | 5 +++++
 1 file changed, 5 insertions(+)
```

---

### Concept 5: Two more Git commands you'll need

```bash
git log          →  Show the commit history — every commit with its hash, author, date, message
git diff         →  Show exactly what changed in files (line by line)
```

**Example of `git log`:**
```bash
$ git log
commit a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b (HEAD -> manasa)
Author: Manasa <manasa@email.com>
Date:   Mon Jul 10 14:30:00 2026 +0530

    add about-me.md with 5 things about me

commit 0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b
Author: Shivaganesh <shiv@email.com>
Date:   Sun Jul 9 10:00:00 2026 +0530

    Initial commit: setup project structure
```

**Why `git log` matters:** When your code breaks, you can find the exact commit where it broke, read what changed, and understand why.

**When something goes wrong:**
```bash
# Oops, you committed something you didn't mean to? Undo the last commit:
git reset --soft HEAD~1

# Want to see what changed before adding?
git diff

# Want to unstage a file?
git reset HEAD filename.txt

# Want to permanently delete untracked files?
git clean -fd
```
**⚠️ Only use `git reset` when you're sure. It rewrites history.**

---

### Concept 6: What is GitHub?

GitHub is two things:

1. **A backup for your code** — Your `git push` uploads everything here. If your laptop dies, your code lives on.
2. **Your developer portfolio** — Employers look at your GitHub profile. The more repos (projects) you have, the more you look like someone who actually builds things.

**Your GitHub profile = your new resume.**

**GitHub profile tips:**
- Use a real photo (not an avatar)
- Write a short bio: "Full-stack developer in training"
- Pin your best repos to the top of your profile
- A green contribution graph (every day you commit = a green square) is a flex

---

### 🔐 Deep Dive: How GitHub Authentication Works

When you `git push`, GitHub needs to know "is this really Manasa?" There are two ways to prove it:

**Method 1: HTTPS + Personal Access Token (recommended for beginners)**
```bash
# When you clone with HTTPS, Git asks for your username and password
# But GitHub no longer accepts passwords! You need a "token" instead.

git clone https://github.com/username/repo-name.git
# → Username: (your GitHub username)
# → Password: (NOT your GitHub password! A special token from GitHub)
```

**How to create a token:**
1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Give it a name like "manasa-laptop"
4. Check the box `repo` (full control of private repos)
5. Click "Generate token"
6. **Copy the token immediately!** GitHub shows it once and never again. If you lose it, delete this token and create a new one.
7. Use this token as your password when Git asks.

**Method 2: SSH Keys (more secure, no passwords)**
SSH uses a pair of keys — a **public key** (like a padlock) and a **private key** (like the key to that padlock).

```bash
# Step 1: Generate an SSH key pair (run in Git Bash)
ssh-keygen -t ed25519 -C "manasa@email.com"
# -t ed25519 = type of key (modern, secure)
# -C = a comment so you remember which key is which

# Press Enter for all prompts (default location, no passphrase)
# This creates two files:
# ~/.ssh/id_ed25519      → your PRIVATE key (never share this!)
# ~/.ssh/id_ed25519.pub  → your PUBLIC key (this goes on GitHub)

# Step 2: Copy your public key
cat ~/.ssh/id_ed25519.pub
# Output starts with "ssh-ed25519..." — copy the whole thing

# Step 3: Add it to GitHub
# GitHub → Settings → SSH and GPG keys → New SSH key
# Paste the public key, give it a name, save

# Step 4: Test it
ssh -T git@github.com
# Should say: "Hi manasa! You've successfully authenticated."
```

**Why SSH is better:** Once set up, you never type a password again. No tokens to manage. Just `git push` and it works.

**Which one should you use?**
- Start with **HTTPS + token** — it's simpler and works everywhere
- Switch to **SSH** once you're comfortable — it's the professional standard

---

### 🌿 Deep Dive: How Git Branches Really Work

You already know a branch is "your own copy of the code." But what's actually happening under the hood?

A branch is really just a **pointer** to a specific commit.

```
      main ──→ [Commit A] ──→ [Commit B] ──→ [Commit C]
                                                ↑
                                              main points here

When you create a branch, it points to the same commit:
      main ──→ [A] ──→ [B] ──→ [C]
                                ↑
                             main, feature both point to C

When you commit on the feature branch:
      main ──→ [A] ──→ [B] ──→ [C]
                                │
                                └──→ [D] ──→ [E]
                                               ↑
                                            feature moved, main stayed
```

**This is why branches are "cheap" in Git.** Creating a branch doesn't copy files — it just creates a new pointer. That's instant and takes almost no space.

**Branch naming conventions (professional standard):**
```
feature/patient-search     → A new feature
bugfix/form-validation     → Fixing a bug
hotfix/security-patch      → Urgent fix for production
chore/update-deps          → Maintenance tasks (no new features, no bugs)
```

Most teams use this pattern: `type/short-description`

**Merging — bringing branches back together:**
When your feature is done, you **merge** it back to main:

```bash
# First, go to the branch you want to merge INTO
git checkout main

# Then merge your feature branch INTO main
git merge manasa

# Git replays all the commits from manasa on top of main
# If there are conflicts, Git tells you. You fix them, then:
git add .
git commit -m "resolve merge conflicts"
```

**Merge conflict — what it looks like:**
```
<<<<<<< HEAD
console.log("Hello from main");
=======
console.log("Hello from feature branch");
>>>>>>> manasa
```
The top half (before `=======`) is what's on the current branch. The bottom half is what you're merging in. You delete the `<<<<<<<`, `=======`, `>>>>>>>` markers and decide which version to keep (or combine both).

**Think of merge conflicts like this:** Two people edited the same line of the same file. Git doesn't know which version is correct — it asks YOU to decide. It only happens when both branches changed the exact same lines.

---

### Concept 7: What is PATH? (Understanding why "command not found" happens)

---

### 📦 Deep Dive: npm — More Than Just Install

npm is more powerful than just `npm install`. Let's understand what it actually does.

**package.json — the heart of every Node.js project:**

When you run `npm init -y`, it creates a `package.json` file:
```json
{
  "name": "my-project",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

Each field matters:
- **name** — the name of your project (used if you publish it)
- **version** — follows `semver` (semantic versioning): `major.minor.patch`
- **scripts** — shortcuts for commands you run often. `npm run test` runs the test script
- **dependencies** — packages your app NEEDS to run (React, Express, etc.)
- **devDependencies** — packages only needed during development (testing tools, linters)

**Dependencies vs devDependencies:**
```bash
# This goes in "dependencies" — the app needs it to run
npm install express

# This goes in "devDependencies" — only needed while developing
npm install --save-dev typescript
npm install -D jest
```

**The `node_modules` problem:**
`node_modules` is where npm stores downloaded packages. It can get HUGE (hundreds of megabytes). **Never commit `node_modules` to git.** That's why `.gitignore` exists:

```
# .gitignore — tell Git to ignore certain files/folders
node_modules/
.env
.next/
dist/
```

**The lockfile — why `package-lock.json` matters:**
When you install a package, npm creates `package-lock.json`. This file locks every dependency to an exact version so everyone on the team gets the same code.

```bash
# Without lockfile: Bob might get version 4.5.1, you might get 4.6.0
# With lockfile: everyone gets EXACTLY the same versions
```

**Commit `package-lock.json` to git** but never `node_modules/`.

**npm scripts — your project's command center:**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

Now you run `npm run dev` instead of `next dev`. This is the standard way to standardize commands across a team.

**Key npm commands reference:**
| Command | What it does |
|---------|-------------|
| `npm init -y` | Create package.json |
| `npm install <pkg>` | Install and save to dependencies |
| `npm install -D <pkg>` | Install and save to devDependencies |
| `npm uninstall <pkg>` | Remove a package |
| `npm update` | Update all packages within semver range |
| `npm outdated` | Show which packages have newer versions |
| `npm audit` | Check for security vulnerabilities |
| `npm ls` | List installed packages |

---

### Concept 8: What is PATH? (Understanding why "command not found" happens)

When you type a command like `git --version`, your computer searches through a list of folders called the **PATH**. If it finds `git` in one of those folders, it runs it. If not, you get "command not found."

**Think of PATH like a phonebook:** Your computer looks up "git" in the phonebook, finds its address, and calls it. If "git" isn't in the phonebook, you get "command not found."

**When installation fails, this is usually why:** The installer didn't add the program to PATH. Restarting Git Bash or your computer usually fixes this.

**How to check what's in your PATH:**
```bash
echo $PATH
# Output: /c/Users/manasa/bin:/c/Program Files/Git/bin:/c/Program Files/NodeJS...
```

---



## ✅ MINI CHECK-IN 1

Before we move on — can you answer these in your own words? Say them out loud or write them down:

1. What's the difference between Git and GitHub? (Hint: Git is the tool, GitHub is the website)
2. What does `git commit` do?
3. What does `git push` do?
4. What does `cd ..` do?
5. What does `ls` do?

If you can explain all 5, keep going. If not, go back and re-read the sections above.

---

## 💻 INSTALLATION — Step by Step

We're installing 4 things. Follow exactly. Don't skip steps.

### Step 1: Install VS Code

1. Open Chrome. Go to: `https://code.visualstudio.com/download`
2. Click the **Windows** download button (it should detect your OS automatically)
3. Once downloaded, run the installer (`.exe` file)
4. Click through the setup:
   - ✅ Accept the agreement → Next
   - ✅ Leave the default install location → Next
   - ✅ **Check ALL of these boxes:**
     - "Add to PATH"
     - "Register Code as an editor for supported file types"
     - "Add Open with Code action to Windows Explorer file context menu"
     - "Add Open with Code action to Windows Explorer directory context menu"
   - Click **Install**
5. When it's done, click **Finish** — VS Code opens!

**How to know it worked:** You see VS Code open with a blue logo and a welcome tab.

**Troubleshooting:** If VS Code doesn't open, run the installer again and make sure you checked "Add to PATH." If it still fails, restart your computer and try again.

### Step 2: Install Git

1. Open Chrome. Go to: `https://git-scm.com/download/win`
2. The download starts automatically. Run the installer.
3. Click through the setup — **here's where to be careful:**
   - ✅ License → Next
   - ✅ Keep the default components → Next
   - ✅ Start Menu folder → Next
   - ✅ **Choose "Use Git from Git Bash only"** (this keeps things clean)
   - ✅ **Choose "Checkout as-is, commit as-is"** (default is fine)
   - ✅ **Choose "Use MinTTY"** (default terminal)
   - ✅ **Choose "Default (fast-forward or merge)"**
   - ✅ **Leave everything else default** → Install
4. When it's done, you'll have **Git Bash** installed — this is your new terminal.

**How to know it worked:** Search for "Git Bash" in the Start Menu. Open it. You should see a black window with a blinking cursor.

**Troubleshooting:** If you can't find Git Bash in the Start Menu, search for "bash" instead. If that doesn't work, restart your computer — sometimes Windows needs a reboot to show new programs.

### Step 3: Install Node.js

1. Open Chrome. Go to: `https://nodejs.org/`
2. You'll see two versions. Click the **LTS** button (left side — "Long Term Support"). This is the stable one.
3. Run the installer.
4. Click through:
   - ✅ Next → I accept the terms → Next
   - ✅ Leave the default install location → Next
   - ✅ **Leave "Automatically install the necessary tools" checked** → Next → Install
5. When it finishes, restart your computer. (Node.js needs a restart to set up PATH properly.)

### Step 4: Verify everything installed

Open **Git Bash** (search Start Menu → Git Bash). Type each of these commands one by one. After each, you should see a version number, not an error:

```bash
git --version
# should print: git version 2.x.x

node --version
# should print: v20.x.x or v22.x.x

npm --version
# should print: 10.x.x or higher

code --version
# should print: 1.x.x
```

**What the output should look like (real example):**
```bash
$ git --version
git version 2.47.0.windows.1

$ node --version
v22.12.0

$ npm --version
10.8.2

$ code --version
1.96.2
```

If you see version numbers for all four — **congratulations, you're set up.** 🎉

**If something errors — here's how to fix each one:**

| Error | Likely cause | Fix |
|-------|-------------|-----|
| `git: command not found` | Git not installed or not in PATH | Reinstall Git. Make sure you didn't skip any setup steps. |
| `node: command not found` | Node.js not in PATH | Restart Git Bash. If still broken, restart your computer. |
| `npm: command not found` | npm didn't install with Node | Reinstall Node.js. Make sure you downloaded LTS, not the "Current" version. |
| `code: command not found` | VS Code not added to PATH | Reinstall VS Code. Make sure "Add to PATH" is CHECKED during setup. |

> "I installed VS Code / Git / Node.js but when I run `[command]` in Git Bash I get this error: [paste error]. I'm on Windows. What should I do?"

---

## ✅ MINI CHECK-IN 2

Quick check before tasks:

1. What does `git status` show you?
2. If you see a version number after `node --version`, what does that tell you?
3. What's a commit?
4. What does `cd <folder>` do?
5. What's PATH?

<details>
<summary>🔽 Click to reveal answers</summary>

1. `git status` shows you what files have changed since your last commit. Red = unstaged (Git noticed but hasn't packed). Green = staged (packed and ready to commit).
2. Node.js is installed correctly! The version number means your computer now knows how to run JavaScript outside a browser.
3. A commit is a save point. Like a checkpoint in a game — you can go back to it if you need to.
4. `cd <folder>` moves you INTO that folder (cd = "change directory").
5. PATH is a list of folders your computer searches when you type a command. If the command's program isn't in one of those folders, you get "command not found."
</details>

---

## 📋 TASKS

### 🔴 Task 1: Install everything + verify

**What to do:** Install VS Code, Git, and Node.js using the steps above. Then verify all four with the version commands.

**File to create:** No file needed. Just run the commands.

**Success condition:** `git --version`, `node --version`, `npm --version`, and `code --version` all print version numbers without errors.

**Stuck? Ask freebuff:**
> "I installed all the tools but `[command]` gives me this error: [paste error]. I'm on Windows. What's wrong?"

---

### 🔴 Task 2: Practice terminal navigation

**What to do:** Open Git Bash and practice navigating around your computer using ONLY the terminal.

```bash
# Start in your home folder
cd ~

# Where are you right now?
pwd
# Should show: /c/Users/your-username

# What's in this folder?
ls

# Create a practice folder
mkdir practice-folder

# Go into it
cd practice-folder

# Check you're inside
pwd
# Should show: /c/Users/your-username/practice-folder

# Create a file
touch hello.txt

# List files to confirm
ls

# Go back up
cd ..

# Delete the practice folder (it should be empty)
rmdir practice-folder

# Confirm it's gone
ls
```

**Success condition:** You created a folder, went into it, created a file, went back, and deleted the folder — all without touching the mouse.

**Stuck? Ask freebuff:**
> "I'm trying `cd <folder>` but Git Bash says 'No such file or directory'. Here's what I typed: [paste command]. What's wrong?"

---

### 🔴 Task 3: Create a GitHub account

**What to do:** Go to `https://github.com/signup` and create an account.

**Tips:**
- Pick a username that looks professional. `xx_manasa_gamer_xx` is probably not it. Something like `manasa-ayurvena` or `manasa-dev` — you get the idea.
- Use your real email.
- Verify your email (GitHub sends a code).
- Upload a profile photo — it doesn't have to be professional, just a clear photo of your face.

**What to do after:** Send your GitHub username to **Shivaganesh**. That's it.

**Success condition:** You have a GitHub profile page. You know your username by heart.

---

### 🔴 Task 4: Clone this repo + push your first file

This is the big one. Let's walk through it step by step.

**Step 1 — Find the repo URL:**
1. Open Chrome. Go to the GitHub repo that Shivaganesh shared with you.
2. Click the green **<> Code** button.
3. Copy the URL under **HTTPS** (looks like `https://github.com/username/repo-name.git`).

**Step 2 — Clone the repo:**
Open Git Bash. Type:
```bash
git clone <paste-the-url-here>
```
Hit Enter. You should see it downloading files.

**Step 3 — Go into the repo folder:**
```bash
cd <repo-name>
```
(Replace `<repo-name>` with the actual folder name that appeared after clone.)

**Step 4 — Create your branch:**
A branch is like your own personal copy of the code. You work here, then merge back later.
```bash
git checkout -b manasa
```

**Step 5 — Create your first file:**
```bash
echo "# About Me" > about-me.md
```
Then open this in VS Code to edit it:
```bash
code about-me.md
```

Now VS Code opens with `about-me.md`. Write 5 things about yourself. Could be:
- Your name and where you're from
- Why you want to learn coding
- Your favorite food
- Something funny that happened this week
- A goal you have for the next 6 months

Save it (Ctrl+S).

**Step 6 — Stage, commit, and push:**
Go back to Git Bash and run these one by one:
```bash
git status
# You should see about-me.md in red — Git noticed it!

git add .
# The file should now be in green — it's staged

git commit -m "add about-me.md with 5 things about me"
# Saved as a checkpoint

git push origin manasa
# Uploaded to GitHub!
```

**Success condition:** You open GitHub in Chrome, refresh the page, and you see `about-me.md` in the repo with your 5 things. You can also see a branch called `manasa` in the branch dropdown.

**Stuck? Ask freebuff:**
> "I cloned the repo, created a branch, and created `about-me.md`. But when I run `git push origin manasa` I get this error: [paste error]. I'm on Windows. What's wrong?"

---

### 🔴 Task 5: Practice the 6 Git commands — run each one and understand the output

**What to do:** Run each of these commands in Git Bash while inside the repo folder. Read the output carefully. Try to understand what it's telling you.

```bash
git status
git add .
git status          # notice the color changes from red to green
git commit -m "practice: ran the 6 git commands"
git push origin manasa
```

Then (on a different day, or from a different computer):
```bash
git pull            # downloads the latest from GitHub
```

**What to notice:**
- `git status` before add → red files (unstaged)
- `git status` after add → green files (staged)
- `git commit` → shows what changed and a new commit hash (a long string like `a1b2c3d`)
- `git push` → shows progress bars and a success message
- `git pull` → says "Already up to date" if nothing changed

**Also try these:**
```bash
git log             # Show the commit history
git log --oneline   # Show a shorter version — one line per commit
```

**Success condition:** You can run each command from memory without looking at this file. You know what each one does.

---

### 🟡 Task 6: Install VS Code extensions

**What to do:** In VS Code, click the Extensions icon on the left sidebar (looks like 4 squares, or press `Ctrl+Shift+X`). Search for and install these:

1. **Prettier** — Formats your code automatically. Saves you from ugly code.
2. **ESLint** — Catches mistakes as you type. Like spell-check for code.
3. **GitLens** — Shows you who wrote what and when. Super useful when you're working with others.
4. **Live Server** — Right-click any HTML file → "Open with Live Server". The page auto-refreshes when you save changes. You'll use this a LOT in Phase 1.

To install: type the name in the search box → click the extension → click "Install".

**Success condition:** You see all 4 extensions in your installed list (Extensions sidebar → click the "Installed" filter).

---

### 🟡 Task 7: Test npm

**What to do:** Initialize a small project with npm to verify it works.

```bash
# Create a test folder and go into it
mkdir test-npm
cd test-npm

# Initialize a project (creates package.json)
npm init -y

# List the files — you should see package.json
ls

# Install a small package to test
npm install lodash

# Check that node_modules was created
ls

# Go back and clean up
cd ..
rm -rf test-npm
```

**What happened:** `package.json` tracks your project's dependencies. `node_modules` is where downloaded packages live. `npm install lodash` downloaded the lodash library.

**Success condition:** npm commands run without errors. package.json and node_modules are created and then cleaned up.

---

### 🟢 Task 8: Create a README.md for your journey

**What to do:** Create a file called `README.md` in your branch that describes what this entire coding journey is about.

**File path:** `README.md` (in the root of the repo)

**Starting skeleton:**
```markdown
# Manasa's Full Stack Developer Journey

**From zero to deployed — in 8 months.**

This repo is my personal coding journey. Every phase, every task, every project lives here.

## Why I'm doing this
[Write 2-3 sentences about why you want to learn coding]

## Stack I'll learn
- HTML, CSS, JavaScript
- TypeScript
- Python
- React + Next.js
- Node.js + NestJS
- PostgreSQL
- Git & GitHub

## My goals
1. [Goal 1]
2. [Goal 2]
3. [Goal 3]
```

**Success condition:** When someone opens the repo on GitHub, they see this README displayed below the file list.

---

### 🟢 Task 9: Practice `git log` and `git diff`

**What to do:** Make a small change to `about-me.md`, then use git diff to see what changed before committing.

```bash
# Open about-me.md and add one more thing about yourself (in VS Code)
# Save the file

# See exactly what changed (line by line):
git diff

# The output shows:
# - Lines added in green with a +
# - Lines removed in red with a -
# This is the MOST IMPORTANT git debugging tool

# Now commit it:
git add .
git commit -m "add one more thing to about-me"
git push origin manasa
```

**Success condition:** You can use `git diff` to see what changed before committing. You understand the green/red output format.

---

## 🏥 THE MINI AYURVENA CONNECTION

Wait — what project? What hospital app?

Good question.

Throughout this course, every phase builds one piece of the same app: **Mini Ayurvena**, a hospital management system.

Phase 0 didn't build anything for the app yet. You just set up your kitchen. But starting Phase 1, every single task connects to this project.

By Phase 9, you'll have built:
- Patient management (add, search, delete patients)
- Doctor directory (cards with specialization and fees)
- Appointment booking (pick a doctor, pick a date)
- A dashboard with live counts
- A real backend API
- A real PostgreSQL database
- A live URL you can send to anyone

Nothing in this course is random. Everything builds toward one thing.

---

## 🔧 COMMON ERRORS & HOW TO FIX THEM

**Error 1: "command not found"**
```
$ git --version
bash: git: command not found
```
**Fix:** The program isn't installed or isn't in PATH. Reinstall it. Restart Git Bash after installing. Restart your computer if that doesn't work.

**Error 2: "Permission denied"**
```
$ git push origin manasa
Permission denied (publickey)
```
**Fix:** You need to set up SSH keys or use HTTPS authentication. For HTTPS:
```bash
git remote set-url origin https://github.com/username/repo-name.git
```

**Error 3: "fatal: not a git repository"**
```
$ git status
fatal: not a git repository (or any of the parent directories)
```
**Fix:** You're not inside a Git repo. Use `cd` to go into the repo folder first. Run `git status` again.

**Error 4: "nothing to commit, working tree clean"**
```
$ git commit -m "something"
nothing to commit, working tree clean
```
**Fix:** You already committed everything. Make a change to a file first, then try again.

**Error 5: "failed to push some refs"**
```
$ git push origin manasa
 ! [rejected]        manasa -> manasa (non-fast-forward)
```
**Fix:** Someone else pushed changes that you don't have yet. Run `git pull` first, then `git push` again.

---

## ✅ BEFORE YOU MOVE ON

Can you answer these without looking? (Seriously — no scrolling up.)

- [ ] What does `git clone` do? (It downloads a repo from GitHub)
- [ ] What's the difference between `git add .` and `git commit -m "message"`? (Add stages, commit saves)
- [ ] What does `git push` do? (Uploads your commits to GitHub)
- [ ] What does `git pull` do? (Downloads latest from GitHub)
- [ ] What's the difference between Git and GitHub? (Git is the tool, GitHub is the website)
- [ ] What is a terminal/Git Bash? (A way to talk to your computer by typing commands)
- [ ] What does `node --version` check for? (Whether Node.js is installed)
- [ ] What is a branch in Git? (Your own personal copy of the code to work on)
- [ ] What does `cd ..` do? (Go up one folder)
- [ ] What does `pwd` do? (Shows your current directory/folder)
- [ ] What does `ls` do? (Lists files in the current directory)
- [ ] What does `mkdir` do? (Creates a new folder)
- [ ] What does `git log` show? (Commit history)
- [ ] What does a "command not found" error mean? (The program isn't installed or not in PATH)

If you got all 14 — you're ready for Phase 1.

If you struggled with any — re-read that section (the concept name is in the question).

---

## 📤 HOW TO SUBMIT

At the end of this phase, run these 3 commands from inside your repo folder:

```bash
git add .
git commit -m "phase 0 complete: setup, git, github, first push"
git push origin manasa
```

Then send the GitHub repo link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 1: HTML.** You're going to build the skeleton of an entire hospital website. With navigation. Doctor cards. Patient forms. All from scratch. And the best part? You open it in Chrome and it's real.

Go to `01-HTML.md` when you're ready.
