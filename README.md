# My Portfolio — Deploy on Vercel

A single-page portfolio for Data Scientists & ML Engineers.

---

## 🗂 Files

```
portfolio/
├── index.html     ← the entire portfolio (edit your details here)
├── vercel.json    ← tells Vercel how to deploy it
└── README.md      ← this file
```

🌐 Live Portfolio: https://my-portfolio-gamma-one-28.vercel.app/

---

## ✏️ Customize before deploying

Open `index.html` and find + replace these placeholders:

| Search for | Replace with |
|---|---|
| `Rohit Bhatia` | Your name |
| `rohit.l.bhatia@gmail.com` | Your email |
| `Rohitbhatia2802` (GitHub) | Your handles |
| Job titles / companies in timeline | Your actual experience |
| Project names & descriptions | Your real projects |

---

## 🚀 Deploy on Vercel (3 ways)

### Option A — Vercel CLI (fastest)
```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Go into the portfolio folder
cd portfolio

# 3. Deploy!
vercel

# Follow the prompts — it'll give you a live URL like:
# https://my-portfolio-abc123.vercel.app
```

### Option B — Drag & Drop (easiest for beginners)
1. Go to **vercel.com** and sign up (free)
2. Click **"Add New Project"**
3. Drag your `portfolio/` folder into the upload area
4. Click **Deploy** — done in ~30 seconds!

### Option C — GitHub + Vercel (best for ongoing updates)
1. Push this folder to a GitHub repo
2. Go to **vercel.com** → "Import Git Repository"
3. Connect your GitHub and select the repo
4. Click Deploy
5. Every time you `git push`, Vercel auto-redeploys ✨

---

## 🌐 Custom domain (optional)

After deploying on Vercel:
1. Go to your project → **Settings → Domains**
2. Add your domain (e.g. `alexsharma.dev`)
3. Vercel gives you DNS records to add at your domain registrar
4. Done — HTTPS is automatic!

---

## 💡 Tips

- All styles are in `index.html` — no separate CSS file needed
- Works on mobile out of the box
- Page size is under 50KB — loads instantly
- No framework, no build step, no Node.js required
