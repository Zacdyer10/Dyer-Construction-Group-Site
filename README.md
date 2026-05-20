Dyer Construction Group — Website Setup
What's in this folder
```
dyer-site/
├── index.html          ← Your main website
├── netlify.toml        ← Netlify configuration
├── admin/
│   ├── index.html      ← CMS login panel (yoursite.com/admin)
│   └── config.yml      ← CMS field definitions
├── _data/
│   ├── general.json    ← Phone, email, hero text
│   └── portfolio/      ← One JSON file per project
│       └── manifest.json
└── images/
    └── uploads/        ← Photo uploads go here
```
---
Step 1 — Create a GitHub account (free)
Go to https://github.com and sign up if you don't have one.
Step 2 — Upload this folder to GitHub
Go to https://github.com/new
Name it `dyer-construction-site`, click Create repository
Click uploading an existing file
Drag the entire contents of this folder into the browser
Click Commit changes
Step 3 — Deploy to Netlify (free)
Go to https://netlify.com and sign up with your GitHub account
Click Add new site → Import an existing project
Choose GitHub and select `dyer-construction-site`
Leave all settings as-is, click Deploy site
Your site will be live at a random URL like `amazing-jones-123.netlify.app`
Step 4 — Enable the CMS login system
In Netlify, go to Site configuration → Identity
Click Enable Identity
Under Registration, choose Invite only
Scroll to Services → Git Gateway, click Enable Git Gateway
Go to Identity → Invite users, enter your email
Check your email and accept the invite — set a password
Step 5 — Connect your Squarespace domain
In Netlify, go to Domain management → Add custom domain
Type in `dyerconstructiongroup.com`
Netlify will show you DNS records to add
Log into Squarespace → Settings → Domains → [your domain] → DNS Settings
Add the records Netlify gives you
Wait up to 24 hours — your domain will point to Netlify
---
How to add portfolio photos
Go to `yoursite.com/admin`
Log in with your email and password
Click Portfolio Projects → New Portfolio Project
Fill in the project name, upload a photo, pick a category
Click Publish — the photo appears on your site within seconds
How to edit phone/email/text
Go to `yoursite.com/admin`
Click Site Settings → General Info
Edit whatever you want and click Save
---
Need help?
The site is built with plain HTML — no complicated framework.
If you ever need changes, just reach out to whoever built this.
