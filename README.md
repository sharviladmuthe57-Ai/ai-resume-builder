# AI Resume Builder

An AI-powered resume builder using Claude. Paste your details in one prompt — get a clean, ATS-ready resume in seconds.

## Deploy to Vercel (2 minutes)

### Option A — Drag & Drop (Easiest)
1. Go to [vercel.com](https://vercel.com) and log in
2. Click **"Add New Project"**
3. Drag the entire `ai-resume-builder` folder onto the page
4. Click **Deploy**
5. Done — your site is live!

### Option B — GitHub (Recommended)
1. Create a new repo on GitHub, upload these files
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your GitHub repo
4. Click **Deploy**

### Option C — Vercel CLI
```bash
npm i -g vercel
cd ai-resume-builder
vercel
```
Follow the prompts. Your site is live in ~30 seconds.

## Files
```
ai-resume-builder/
├── index.html      ← The entire app (one file)
├── vercel.json     ← Vercel deployment config
└── README.md       ← This file
```

## How it works
- User pastes their details as a free-form prompt
- Claude AI (claude-sonnet-4-6) formats it into a structured resume
- 3 templates: Modern, Minimal, Technical
- Print to PDF directly from the browser

## Features
- Zero backend needed — pure static HTML
- ATS-friendly resume output
- Print / Save as PDF
- Copy to clipboard
- Example prompt loader
- Mobile responsive
