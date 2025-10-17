# 🚀 AstroWind + Sveltia CMS + Netlify Template

<img src="https://raw.githubusercontent.com/arthelokyo/.github/main/resources/astrowind/lighthouse-score.png" align="right"
     alt="AstroWind Lighthouse Score" width="100" height="358">

A production-ready template combining the powerful **AstroWind theme** with **Sveltia CMS** for seamless content management and optimized for **Netlify** deployment.

## 🎯 Using This Template

### Method 1: Via GitHub.com (Recommended)

1. Click the green **"Use this template"** button at the top of this repository
2. Select **"Create a new repository"**
3. Choose a repository name for your new project
4. Click **"Create repository"**
5. Clone your new repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_NEW_REPO.git
   cd YOUR_NEW_REPO
   npm install
   npm run dev
   ```

### Method 2: Via GitHub CLI

```bash
# Create a new repository from this template
gh repo create my-new-project --template beezeebly/astrowind-sveltia-netlify --public --clone

# Navigate into the new project
cd my-new-project

# Install dependencies
npm install

# Start development server
npm run dev
```

Your site will be running at `http://localhost:4321`

## ✨ What's Included

This template extends the popular AstroWind theme with:

- ✅ **Sveltia CMS** - Modern, fast Git-based headless CMS (Netlify/Decap CMS successor)
- ✅ **Pre-configured Netlify** - Deploy-ready configuration with Identity & Git Gateway setup
- ✅ **Editorial Workflow** - Draft, review, and publish content with ease
- ✅ **Latest Dependencies** - All packages updated to their most recent compatible versions
- ✅ **Production-ready** scores in **PageSpeed Insights** reports
- ✅ Integration with **Tailwind CSS 3.4** supporting **Dark mode** and **_RTL_**
- ✅ **Fast and SEO friendly blog** with automatic **RSS feed**, **MDX** support, **Categories & Tags**
- ✅ **Image Optimization** (using **Astro Assets** and **Unpic** for Universal image CDN)
- ✅ Generation of **project sitemap** based on your routes
- ✅ **Open Graph tags** for social media sharing

<br>

## 📋 Prerequisites

- Node.js 18.17.1+ or 20.3.0+ or 21.0.0+
- npm or yarn package manager
- GitHub account (free)
- Netlify account (free tier works perfectly)

<br>

## 🚀 Quick Start

### 1. Use This Template

Click **"Use this template"** on GitHub or clone directly:

```bash
git clone https://github.com/YOUR_USERNAME/astrowind-sveltia-netlify.git my-new-project
cd my-new-project
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Development Server

```bash
npm run dev
```

Visit `http://localhost:4321` to see your site in action!

<br>

## 🛠️ Configuration for Your Project

### Update CMS Configuration

Edit `public/admin/config.yml` and update these values:

```yaml
backend:
  name: github
  repo: YOUR_GITHUB_USERNAME/YOUR_REPO_NAME  # ⚠️ Change this!
  branch: main
  base_url: https://YOUR_SITE.netlify.app    # ⚠️ Update after deploying
```

### Update Site Settings

Edit `src/config.yaml` to customize your site:

```yaml
site:
  name: Your Site Name
  site: https://yoursite.com
  # ... customize other settings
```

<br>

## 📝 Content Management with Sveltia CMS

### Blog Posts Location
All blog posts are stored in `src/data/post/` as Markdown (`.md`) or MDX (`.mdx`) files.

### Frontmatter Structure

Each blog post uses YAML frontmatter:

```yaml
---
publishDate: 2025-01-15T00:00:00Z
author: Your Name
title: Your Awesome Post Title
excerpt: A compelling short description for listings
image: https://images.unsplash.com/photo-...
category: Tutorials
tags:
  - astro
  - tailwind
  - cms
metadata:
  canonical: https://yoursite.com/your-post-slug
---

Your markdown content here...
```

### Managing Content

**Option 1: Via CMS (After Netlify Setup)**
- Access at `/admin` on your live site
- Visual interface for creating and editing posts
- Editorial workflow with drafts and reviews

**Option 2: Directly in Code**
- Create `.md` or `.mdx` files in `src/data/post/`
- Commit and push to GitHub
- Changes go live on next build

<br>

## 🌐 Netlify Deployment Guide

### Step 1: Push to GitHub

```bash
# Initialize git if not already done
git init

# Add your GitHub remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Commit and push
git add .
git commit -m "Initial commit: AstroWind + Sveltia CMS"
git push -u origin main
```

### Step 2: Deploy to Netlify

1. Log in to [Netlify](https://app.netlify.com)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** and authorize Netlify to access your repositories
4. Select your repository
5. Netlify will auto-detect build settings from `netlify.toml`:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
   - **Node version**: Auto-detected from package.json
6. Click **"Deploy site"**

⏱️ First deploy takes 2-3 minutes. Grab a coffee!

### Step 3: Configure Netlify Identity

After your site deploys successfully:

1. Go to your **site dashboard** on Netlify
2. Navigate to **"Site configuration"** → **"Identity"**
3. Click **"Enable Identity"**
4. Configure **Registration preferences**:
   - Select **"Invite only"** (recommended for security)
   - This prevents random people from accessing your CMS
5. Scroll down to **"External providers"**:
   - Click **"Add provider"**
   - Enable **"GitHub"** (allows login with GitHub accounts)
6. Save settings

### Step 4: Enable Git Gateway

Still in Site configuration:

1. Navigate to **"Identity"** → **"Services"**
2. Find **"Git Gateway"**
3. Click **"Enable Git Gateway"**
4. This allows the CMS to commit directly to your GitHub repo

### Step 5: Update CMS Config with Netlify URL

Now that you have your Netlify URL (e.g., `https://wonderful-site-abc123.netlify.app`):

```bash
# Edit public/admin/config.yml
# Update line 7 with your actual Netlify URL:
base_url: https://your-actual-site.netlify.app

# Commit and push
git add public/admin/config.yml
git commit -m "Update CMS config with Netlify URL"
git push
```

Netlify will automatically rebuild with the new config.

### Step 6: Invite Content Editors

1. In Netlify dashboard → **"Identity"** tab
2. Click **"Invite users"**
3. Enter email addresses of people who should access the CMS
4. They'll receive an invitation email with setup instructions
5. Once accepted, they can access the CMS at: `https://your-site.netlify.app/admin`

<br>

## ✏️ Using Sveltia CMS

### Accessing the CMS

Visit `https://your-site.netlify.app/admin` and:
1. Click **"Login with GitHub"** or use email
2. Authenticate with Netlify Identity
3. Welcome to your content management interface!

### Creating a New Blog Post

1. In the CMS, click **"Blog Posts"** in the left sidebar
2. Click **"New Blog Post"**
3. Fill in the fields:
   - **Title** (required) - Your post headline
   - **Excerpt** - Short description shown in listings
   - **Author** - Your name or pen name
   - **Publish Date** - When to publish (can be future date)
   - **Category** - Choose from: Tutorials, News, Case Studies, Guides, Resources
   - **Tags** - Add multiple tags for organization
   - **Featured Image** - Paste image URL or upload
   - **Body** - Write your content using Markdown
4. Click **"Save"** (saves as draft)
5. When ready, click **"Publish"** to make it live

### Editorial Workflow

Sveltia CMS includes a built-in workflow:

- **Drafts** - Work in progress, not visible publicly
- **In Review** - Ready for review by team members
- **Ready** - Approved and published to your site

Each stage creates a branch in GitHub. When published, it merges to main and triggers a build.

### Editing Existing Posts

1. Click **"Blog Posts"** in the CMS
2. Select the post you want to edit
3. Make your changes
4. Click **"Save"** then **"Publish"**

Changes go live within 1-2 minutes after publishing!

<br>

## 🎨 Customization

### Theme Colors

Edit `tailwind.config.js` to customize your color palette:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        50: '#...',
        // ... your colors
      }
    }
  }
}
```

### Site Metadata & Settings

Edit `src/config.yaml` for:
- Site name and description
- Navigation menus
- Blog pagination settings
- Social media links
- Analytics configuration
- UI theme (light/dark/system)

### Adding New CMS Collections

Want to manage other content types? Edit `public/admin/config.yml`:

```yaml
collections:
  - name: "pages"
    label: "Pages"
    folder: "src/pages"
    create: true
    fields:
      - {label: "Title", name: "title", widget: "string"}
      - {label: "Body", name: "body", widget: "markdown"}
```

<br>

## 📂 Project Structure

```
/
├── public/
│   ├── admin/                    # Sveltia CMS
│   │   ├── index.html           # CMS interface
│   │   └── config.yml           # CMS configuration
│   ├── _headers
│   └── robots.txt
├── src/
│   ├── assets/
│   │   ├── images/              # Image assets
│   │   └── styles/
│   │       └── tailwind.css     # Tailwind config
│   ├── components/              # Reusable components
│   ├── data/
│   │   └── post/                # Blog posts (Markdown/MDX)
│   ├── layouts/                 # Page layouts
│   ├── pages/                   # Routes
│   │   ├── [...blog]/           # Dynamic blog routes
│   │   └── index.astro          # Homepage
│   ├── utils/                   # Helper functions
│   ├── config.yaml              # Site configuration
│   └── navigation.ts            # Navigation config
├── netlify.toml                 # Netlify deployment config
├── astro.config.ts              # Astro configuration
├── tailwind.config.js           # Tailwind configuration
└── package.json                 # Dependencies
```

<br>

## 🔧 Development Commands

| Command             | Action                                             |
| :------------------ | :------------------------------------------------- |
| `npm install`       | Install dependencies                               |
| `npm run dev`       | Start dev server at `localhost:4321`               |
| `npm run build`     | Build production site to `./dist/`                 |
| `npm run preview`   | Preview production build locally                   |
| `npm run check`     | Check project for errors (Astro + ESLint + Prettier) |
| `npm run fix`       | Auto-fix ESLint and Prettier issues                |
| `npm run astro ...` | Run Astro CLI commands                             |

<br>

## 📦 Key Dependencies

- **Astro**: ^5.14.5 - Modern static site generator
- **Tailwind CSS**: ^3.4.18 - Utility-first CSS framework
- **Sveltia CMS**: ^0.106.3 - Git-based headless CMS
- **@astrojs/tailwind**: ^5.1.5 - Astro Tailwind integration
- **@astrojs/mdx**: ^4.3.7 - MDX support for Astro

<br>

## 🐛 Troubleshooting

### CMS Won't Load at /admin

**Fixes:**
- Verify Netlify Identity is enabled in your site settings
- Check that Git Gateway is enabled
- Ensure `public/admin/config.yml` has the correct GitHub repo URL
- Check browser console for JavaScript errors
- Try in incognito mode to rule out browser extensions

### Can't Login to CMS

**Fixes:**
- Verify you've been invited via Netlify Identity
- Check your email for the invitation link
- Make sure GitHub provider is enabled in Netlify Identity settings
- Try logging out and back in
- Clear browser cache and cookies

### Changes Not Appearing on Site

**Fixes:**
- Check Netlify deploy status (might still be building)
- Verify the post isn't marked as `draft: true`
- Check that the publish date isn't in the future
- Look for build errors in Netlify logs
- Try a manual rebuild in Netlify dashboard

### Build Failures on Netlify

**Fixes:**
- Run `npm run build` locally to reproduce the error
- Run `npm run check` to catch syntax errors
- Verify Node version matches requirements (18.17.1+)
- Check Netlify build logs for specific error messages
- Ensure all dependencies are in `package.json` (not just `devDependencies`)

### Local CMS Development

To test the CMS locally without deploying:

1. Uncomment this line in `public/admin/config.yml`:
   ```yaml
   local_backend: true
   ```

2. Run the Netlify CMS proxy server:
   ```bash
   npx netlify-cms-proxy-server
   ```

3. In another terminal, start your dev server:
   ```bash
   npm run dev
   ```

4. Access CMS at `http://localhost:4321/admin`

<br>

## 📚 Resources & Documentation

- [Astro Documentation](https://docs.astro.build)
- [AstroWind Original Template](https://github.com/onwidget/astrowind)
- [Sveltia CMS Documentation](https://github.com/sveltia/sveltia-cms)
- [Netlify Documentation](https://docs.netlify.com)
- [Netlify Identity Guide](https://docs.netlify.com/visitor-access/identity/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

<br>

## 🎯 Quick Setup Checklist

Use this checklist when setting up a new project from this template:

- [ ] Clone or use this repository as a template
- [ ] `npm install` to install dependencies
- [ ] Update `public/admin/config.yml` with your GitHub repo
- [ ] Update `src/config.yaml` with your site information
- [ ] Customize colors in `tailwind.config.js` (optional)
- [ ] Test locally with `npm run dev`
- [ ] Push to GitHub
- [ ] Deploy to Netlify
- [ ] Enable Netlify Identity
- [ ] Enable Git Gateway
- [ ] Update `config.yml` with your Netlify URL
- [ ] Push the config update
- [ ] Invite team members to CMS
- [ ] Test creating a post at `/admin`
- [ ] Celebrate! 🎉

<br>

## 🤝 Contributing

This is a template repository designed to be forked and customized. Feel free to:

- Fork for your own projects
- Submit issues if you find bugs
- Contribute improvements via pull requests
- Share your success stories!

<br>

## 💡 Use Cases

This template is perfect for:

- **Marketing websites** with a blog
- **Agency sites** with case studies
- **Personal portfolios** with project showcases
- **Documentation sites** with articles
- **Startup landing pages** with news/updates
- **Community sites** with resources

<br>

## 📄 License

Based on the AstroWind template by Arthelokyo. Licensed under the MIT license — see the [LICENSE](./LICENSE.md) file for details.

<br>

## 🎉 Ready to Build!

You now have a powerful, fast, and easy-to-manage website setup. Focus on creating great content while the tech stack handles performance, SEO, and deployment automatically.

**Questions or issues?** Check the troubleshooting section above or open an issue on GitHub.

**Happy building!** 🚀
