# AIGovOps Foundation Website

Static website for aigovopsfoundation.org

## Quick Start - Deploy to CloudFlare Pages

### 1. Push to GitHub

```bash
# Initialize git repository (if not already done)
cd aigovops-website
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - AIGovOps Foundation website"

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/aigovops-website.git

# Push to GitHub
git push -u origin main
```

### 2. Deploy on CloudFlare Pages

1. Log into your CloudFlare account
2. Go to **Pages** in the left sidebar
3. Click **Create a project**
4. Choose **Connect to Git**
5. Select your GitHub repository: `aigovops-website`
6. Configure build settings:
   - **Project name**: aigovopsfoundation (or your preferred name)
   - **Production branch**: main
   - **Build command**: (leave empty - static site)
   - **Build output directory**: `/`
7. Click **Save and Deploy**

### 3. Configure Custom Domain

1. In CloudFlare Pages, go to your project settings
2. Navigate to **Custom domains**
3. Click **Set up a custom domain**
4. Enter: `aigovopsfoundation.org`
5. Follow CloudFlare's DNS configuration instructions
6. Wait for DNS propagation (usually 5-15 minutes)

## File Structure

```
aigovops-website/
├── index.html          # Homepage
├── styles.css          # All styling
├── script.js           # Mobile menu & interactions
├── manifesto.html      # Full manifesto page (TODO)
├── about.html          # About page (TODO)
├── contact.html        # Contact page (TODO)
├── resources.html      # Resources page (TODO)
└── README.md           # This file
```

## Current Status

✅ **Complete:**
- Homepage with all sections
- Responsive design
- Mobile menu
- Modern styling

📝 **TODO - Placeholder Pages Needed:**
- `/manifesto.html` - Full manifesto from the separate document
- `/about.html` - Foundation story, team, 501(c)(3) info
- `/contact.html` - Contact form or email
- `/resources.html` - Playbooks, templates, case studies (coming soon)
- `/privacy.html` - Privacy policy
- `/terms.html` - Terms of use
- `/code-of-conduct.html` - Community code of conduct

## Local Development

To test locally, you can use any simple HTTP server:

### Option 1: Python
```bash
python -m http.server 8000
```
Then visit: http://localhost:8000

### Option 2: Node.js (if you have it)
```bash
npx serve
```

### Option 3: VS Code
Install the "Live Server" extension and click "Go Live"

## Updating the Site

Any changes pushed to the `main` branch on GitHub will automatically trigger a new deployment on CloudFlare Pages.

```bash
# Make your changes
git add .
git commit -m "Description of changes"
git push origin main
```

CloudFlare will rebuild and deploy automatically (usually takes 30-60 seconds).

## External Links to Update

Once you have real domains/accounts set up, update these links in `index.html`:

- `https://aigovopsfoundation.org` → Your actual community signup page
- `https://aigovops.io` → Your GitHub organization
- `https://aigovops.substack.com` → Your Substack newsletter
- Social media links in footer

## Notes

- The site is fully responsive (mobile, tablet, desktop)
- No external dependencies or frameworks
- Fast loading (all static HTML/CSS/JS)
- Modern browser support
- Accessible navigation
- SEO-friendly structure

## Support

For questions about the website code, contact your development team.
For questions about AIGovOps Foundation, visit aigovopsfoundation.org/contact
