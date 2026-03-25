---
name: ed-deployment-rules
description: "Deployment rules and pre-flight checklists for GitHub Pages, Vercel, and custom domain setups. Use when deploying a website or web application to any hosting platform, setting up GitHub Pages, using Vercel CLI, configuring custom domains, or troubleshooting deployment issues. Trigger when the user mentions deploy, publish, go live, GitHub Pages, Vercel, Netlify, hosting, custom domain, CNAME, HTTPS, .nojekyll, or deployment status checks. Also trigger for Chinese requests like 部署, 上线, 发布网站, 配置域名, GitHub Pages部署. This is for deployment operations — NOT for building the site itself."
---

# Deployment Rules

Pre-flight checklists and rules for deploying websites to various platforms.

## GitHub Pages

Before deploying to GitHub Pages, check ALL of the following:

1. **GitHub Actions enabled** — verify Actions is turned on in repo settings
2. **`.nojekyll` file exists** in the root directory (prevents Jekyll processing, which can break CSS/JS paths)
3. **Only push files the site needs** — exclude `node_modules`, `.env`, development config files, and other non-production files
4. **Check deployment status at most once** then report the result — do NOT loop-wait for build status. If the build isn't done, tell the user and move on.

## Vercel

- Prefer **Vercel CLI** (`vercel` / `vercel --prod`) over GitHub Actions deployment, unless the user explicitly asks for the Actions approach.
- Vercel CLI is faster for iteration and provides instant preview URLs.

## Custom Domains

- Before configuring a custom domain, check if an existing **CNAME record conflicts** with the new setup.
- Verify **HTTPS settings** are valid and properly configured before declaring deployment complete.
- DNS propagation can take time — warn the user that the domain may not work immediately.
