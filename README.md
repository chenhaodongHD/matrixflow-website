# MatrixFlow Website

Public-facing website for **MatrixFlow** — TikTok analytics platform for cross-border e-commerce sellers.

This repo hosts:
- 🏠 Product landing page (`index.html`)
- 📄 Privacy Policy (`privacy-policy.html`)
- 📋 Terms of Service (`terms-of-service.html`)

Deployed via **GitHub Pages** at **https://matrixflow.vip**

---

## Deploy to GitHub Pages

### One-time setup

```bash
# 1. Create a public repo on github.com named "matrixflow-website"
#    (do NOT initialize with README — keep it empty)

# 2. Push this local repo
cd D:/workspace/matrixflow-website
git remote add origin git@github.com:YOUR_USERNAME/matrixflow-website.git
git branch -M main
git push -u origin main

# 3. Enable GitHub Pages
#    Go to: repo → Settings → Pages
#    Source: Deploy from a branch
#    Branch: main / root → Save

# 4. Wait 1-2 minutes, then visit:
#    https://YOUR_USERNAME.github.io/matrixflow-website/
```

### Bind custom domain (matrixflow.vip)

The `CNAME` file in this repo already declares `matrixflow.vip`. To make it work:

#### Option A: Cloudflare DNS (recommended, free)

1. Add `matrixflow.vip` to [Cloudflare](https://cloudflare.com)
2. Update nameservers at your domain registrar to Cloudflare's NS
3. In Cloudflare DNS, add:
   ```
   Type:    CNAME
   Name:    @
   Target:  YOUR_USERNAME.github.io
   Proxy:   DNS only (gray cloud)
   ```
4. In GitHub repo → Settings → Pages → Custom domain: `matrixflow.vip` → Save
5. Check "Enforce HTTPS"
6. Wait 30 min for DNS + SSL to propagate

#### Option B: Direct A records (no Cloudflare)

```
Type:    A
Name:    @
Values:  185.199.108.153
         185.199.109.153
         185.199.110.153
         185.199.111.153

Type:    CNAME
Name:    www
Target:  YOUR_USERNAME.github.io
```

---

## Local Preview

```bash
# Python
python -m http.server 8000
# → http://localhost:8000

# Node
npx serve .

# VS Code
# Use "Live Server" extension
```

---

## Update Content

Edit the HTML files directly, then:

```bash
git add .
git commit -m "update: <description>"
git push
```

GitHub Pages auto-rebuilds within 1-2 minutes.

---

## URLs After Deployment

| Page | URL |
|---|---|
| Landing page | https://matrixflow.vip/ |
| Privacy Policy | https://matrixflow.vip/privacy-policy.html |
| Terms of Service | https://matrixflow.vip/terms-of-service.html |

Use these URLs in your TikTok for Developers app registration.

---

## Contact

- Email: chenhaodong@easyislandsoftware.com
- Website: https://matrixflow.vip

© 2026 MatrixFlow. All rights reserved.
