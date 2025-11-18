## **1. `git init`**

**Initializes a new Git repository** in the current folder.  
Use when starting a new project.

`git init`

---

## **2. `git clone`**

Makes a **copy of an existing remote repository** to your local machine.

`git clone <repository-url>`

---

## **3. `git status`**

Shows the **current state** of your working directory (modified, staged, untracked files).

`git status`

---

## **4. `git add`**

Adds changes to the **staging area** (prepares files for commit).

```
git add <file> 
git add . 
```

---

## **5. `git commit`**
Saves the staged changes to your **local repository**.
> `git commit -m "Commit message here"`

---

## **6. `git push`**
Uploads your local commits to the **remote repository** (like GitHub).
`git push origin main`

---

## **7. `git pull`**
Fetches the latest changes from the remote repository **and merges** them into your local branch.
`git pull`

---

## **8. `git branch`**
Lists available branches or creates a new one.
`git branch          # List branches git branch <name>   # Create a new branch`

---

## **9. `git checkout`**

Switches between branches or restores files.

`git checkout <branch>    # Switch branch git checkout <file>      # Restore file to last commit`

---

## **10. `git merge`**
Combines another branch into the current branch.
`git merge <branch>`

---

# 🔵 **1. What is `git merge`?**

**Merge combines two branches** by creating a **new commit** called a _merge commit_.
### ✔️ Merge keeps the full history

It does **NOT** rewrite past commits — it simply joins the branches together.

---

## **Example:**

You have two branches:

- `main`
    
- `feature`
    

`A --- B --- C   (main)        
             \         
             D --- E (feature)`

Now you run:

```git
git checkout main 
git merge feature
```

Git creates a new commit:

`A --- B --- C ------- F   (main)        
			\              /        
			 D   ---   E -----      (feature)`

➡️ `F` is the **merge commit**.

### ✅ When to use merge?

- When working with teams
- When you want **full history** of how branches diverged
- When you want **safer, non-destructive** operations

---

# 🔴 **2. What is `git rebase`?**

**Rebase moves your branch** to start from a new base commit.

It **replays your commits** on top of another branch.

It **rewrites history**.

---

## **Example:**

Starting point:

`A --- B --- C   (main)        
	    \         
	    D --- E (feature)`

Now run:

```git
git checkout feature 
git rebase main
```

Git takes commits `D` and `E` and **replays them** on top of `main`:

`A --- B --- C --- D' --- E'`

➡️ `D'` and `E'` are **new commits**, not the same as `D`, `E`.

### ✔️ Rebase creates a **clean, linear history**

---

# 🔥 Merge vs Rebase (Simple Difference)

|Feature|Merge|Rebase|
|---|---|---|
|History|Keeps original|Rewrites history|
|Safety|Safe|Dangerous on shared branches|
|Commits|Adds merge commit|Creates new commits|
|Log|Looks messy|Looks clean|
|Team usage|Great for teams|Best for local branches|

---

# 💡 Simple analogy

### **Merge = add a new page describing how branches joined.**

### **Rebase = reorder the pages so it looks like you worked in a straight line.**

---

# 🟢 When should you use merge?

- When working with **shared team branches**
    
- When history must remain **accurate**
    
- When you want **traceability**
    

> Best choice: merging branches into `main` or `develop` in most teams.

---

# 🟠 When should you use rebase?

- When cleaning up your **own** feature branch before merging
    
- When you want a **clean, linear commit history**
    
- When your branch hasn’t been pushed yet (or no one else uses it)
    

> Rule: **Never rebase a branch that others are using.**

---

# 🚀 Summary (1 line)

👉 **Merge**: Combine histories  
👉 **Rebase**: Rewrite history to make it linear

---
