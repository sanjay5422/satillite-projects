# Push to GitHub Guide

Complete guide to push your Space Mission Scheduler project to GitHub.

## Prerequisites

- GitHub account (free at https://github.com)
- Git installed on your system
- SSH keys configured (recommended) or HTTPS access

## Step-by-Step Guide

### 1. Create GitHub Repository

**On GitHub.com:**
1. Click **+** icon → **New repository**
2. Name: `space-mission-scheduler`
3. Description: "A comprehensive C++17 console application demonstrating advanced data structures and algorithms"
4. Choose **Public** (for portfolio)
5. **Don't** initialize with README (we have one)
6. Click **Create repository**

### 2. Configure Git Locally

```bash
# Set your identity (one-time)
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Verify
git config --global user.name
git config --global user.email
```

### 3. Initialize Repository

Navigate to your project directory:
```bash
cd space-mission-scheduler
```

Initialize git:
```bash
git init
```

### 4. Add All Files

```bash
# Add all files
git add .

# Verify what will be committed
git status
```

Expected files shown:
- All headers and implementations
- CMakeLists.txt
- Tests
- Documentation (README, etc.)
- .gitignore

### 5. Create First Commit

```bash
git commit -m "Initial commit: Space Mission Resource Scheduler

- Implemented 6 custom data structures
- Graph with BFS, DFS, Dijkstra algorithms
- Binary heap priority queue
- N-ary tree with multiple traversals
- Doubly-linked list
- Hash table with separate chaining
- Undo/redo dual stack system
- 4 domain models (Satellite, Task, Mission, Component)
- 4 service classes (Scheduler, Resource, Analytics, Conflict)
- Interactive console dashboard
- 23+ comprehensive unit tests
- Multi-platform CMake build
- Complete documentation"
```

### 6. Add Remote Repository

Replace `YOUR_USERNAME` with your GitHub username:

```bash
git remote add origin https://github.com/YOUR_USERNAME/space-mission-scheduler.git
```

Verify:
```bash
git remote -v
```

### 7. Rename Branch (if needed)

GitHub uses `main` as default:
```bash
git branch -M main
```

### 8. Push to GitHub

```bash
git push -u origin main
```

This:
- Creates `main` branch on GitHub
- Uploads all commits
- Sets up tracking

**First push may take a moment...**

### 9. Verify on GitHub

1. Go to https://github.com/YOUR_USERNAME/space-mission-scheduler
2. See all your files
3. README.md displays automatically
4. Green checkmark (if Actions workflow runs)

## After Initial Push

### Making Changes

```bash
# Make changes to files
# Edit files...

# Stage changes
git add .

# Or add specific files
git add src/models/Satellite.cpp include/models/Satellite.h

# Commit
git commit -m "fix: Improve satellite health degradation algorithm"

# Push
git push origin main
```

### Recommended Next Steps

### 1. Enable GitHub Pages (Documentation)

```
Settings → Pages → Source: main → /docs folder
```

Makes documentation available at:
```
https://YOUR_USERNAME.github.io/space-mission-scheduler/
```

### 2. Add Topics

On repository page:
- Click ⚙ **Settings**
- Scroll to **Topics**
- Add: `cpp`, `data-structures`, `algorithms`, `cmake`, `education`

### 3. Create Releases

```bash
# Create a release tag
git tag -a v1.0.0 -m "Version 1.0.0 - Initial Release"

# Push tags to GitHub
git push origin v1.0.0
```

Then on GitHub:
- Go to **Releases** → **Create release**
- Select tag `v1.0.0`
- Add release notes

### 4. Set Up GitHub Actions (CI/CD)

The `.github/workflows/build.yml` should already exist.

Verify in GitHub:
1. **Actions** tab
2. Should see build workflow
3. Watch for green checkmarks on commits

### 5. Add Topics & Description

Repository details:
```
⚙ Settings → Repository details

About: A comprehensive C++17 space mission scheduler with 6 custom data structures and algorithms

Topics: cpp, data-structures, algorithms, cmake, education
```

## Protecting Main Branch (Optional)

For more serious project:

1. **Settings** → **Branches**
2. **Add rule**
3. Apply to `main`
4. Require pull request reviews
5. Require status checks to pass

## Troubleshooting

### "fatal: not a git repository"
```bash
cd to the correct directory
git init
```

### "fatal: could not read Username"
```bash
# Use HTTPS with token (easier)
git remote set-url origin https://github.com/YOUR_USERNAME/space-mission-scheduler.git

# Or setup SSH keys
ssh-keygen -t ed25519 -C "your@email.com"
```

### "Updates were rejected"
```bash
# Pull latest changes first
git pull origin main

# Resolve any conflicts
# Then push again
git push origin main
```

### "Authentication failed"
- Check GitHub token/SSH key
- Use Personal Access Token for HTTPS:
  ```bash
  git clone https://YOUR_TOKEN@github.com/YOUR_USERNAME/repo.git
  ```

## Good Practices

✅ Commit regularly with meaningful messages  
✅ Keep main branch clean (merge through PRs)  
✅ Use branches for features  
✅ Keep documentation updated  
✅ Push frequently  
✅ Use semantic versioning for tags  

## Example Workflow After Initial Commit

```bash
# Create feature branch
git checkout -b feature/add-memory-optimization

# Make changes
# Edit files...

# Commit changes
git add .
git commit -m "feat: Optimize hash table memory usage"

# Push feature branch
git push origin feature/add-memory-optimization

# Go to GitHub, create Pull Request
# Review, discuss, merge

# Back to main
git checkout main
git pull origin main
```

## Sharing Your Project

### GitHub URL
```
https://github.com/YOUR_USERNAME/space-mission-scheduler
```

### Clone Command
```bash
git clone https://github.com/YOUR_USERNAME/space-mission-scheduler.git
```

### For Portfolio
- Share repository link
- Highlight README.md
- Show documentation
- Demo the application

## GitHub Profile Impact

This project will:
✅ Show in your GitHub profile  
✅ Demonstrate C++ proficiency  
✅ Show software architecture skills  
✅ Prove testing capabilities  
✅ Display documentation ability  

Great for:
- Job interviews
- Freelance proposals
- Portfolio building
- Demonstrating expertise

---

**Your project is now on GitHub!** 🎉

Visit: `https://github.com/YOUR_USERNAME/space-mission-scheduler`

Share it, use it, and continue improving!
