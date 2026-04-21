# HPP Consult Website

## Deploy to Netlify from GitHub

1. Push this repo to GitHub
2. Go to app.netlify.com → Add new site → Import from Git
3. Select your GitHub repo
4. Build settings:
   - Build command: (leave empty)
   - Publish directory: `.`
5. Click Deploy

## Site Structure

| File | Page |
|------|------|
| `index.html` | Home, Services, About, Intake, Contact |
| `roi/index.html` | ROI Calculator (protected) |
| `po/index.html` | Purchase Order (protected) |

## Password Protection

Set up in Netlify Dashboard:
- Site configuration → Access control → Password protection
- ROI Calculator (`/roi/`): password `2026`
- Purchase Order (`/po/`): password `Needtobeready`

## Updating the Site

Edit the HTML files directly and push to GitHub.
Netlify auto-deploys on every push.
