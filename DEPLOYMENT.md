# Deployment Guide

Deploy Atomic Timer to make it publicly accessible. Choose your preferred platform below.

---

## 🌐 GitHub Pages (Free, Recommended)

### Step 1: Enable GitHub Pages
1. Go to **Settings** → **Pages**
2. Under "Source", select **"Deploy from a branch"**
3. Choose `main` branch and `/root` folder
4. Click **Save**
5. Wait 1-2 minutes for deployment

### Step 2: Access Your App
Your app will be live at:
```
https://runajmutha.github.io/ritual-timer/
```

### Custom Domain
1. In Settings → Pages
2. Add your custom domain (e.g., `timer.yourdomain.com`)
3. Update DNS records at your domain registrar
4. GitHub will verify and enable HTTPS

**Benefits:**
- ✅ Completely free
- ✅ Automatic HTTPS
- ✅ CDN-backed (fast globally)
- ✅ No additional setup needed
- ✅ Direct GitHub integration

---

## 🚀 Vercel (Free, Fastest)

### Step 1: Connect Repository
1. Go to [vercel.com](https://vercel.com)
2. Click **"New Project"**
3. Import your GitHub repository
4. Click **Deploy**

### Step 2: Auto-Deploy
```bash
# Every push to main branch auto-deploys!
git push origin main
```

Your app will be live at:
```
https://ritual-timer.vercel.app/
```

**Benefits:**
- ✅ Automatic deployments
- ✅ Fastest global CDN
- ✅ Free tier is generous
- ✅ Great analytics

---

## 📦 Netlify (Free, User-Friendly)

### Step 1: Connect Repository
1. Go to [netlify.com](https://netlify.com)
2. Click **"New site from Git"**
3. Choose GitHub
4. Select `ritual-timer` repository
5. Click **Deploy site**

Your app will be live at:
```
https://ritual-timer.netlify.app/
```

**Benefits:**
- ✅ User-friendly dashboard
- ✅ Built-in form handling
- ✅ Analytics included
- ✅ Easy domain management

---

## ✅ Deployment Checklist

Before deploying, ensure:

- [ ] Test offline functionality
- [ ] Mobile responsive
- [ ] Performance is good
- [ ] HTTPS enabled
- [ ] SEO tags are correct
- [ ] No console errors

---

**Last Updated:** June 2026