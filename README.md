# ed-deployment-rules

Claude Code skill: Deployment pre-flight checklists for GitHub Pages, Vercel, and custom domains.

## What it does

Automatically triggers when you deploy a website, providing pre-flight checks for:
- **GitHub Pages** — Actions enabled, `.nojekyll` file, clean push
- **Vercel** — CLI-first workflow, preview URLs
- **Custom Domains** — CNAME conflicts, HTTPS verification, DNS propagation warnings

## Install

Copy `SKILL.md` into your Claude Code skills directory:

```bash
# Clone this repo
git clone https://github.com/golivestores/ed-deployment-rules.git

# Copy to your skills folder
cp -r ed-deployment-rules ~/.claude/skills/ed-deployment-rules
```

Then restart Claude Code. The skill will auto-trigger on deployment-related tasks.
