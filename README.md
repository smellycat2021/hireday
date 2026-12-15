
# HireDay website (hireday.care)

A one-page static site. Files:

- `index.html` – the whole page, CSS included
- `CNAME` – tells GitHub Pages to serve the site at hireday.care
- `README.md` – this file

## Before you publish: add your photo

Put a square photo named `na.jpeg` in the same folder as `index.html`. The bio and contact section are already filled in.

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub, for example `hireday-site`. (Pages on a private repo needs a paid plan.)
2. Upload `index.html`, `CNAME` and `na.jpeg` to the repo root, or push them with git:
   ```
   git init && git add . && git commit -m "HireDay site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/hireday-site.git
   git push -u origin main
   ```
3. In the repo go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. Under *Custom domain*, `hireday.care` should already show (it comes from the CNAME file). If not, type it and save.
5. Once DNS is working (below), tick **Enforce HTTPS**. The checkbox can take up to about an hour to become available while GitHub issues the certificate.

Optional but recommended: verify the domain under your GitHub account **Settings → Pages → Add a domain**, which stops anyone else from claiming it on GitHub.

## Namecheap DNS

In Namecheap: **Domain List → hireday.care → Manage → Advanced DNS**.

First delete the default records Namecheap adds (the `CNAME www → parkingpage.namecheap.com` and the `URL Redirect @` record). **Don't touch any MX or TXT records** you added for email.

Then add:

| Type | Host | Value | TTL |
|---|---|---|---|
| A Record | `@` | `185.199.108.153` | Automatic |
| A Record | `@` | `185.199.109.153` | Automatic |
| A Record | `@` | `185.199.110.153` | Automatic |
| A Record | `@` | `185.199.111.153` | Automatic |
| CNAME Record | `www` | `<your-username>.github.io.` | Automatic |

Replace `<your-username>` with your GitHub username (no repo name in it).

DNS usually updates within 30 minutes but can take up to 24 hours. To check, run `dig hireday.care +short` – you should see the four 185.199.x.153 addresses.
