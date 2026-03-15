# ProtocolRX — Deploy Guide (No Terminal Required)

Everything here is done in your browser. No coding tools needed.

---

## STEP 1: Create accounts (~3 min)

You need two free accounts. They connect to each other.

### GitHub (where your code lives)
1. Go to **https://github.com/signup**
2. Create an account with your email
3. Verify your email when they send one

### Vercel (what turns your code into a live app)
1. Go to **https://vercel.com**
2. Click **Sign Up**
3. Click **"Continue with GitHub"** — this links them together
4. Authorize Vercel when prompted

---

## STEP 2: Upload your code to GitHub (~3 min)

### Create a new repository
1. Go to **https://github.com/new**
2. Repository name: **protocol-rx**
3. Leave it set to **Public**
4. **DO NOT** check "Add a README file"
5. Click **Create repository**

### Upload the project files
You'll land on a page with setup instructions. Look for the link that says **"uploading an existing file"** — click it.

Now you need to upload the files from the zip:

1. Open the **protocol-rx** folder you unzipped on your computer
2. Select **ALL** the files and folders inside it:
   - `.gitignore`
   - `index.html`
   - `package.json`
   - `vite.config.js`
   - `public/` (folder)
   - `src/` (folder)
3. Drag them all onto the GitHub upload area

**Important:** Upload the *contents* of the folder, not the folder itself. GitHub should show the individual files, not a single "protocol-rx" folder.

4. At the bottom of the page, click the green **"Commit changes"** button

You should now see your files listed on the repo page.

---

## STEP 3: Deploy on Vercel (~2 min)

1. Go to **https://vercel.com/dashboard**
2. Click **"Add New..."** → **"Project"**
3. You'll see **protocol-rx** listed — click **Import**
4. **Don't change any settings** — Vercel figures it out automatically
5. Click **Deploy**
6. Wait about 60 seconds while it builds
7. You'll see **"Congratulations!"** with a preview
8. Your app is now live at a URL like **protocol-rx.vercel.app**

Click the URL to make sure it works in your browser.

---

## STEP 4: Add it to your phone (~1 min)

### iPhone (use Safari — this only works in Safari):
1. Open **Safari** on your iPhone
2. Go to your Vercel URL (e.g. `protocol-rx.vercel.app`)
3. Tap the **Share button** (square with an arrow, bottom of screen)
4. Scroll down and tap **"Add to Home Screen"**
5. Tap **Add**
6. It's now on your home screen as a standalone app

### Android (use Chrome):
1. Open **Chrome**
2. Go to your Vercel URL
3. Tap the **three-dot menu** (top right)
4. Tap **"Add to Home screen"** or **"Install app"**
5. Confirm

---

## HOW TO UPDATE THE APP LATER

When we make changes to the code in Claude, I'll give you the updated file. Here's how to upload it:

1. Go to your repo: **https://github.com/YOUR_USERNAME/protocol-rx**
2. Navigate to the file that changed (usually **src/App.jsx**)
3. Click on the file name to open it
4. Click the **pencil icon** (top right of the file) to edit
5. **Select all** the text (Ctrl+A / Cmd+A) and **delete it**
6. **Paste** the new code I gave you
7. Click the green **"Commit changes"** button
8. Vercel auto-redeploys in ~30 seconds

That's it. Your app updates automatically. Just refresh it on your phone.

---

## TROUBLESHOOTING

**Vercel says "No framework detected":**
Your files are probably nested one level too deep. On your GitHub repo page you should see `package.json` directly — not inside another folder. If you see `protocol-rx/package.json`, you uploaded the folder instead of its contents. Delete the repo, recreate it, and re-upload just the contents.

**App looks broken or blank:**
Check that `src/App.jsx` and `src/main.jsx` both uploaded correctly. Go to your GitHub repo and click into the `src` folder — you should see both files.

**"Add to Home Screen" doesn't appear on iPhone:**
Make sure you're using **Safari**, not Chrome or another browser. This feature is Safari-only on iOS.
