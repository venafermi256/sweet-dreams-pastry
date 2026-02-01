# Sweet Dreams Pastry - Deploy Guide

## 🚀 Quick Deploy Steps

### Step 1: Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `sweet-dreams-pastry`
3. Set to **Public**
4. Click **Create repository**

### Step 2: Upload Files
1. In your new repo, click **"uploading an existing file"**
2. Upload these files/folders:
   - `index.html`
   - `css/` folder (with style.css inside)
   - `js/` folder (with script.js inside)
   - `README.md`
3. Click **Commit changes**

### Step 3: Enable GitHub Pages
1. Go to **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **(root)**
4. Click **Save**

### Step 4: Wait & Access
- Wait 1-2 minutes
- Your site will be at:
  `https://yourusername.github.io/sweet-dreams-pastry`

## ⚠️ Important: Fix 404 Error

If you get 404 error, make sure:

1. ✅ File is named exactly `index.html` (lowercase)
2. ✅ File is in root directory (not in subfolder)
3. ✅ Repository is set to **Public**
4. ✅ GitHub Pages is enabled in Settings
5. ✅ Wait 5 minutes after enabling Pages

## 📁 File Structure

```
sweet-dreams-pastry/
├── index.html          ← Must be in root
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## 🔗 Your Live Site

After deploy, access at:
**`https://[YOUR_USERNAME].github.io/sweet-dreams-pastry`**

Replace [YOUR_USERNAME] with your GitHub username.

---

**Need help?** Check the full README.md file for detailed troubleshooting.
