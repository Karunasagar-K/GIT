
# Git and GitHub Workflow Guide

This document provides a step-by-step guide for managing repositories using Git and GitHub — including cloning, pushing/pulling changes, working with branches, handling pull requests, and resolving merge conflicts.

---

## 📥 GitHub Repository to Local Repository

1. **Clone the Repository**  
   ```bash
   git clone <repository-URL>
   ```

2. **Make Changes and Push to GitHub**  
   ```bash
   git add .
   git commit -m "Your commit message"
   git push origin main
   ```

3. **Pull Updates from GitHub to Local**  
   If there are changes on GitHub:
   ```bash
   git pull
   ```

---

## 📤 Local Repository to GitHub Repository

1. Create a local folder and add your files inside it.
2. Navigate to the project directory:
   ```bash
   cd <folder-name>
   ```

3. Initialize Git:
   ```bash
   git init
   ```

4. Stage and commit the files:
   ```bash
   git add .
   git commit -m "Initial commit message"
   ```

5. Create a new repository on GitHub and copy the repo URL.

6. Connect the local repo to GitHub:
   ```bash
   git remote add origin https://github.com/your-username/your-repo.git
   ```

7. Check your current branch:
   ```bash
   git branch
   ```

8. If it's `master`, rename it to `main`:
   ```bash
   git branch -M main
   ```

9. Push your code:
   ```bash
   git push -u origin main
   ```

10. From now on, pushing updates is simple:
    ```bash
    git add .
    git commit -m "Message"
    git push origin main
    ```

---

## 🌿 Working with Branches

1. **List all branches**:
   ```bash
   git branch -a
   ```

2. **If you create branches on GitHub**, pull them to your local:
   ```bash
   git pull
   ```

3. **Switch to a branch**:
   ```bash
   git checkout <branch-name>
   ```

4. **Work in the branch**:
   ```bash
   git add .
   git commit -m "Branch work commit"
   git push origin <branch-name>
   ```

5. **Compare differences**:
   ```bash
   git diff <branch-name>
   ```

6. **Merge a branch into `main`**:
   ```bash
   git checkout main
   git merge <branch-name>
   git push origin main
   ```

---

## 🔀 Pull Request Workflow (via GitHub)

1. Create a new branch locally:
   ```bash
   git branch newbranch
   git checkout newbranch
   ```

2. Push the new branch to GitHub:
   ```bash
   git push origin newbranch
   ```

3. On GitHub:
   - Go to **Pull Requests**
   - Select `base = main`, `compare = newbranch`
   - Click **Create Pull Request** → **Merge Pull Request** → **Confirm Merge**

---

## ⚔️ Handling Merge Conflicts

1. Create a repository `mergeconflict` and a file `city.txt` with:
   ```
   City - None
   ```

2. Create two branches:
   ```bash
   git branch branch1
   git branch branch2
   ```

3. In `branch1`, update the file:
   ```
   City - BLR
   ```

4. In `branch2`, update the file:
   ```
   City - Chennai
   ```

5. Push both branches and attempt to merge them with `main`:

   - **First Pull Request**:
     - base = `main`, compare = `branch1`
     - Merge successfully → result: `City - BLR`

   - **Second Pull Request**:
     - base = `main`, compare = `branch2`
     - Merge conflict appears
     - Manually resolve the conflict on GitHub or locally
     - Merge after resolving

---

## ✅ Summary

- Use `git pull` regularly to keep your local repo updated.
- Work in branches to keep the `main` branch clean.
- Always write clear commit messages.
- Handle conflicts carefully by reviewing the differences before merging.

---
