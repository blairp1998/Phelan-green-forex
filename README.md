# Phelan Green Group — Forex Terminal

Live ZAR forex rate dashboard with SA currency news, built on Nedbank indicative rates.

---

## 🚀 Deploy to Vercel (step-by-step)

### Step 1 — Install Node.js (if you don't have it)
Download from https://nodejs.org — install the "LTS" version.

### Step 2 — Create a GitHub account (if you don't have one)
Go to https://github.com and sign up. It's free.

### Step 3 — Create a new GitHub repository
1. Go to https://github.com/new
2. Name it `phelangreen-forex`
3. Set it to **Private**
4. Click **Create repository**

### Step 4 — Upload this project to GitHub
Open your terminal (Mac: Terminal app, Windows: Command Prompt) and run:

```bash
# Navigate to the project folder (adjust path as needed)
cd phelangreen-forex

# Install dependencies
npm install

# Test it runs locally (optional but recommended)
npm run dev
# Open http://localhost:5173 in your browser to confirm it works
# Press Ctrl+C to stop

# Push to GitHub
git init
git add .
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/phelangreen-forex.git
git push -u origin main
```
Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 5 — Deploy on Vercel
1. Go to https://vercel.com and sign up with your GitHub account
2. Click **Add New Project**
3. Select your `phelangreen-forex` repository
4. Leave all settings as default — Vercel auto-detects Vite
5. Click **Deploy**

✅ Done! In ~60 seconds you'll have a live URL like:
`https://phelangreen-forex.vercel.app`

---

## 🌐 Add a custom domain (optional)

1. In Vercel, go to your project → **Settings** → **Domains**
2. Add your domain e.g. `forex.phelangreen.com`
3. Add a CNAME record in your DNS pointing to `cname.vercel-dns.com`
4. Vercel handles SSL automatically

---

## 🔄 Updating the dashboard

Any time you want to make changes:
```bash
# Make your edits, then:
git add .
git commit -m "Update dashboard"
git push
```
Vercel automatically re-deploys within ~30 seconds.

---

## 📦 Project structure

```
phelangreen-forex/
├── public/
│   └── favicon.svg          # PG logo favicon
├── src/
│   ├── main.jsx             # React entry point
│   └── App.jsx              # The full dashboard
├── index.html               # HTML shell
├── package.json             # Dependencies
├── vite.config.js           # Build config
├── vercel.json              # Vercel routing
└── .gitignore
```

---

## ⚙️ Data sources

| Data | Source | Refresh |
|------|--------|---------|
| Exchange rates | open.er-api.com (free, no key) | Every 60s |
| SA currency news | Claude AI web search | Every 10 min |

Rates are seeded with today's Nedbank indicative values on load, then updated live.
