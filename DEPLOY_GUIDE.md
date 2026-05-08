# Skin Glow PWA — Deploy to Vercel (Step-by-Step)

## What You Have

Your `pwa/` folder contains everything needed:

```
pwa/
├── index.html        ← Your complete app
├── manifest.json     ← Tells the browser "this is an app"
├── sw.js             ← Service worker for offline support
├── vercel.json       ← Vercel routing config
└── icons/
    ├── icon-192.png  ← Home screen icon
    └── icon-512.png  ← Splash screen icon
```

---

## PHASE 1: Create a GitHub Account (skip if you have one)

1. Go to **github.com**
2. Click **Sign up**
3. Enter your email, create a password, choose a username
4. Verify your email
5. Done — you now have a GitHub account

---

## PHASE 2: Upload Your Code to GitHub

### Option A: Using GitHub website (no terminal needed)

1. Log into **github.com**
2. Click the **+** icon (top right) → **New repository**
3. Repository name: `skin-glow-tracker`
4. Keep it **Public** (free hosting)
5. Do NOT check "Add a README" — leave it unchecked
6. Click **Create repository**
7. On the next page, click **uploading an existing file** link
8. Drag and drop ALL files from your `pwa/` folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `vercel.json`
   - `icons/` folder (with both PNGs inside)
9. Click **Commit changes**
10. Your code is now on GitHub

### Option B: Using Terminal (faster for future updates)

```bash
# 1. Install git if not already installed
# On Mac: it's pre-installed. Open Terminal and type:
git --version

# 2. Navigate to the pwa folder
cd ~/Documents/Claude/Projects/Skin\ Glow/pwa

# 3. Initialize git
git init

# 4. Add all files
git add .

# 5. Create first commit
git commit -m "Initial commit - Skin Glow PWA"

# 6. Connect to your GitHub repo (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/skin-glow-tracker.git

# 7. Push
git branch -M main
git push -u origin main
```

If prompted for credentials, GitHub will ask you to authenticate via browser.

---

## PHASE 3: Deploy on Vercel

1. Go to **vercel.com**
2. Click **Sign Up** → **Continue with GitHub**
3. Authorize Vercel to access your GitHub account
4. You'll land on the Vercel dashboard

### Import Your Project

5. Click **Add New...** → **Project**
6. You'll see a list of your GitHub repos
7. Find **skin-glow-tracker** and click **Import**
8. On the configure screen:
   - **Framework Preset**: select **Other**
   - **Root Directory**: leave as `.` (dot)
   - **Build Command**: leave empty
   - **Output Directory**: leave as `.` (dot)
9. Click **Deploy**
10. Wait 30–60 seconds
11. Vercel shows **Congratulations!** with your live URL

Your app is now live at: `https://skin-glow-tracker.vercel.app`
(or a similar auto-generated URL)

---

## PHASE 4: Set a Custom Domain (optional)

If you want a cleaner URL like `skinglow.yourdomain.com`:

1. In Vercel dashboard, click your project
2. Go to **Settings** → **Domains**
3. Type your domain and click **Add**
4. Vercel gives you DNS records to add at your domain registrar
5. Add the records, wait a few minutes for DNS propagation
6. HTTPS is automatic — Vercel handles the SSL certificate

If you don't own a domain, the free `.vercel.app` URL works perfectly fine.

---

## PHASE 5: Install on Your iPhone

This is the "magic" step — turns your website into a home screen app.

1. Open **Safari** on your iPhone (must be Safari, not Chrome)
2. Go to your Vercel URL: `https://skin-glow-tracker.vercel.app`
3. Wait for the page to fully load
4. Tap the **Share button** (square with up arrow, bottom center)
5. Scroll down and tap **Add to Home Screen**
6. Name it: `Skin Glow` (or whatever you prefer)
7. Tap **Add** (top right)
8. The app icon now appears on your home screen
9. Open it — it runs fullscreen, no browser bar, looks native

### Install on Android

1. Open **Chrome** on your Android phone
2. Go to your Vercel URL
3. Chrome may show a banner: **Add Skin Glow to Home screen** — tap it
4. If no banner: tap the **three dots** menu → **Add to Home screen**
5. Tap **Add**
6. App icon appears in your app drawer

---

## PHASE 6: Verify It Works

Test these things:

1. **Opens fullscreen** — no browser address bar visible
2. **Checklist works** — tap items, they get checked off
3. **Data persists** — check some items, close the app, reopen — data should be there
4. **Offline works** — turn on Airplane Mode, open the app — it should still load
5. **Exercise tab** — navigate to Exercise tab, check strength/cardio items
6. **Stats tab** — shows your streak and days logged

---

## Updating the App Later

When you want to make changes:

### If you used Option A (GitHub website):
1. Go to your repo on github.com
2. Click on `index.html`
3. Click the pencil icon (Edit)
4. Make changes
5. Click **Commit changes**
6. Vercel auto-deploys in ~30 seconds

### If you used Option B (Terminal):
```bash
cd ~/Documents/Claude/Projects/Skin\ Glow/pwa

# Edit your files, then:
git add .
git commit -m "Updated the app"
git push
```
Vercel auto-detects the push and redeploys.

---

## Troubleshooting

**App doesn't show "Add to Home Screen":**
- On iPhone, you MUST use Safari (not Chrome or other browsers)
- Make sure the page has fully loaded before tapping Share

**Data disappears between sessions:**
- The app uses localStorage — data persists unless you clear browser data
- If using Private/Incognito mode, data won't persist

**Service worker not caching:**
- Open the URL once with internet, then it caches
- Subsequent visits work offline

**Vercel deployment fails:**
- Check that all files are in the root of the repo (not inside a subfolder)
- Make sure `vercel.json` is present

---

## Cost

Everything here is free:
- GitHub: free for public repos
- Vercel: free tier covers personal projects (100 deployments/day)
- No Apple Developer fee needed
- No app review process
- Custom domain: only if you want one ($10–15/year from any registrar)
