# 🚀 DODGE & COLLECT Game - GitHub Pages Hosting Guide

## आपकी Game GitHub Pages पर Host करने के लिए:

### Step 1: Files Download करें
1. आपकी सारी files ready हैं इस folder में: `game/game/Collect-Man/`
2. सभी files को download करें या copy करें

### Step 2: GitHub Repository बनाएं
1. GitHub.com पर जाएं
2. "New repository" click करें  
3. Repository name दें (जैसे: `dodge-collect-game`)
4. "Public" select करें
5. "Create repository" click करें

### Step 3: Files Upload करें
Option A - Web Interface:
1. "uploading an existing file" link पर click करें
2. सारी files drag & drop करें
3. Commit message लिखें: "DODGE & COLLECT Game"
4. "Commit new files" पर click करें

Option B - Command Line (अगर आपके पास git है):
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
# सारी files copy करें repository folder में
git add .
git commit -m "DODGE & COLLECT Game"
git push
```

### Step 4: GitHub Pages Enable करें
1. Repository में "Settings" tab
2. Left sidebar में "Pages"
3. Source: "Deploy from a branch"
4. Branch: "main" select करें
5. Folder: "/ (root)" select करें
6. "Save" click करें

### Step 5: Game Deploy करें
Terminal में या Git Bash में:
```bash
npm install
npm run deploy
```

🎉 **2-3 मिनट बाद आपकी game live हो जाएगी!**
URL: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME`

---

## ⚡ Quick Deploy Commands:
```bash
# Install dependencies
npm install

# Build for production
npm run build:client

# Deploy to GitHub Pages  
npm run deploy
```

## 🔄 Future Updates:
हर बार changes के बाद:
```bash
git add .
git commit -m "Updated game"  
git push
npm run deploy
```

## 🌐 Alternative Free Hosting:

### Netlify (Recommended - Easiest):
1. netlify.com पर जाएं
2. "New site from Git" 
3. Repository connect करें
4. Auto-deploy हो जाएगी

### Vercel:
1. vercel.com पर जाएं  
2. "Import Project"
3. GitHub repository select करें
4. Deploy automatically

---
**आपकी DODGE & COLLECT game अब production ready है! 🎮**