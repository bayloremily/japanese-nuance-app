# Getting Started: GitHub Setup

## Option 1: Quick Start (Simplest)

### 1. Create a new repository on GitHub
- Go to [github.com/new](https://github.com/new)
- Name it: `japanese-nuance-app`
- Description: "An immersive, story-driven app teaching Japanese language nuance"
- Choose: Public (for community contributions)
- DO NOT initialize with README (we already have one)
- Click "Create repository"

### 2. Push from your local repo
```bash
cd "/Users/emilyschaedle/Documents/Vibe Coding/Japanese-Nuance-App"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/japanese-nuance-app.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

✅ **Done!** Your repo is now on GitHub.

---

## Option 2: GitHub CLI (Faster Alternative)

If you have [GitHub CLI](https://cli.github.com/) installed:

```bash
cd "/Users/emilyschaedle/Documents/Vibe Coding/Japanese-Nuance-App"

# Create repo directly from terminal
gh repo create japanese-nuance-app \
  --source=. \
  --remote=origin \
  --push \
  --public

# Add description
gh repo edit --description "An immersive, story-driven app teaching Japanese language nuance"

# Enable discussions
gh repo edit --enable-discussions
```

---

## Option 3: GitHub Desktop App

1. Open GitHub Desktop
2. File → Add Local Repository
3. Select `/Users/emilyschaedle/Documents/Vibe Coding/Japanese-Nuance-App`
4. Click "Publish repository"
5. Name it `japanese-nuance-app`, make it public

---

## Post-Upload: Configure GitHub

### 1. Enable Features (GitHub Settings)
```
Repository → Settings → Features
✓ Discussions (for community feedback)
✓ Issues (for bug reports)
✓ Wiki (documentation)
```

### 2. Set Up GitHub Pages (to host the prototype)
```
Settings → Pages
Source: main branch / docs folder (or root)
Custom domain: (optional)
```

This will make your prototype viewable at:
`https://YOUR_USERNAME.github.io/japanese-nuance-app`

### 3. Add Topics (for discoverability)
```
Settings → Topics
Add: japanese, language-learning, education, nuance, immersive-learning
```

### 4. Create a GitHub release
```bash
git tag v0.1.0-prototype
git push origin v0.1.0-prototype

# Or via GitHub UI:
# Releases → Draft a new release → Tag: v0.1.0-prototype
```

---

## Share Your Project

### Social Media Templates

**Twitter:**
```
Just released a proof-of-concept for a Japanese language app 
that teaches NUANCE instead of memorization 🇯🇵

Built an interactive prototype showing how contextual learning 
can help with intuition for Japanese.

GitHub: [link]
Try it: [GitHub Pages link]

#japanese #languagelearning #EdTech
```

**Reddit:**
- Post to r/LearnJapanese, r/LanguageLearning, r/japanese
- Link to the prototype
- Explain the philosophy

**Dev Communities:**
- Indie Hackers
- Product Hunt (if you want visibility)
- Dev.to

---

## Making Your Prototype Playable Online

### Option A: GitHub Pages (Free, Easy)

The prototype is already static HTML—just enable GitHub Pages!

```
Settings → Pages → Select "main" branch
Visit: https://YOUR_USERNAME.github.io/japanese-nuance-app/index.html
```

### Option B: Vercel (Free, Fast)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd "/Users/emilyschaedle/Documents/Vibe Coding/Japanese-Nuance-App"
vercel

# Follow prompts, get a live URL
```

### Option C: Netlify (Free, Good UI)

Drag and drop your project folder at [netlify.com](https://netlify.com)

---

## Setting Up Collaboration

### For Contributors

Add this to your README:
```markdown
## 🤝 Contributing

We're looking for:
- Native Japanese speakers to verify explanations
- Scenario ideas
- Design feedback
- Code contributions

See [CONTRIBUTING.md](./CONTRIBUTING.md)
```

### Create a Discussion Board

On GitHub → Discussions tab:
- Create categories:
  - "Nuance Feedback" - Native speakers verify explanations
  - "Scenario Ideas" - Brainstorm new scenes
  - "Design & UX" - Visual feedback
  - "Q&A" - General questions

---

## Local Development After Pushing

```bash
# Make changes locally
# Edit index.html, etc.

# Commit and push
git add .
git commit -m "Improve explanation for challenge 3"
git push origin main

# GitHub Pages auto-updates
# Vercel auto-deploys
```

---

## Next Development Steps

Once your repo is live:

1. **Get feedback** on the prototype
   - Share in language learning communities
   - Ask native speakers for nuance verification
   - Gather UI/UX feedback

2. **Plan Phase 1** (React web app)
   - Start a discussion: "Phase 1 Tech Stack Decision"
   - Get community input
   - Create a project board (GitHub Projects)

3. **Expand scenarios**
   - Create issues for each new scenario
   - Assign to contributors

4. **Track progress**
   - Use GitHub Issues as task tracker
   - Create a Kanban board (GitHub Projects)

---

## Troubleshooting

### "Git not found"
```bash
# Install Git
brew install git

# Configure
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### "Cannot push to repository"
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your@email.com"

# Add to GitHub: Settings → SSH and GPG keys

# Or use HTTPS with personal access token:
# Settings → Developer settings → Personal access tokens
```

### GitHub Pages not showing
Wait a few minutes for GitHub to build. Check:
`Settings → Pages → Visit site`

---

## Useful GitHub Features

### GitHub Projects (Free task tracker)
```
Repository → Projects → New project
Track: To do, In progress, Done
```

### GitHub Milestones
```
Issues → Milestones
Create: "Phase 1: Web App", "Phase 2: Mobile", etc.
```

### Branch Protection
```
Settings → Branches → Add rule
Main branch: Require PR reviews
```

---

## You're Ready! 🚀

Your project is now:
- ✅ Version controlled
- ✅ Backed up on GitHub
- ✅ Shareable with collaborators
- ✅ Playable online (if GitHub Pages enabled)
- ✅ Ready for community contributions

**Next:** Share the link, gather feedback, plan Phase 1!

Questions? Create an issue on your GitHub repo.
