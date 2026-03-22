# CodeLab — Deploy to GitHub Pages (5 minutes)

## Why GitHub Pages?
Opening the HTML file directly on Android causes CORS errors that block the
GitHub search API. GitHub Pages gives the app a real https:// address which
fixes this completely. It's also free and takes about 5 minutes to set up.

---

## Step-by-step

### 1. Create a GitHub account (if you don't have one)
Go to https://github.com and sign up — free.

### 2. Create a new repository
- Click the + icon top-right → New repository
- Name it: codelab  (or anything you like)
- Set to Public
- Check "Add a README file"
- Click Create repository

### 3. Upload the files
- In your new repo, click "Add file" → "Upload files"
- Upload ALL 4 files from this folder:
    index.html
    manifest.json
    icon.svg
    sw.js
- Scroll down, click "Commit changes"

### 4. Enable GitHub Pages
- Go to Settings (tab in your repo)
- Scroll to "Pages" in the left sidebar
- Under "Source" select: Deploy from a branch
- Branch: main   Folder: / (root)
- Click Save
- Wait ~60 seconds

### 5. Open your app
Your app will be live at:
    https://YOUR-USERNAME.github.io/codelab/

Open that URL in Chrome on your tablet.

### 6. Install as a home screen app
- In Chrome, tap the menu (⋮ three dots)
- Tap "Add to Home screen"
- Tap Add
- The app now appears on your home screen and opens full-screen
  in landscape with no browser chrome — like a native app.

---

## Setting up your API keys (first time)

### Anthropic (for the Claude co-pilot)
1. Go to https://console.anthropic.com → API Keys → Create key
2. Copy the key (starts with sk-ant-…)
3. Paste it in the "API Key" box in the right panel of CodeLab
4. Click Activate — it saves locally and you won't need to enter it again

### GitHub token (optional — for private repos and committing code)
1. Go to https://github.com/settings/tokens → Generate new token (classic)
2. Check the "repo" scope
3. Copy and paste into the GitHub token field in CodeLab

---

## Updating the app later
Just re-upload index.html to your GitHub repo to get any new versions.
