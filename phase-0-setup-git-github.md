# Phase 0 — Setup + Git + GitHub
**Duration: 2 weeks**

---

## What is Git and GitHub?

**Git** = A save system for your code. Like saving a game — you can go back to any previous version anytime.

**GitHub** = Google Drive for your code. It stores your code online so others can see it and you never lose it.

Every developer in the world uses both. Learn this first before touching any code.

---

## Step 1 — Install These Tools (Day 1)

Install in this exact order:

1. **VS Code** (your code editor) → https://code.visualstudio.com
2. **Git** → https://git-scm.com
3. **Node.js LTS version** → https://nodejs.org
4. **Create GitHub account** → https://github.com (use your real name)

After installing, open VS Code terminal and check:
```
git --version
node --version
```
Both should show a version number. If not, tell Shivaganesh.

---

## Step 2 — Learn Git & GitHub (Week 1)

🔴 **MUST DO**
- Watch this playlist (free): https://www.youtube.com/playlist?list=PLeo1K3hjS3usJuxZZUBdjAceither (Shivaganesh will share exact link)
- Complete this: https://learngitbranching.js.org — finish the first 4 levels

🟡 **SHOULD DO**
- Read the Git section in this repo: understand what commit, push, pull, branch mean

🟢 **BONUS**
- https://ohmygit.org — a game that teaches Git (actually fun)

---

## Step 3 — Setup Your Branch (Week 1)

Once GitHub account is created, tell Shivaganesh your username.
He will add you to this repo. Then:

```bash
git clone https://github.com/shivaganesh9515/manasa-fullstack-journey.git
cd manasa-fullstack-journey
git checkout -b manasa
```

This creates YOUR branch. All your work goes here.

---

## Week 2 — Git Practice Tasks

🔴 **MUST DO**
- [ ] Create a file called `about-me.md` in your branch
- [ ] Write 5 lines about yourself in it (name, hobby, why you want to learn coding)
- [ ] Commit it: `git commit -m "Add about me file"`
- [ ] Push it: `git push origin manasa`

🔴 **MUST DO**
- [ ] Create a folder called `practice/`
- [ ] Inside it, create `day1.md` and write what you learned today
- [ ] Commit and push

🟡 **SHOULD DO**
- [ ] Learn these 6 git commands until you know them without thinking:
  - `git status` — what changed?
  - `git add .` — stage everything
  - `git commit -m "message"` — save a snapshot
  - `git push` — upload to GitHub
  - `git pull` — download latest
  - `git log` — see history

🟢 **BONUS**
- [ ] Create a `README.md` and write what this journey is about

---

## How to Submit

After every task:
```bash
git add .
git commit -m "Phase 0: describe what you did"
git push origin manasa
```

Tell Shivaganesh "Phase 0 done" when all 🔴 tasks are checked.

---

## Next → [Phase 1 — HTML](./phase-1-html.md)
