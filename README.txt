AimFit Gym Website — Vercel Deployment Guide
=============================================

METHOD 1: Drag & Drop (Easiest — No account setup needed)
----------------------------------------------------------
1. Go to https://vercel.com and sign up / log in (free account is enough).
2. Click "Add New Project" → then click "Deploy" tab.
3. Drag and drop this entire folder (the one containing index.html) onto the Vercel upload area.
4. Vercel will auto-detect it as a static site.
5. Click Deploy — your site goes live in ~30 seconds!
6. To connect your custom domain: Go to Project Settings → Domains → Add your domain.

METHOD 2: Vercel CLI
--------------------
1. Install Vercel CLI: npm install -g vercel
2. Open terminal in this folder.
3. Run: vercel
4. Follow the prompts — select your account, project name, etc.
5. Done! Your site is live.

NOTES:
  - vercel.json is already included for proper single-page app routing.
  - No environment variables or database needed — pure static site.
  - All WhatsApp links, phone numbers, Google Maps are pre-configured.
  - Free Vercel plan is more than enough for this site.

Support: Contact your web developer for any changes.
