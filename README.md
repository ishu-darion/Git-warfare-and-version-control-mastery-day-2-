# Day 2 — Git Warfare & Version Control Mastery

## 👩‍💻 Author
**Aishwarya**

---

## 📌 What I Did
- Understood Git internals
- Practiced branching
- Resolved merge conflicts
- Visualized commit history

---

## ❌ What Broke
- Faced merge conflicts while merging two branches:
  - `feature-login`
  - `feature-payment`
- Conflict occurred at **HEAD pointers**

---

## 🔧 What I Fixed
- Resolved conflicts manually by removing conflict markers:
  ```
  <<<<<<< HEAD
  =======
  >>>>>>> feature-payment
  ```
- Normalized file content and committed changes.

---

## 📚 What I Learned

### 🔹 Phase 1 — Git Internals
Git Object Model:
- **Blob** → File content
- **Tree** → Directory snapshot
- **Commit** → Snapshot + metadata
- **HEAD** → Pointer to current commit
- **Index** → Staging area
- **Working Directory** → Actual files

---

### 🔹 Phase 2 — Branch Warfare Simulation
Steps performed:
1. Created diverging branches.
2. Created branch `feature-login` → modified file:
   ```
   Added Login
   ```
3. Created branch `feature-payment` → modified file:
   ```
   Payment Added
   ```
4. Triggered conflict intentionally by merging branches.
5. Switched to `master` branch.
6. Resolved conflicts manually.

---

### 🔹 Phase 3 — Rebase vs Merge
**Merge**
- Combines branches
- Keeps full history
- Can look messy

**Rebase**
- Rewrites history
- Creates clean linear commits
- Example: rebased `feature-refactor` onto `main`

---

### 🔹 Phase 4 & 5 — Visualize & Debug
- Used `git log` to visualize commit tree
- Intentionally broke commits to understand recovery
- Practiced:
  - `git reset --soft`
  - `git reset --hard`
  - `git stash`
- Viewed file content using:
  ```
  cat file.txt
  nano file.txt
  ```

---

## 🛠 Commands Used

### Objects
```bash
echo "hello" >> file.txt
git add .
git commit -m "initial commit"
git cat-file -p HEAD
git ls-tree HEAD
```

---

### Branches
```bash
git checkout -b feature-login
echo "login feature" > file.txt
git commit -am "add login"

git checkout master
git checkout -b feature-payment
echo "feature-payment" >> file.txt
nano file.txt

git merge feature-login
cat file.txt

git checkout -b feature-refactor
git checkout master
echo "heart fix" >> file.txt
git commit -am "heart fix"

git rebase master
```

---

### Logs & Graphs
```bash
git log
git log --oneline --graph --all
```

---

## 🎯 Key Takeaways
- Learned Git architecture deeply
- Understood conflict handling
- Mastered branch workflows
- Practiced history rewriting
- Built debugging confidence
