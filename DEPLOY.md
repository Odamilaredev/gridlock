# Gridlock — Deploy to Netlify via Git

## Step 1 — Prepare Your Project Files

Create a folder on your computer called `gridlock`. Inside it, place these files:

```
gridlock/
├── index.html          ← the game file
└── 1000664906.png      ← the logo image
```

> The image filename in the HTML references `1000664906.png` — make sure the filename matches exactly.

---

## Step 2 — Create a GitHub Repository

1. Go to https://github.com and sign in (or create a free account).
2. Click the **+** button (top right) → **New repository**.
3. Name it `gridlock`, set it to **Public**, then click **Create repository**.
4. Open your terminal / command prompt and run:

```bash
cd path/to/your/gridlock-folder

git init
git add .
git commit -m "Initial commit — Gridlock game"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/gridlock.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

---

## Step 3 — Connect to Netlify

1. Go to https://app.netlify.com and sign in (you can log in with GitHub).
2. Click **Add new site** → **Import an existing project**.
3. Choose **GitHub** as your Git provider.
4. Authorize Netlify to access your repositories if prompted.
5. Find and select your `gridlock` repository.

---

## Step 4 — Configure Build Settings

On the deploy settings screen:

| Field             | Value          |
|-------------------|----------------|
| Branch to deploy  | `main`         |
| Build command     | *(leave empty)*|
| Publish directory | `.` or leave blank |

Click **Deploy site**.

---

## Step 5 — Your Site Is Live!

Netlify will give you a URL like:
```
https://gridlock-abc123.netlify.app
```

You can rename this to something custom (e.g. `gridlock-game`) in:
**Site settings → Domain management → Options → Edit site name**

---

## Step 6 — Auto-Deploy on Every Update

From now on, whenever you push changes to GitHub:

```bash
git add .
git commit -m "Update game"
git push
```

Netlify will automatically redeploy within ~30 seconds. No manual steps needed.

---

## Optional: Custom Domain

If you own a domain (e.g. `mygame.com`):

1. Go to **Site settings → Domain management → Add custom domain**
2. Enter your domain and follow the DNS instructions
3. Netlify provides a free SSL certificate automatically

---

## Summary

```
Your files → GitHub repo → Netlify imports → Live URL
Any git push → Netlify auto-redeploys → Site updates instantly
```
