# Deploying the Protryx web suite to Hostinger (from GitHub)

This folder is a self-contained **static** site: plain HTML/CSS/JS, no server, no
build step. The root (`/`) redirects to the corporate site; each product lives at
its own path:

| Path | Product |
|------|---------|
| `/` → `/protryx-corporate/` | Corporate site |
| `/protryx-ai-chat/` | PTX AI chat |
| `/protryx-ai-docs/` | PTX AI document intelligence |
| `/protryx-assess/` | Protryx Assess (+ dashboards) |
| `/protryx-assess-labs/` | Assess Lab Builder |
| `/protryx-tambola/` | Tambola (prototype) |
| `/protryx-id/` | Protryx ID hub |
| `/protryx-design-system/` | Design system |

All cross-links are relative, so the suite works with **no sign-in** once deployed.

---

## Step 1 — Put this folder in its own GitHub repo

The suite lives in its own repo (not the big PTX-AI repo, which holds the AI
training code). A local repo is already prepared; after you create the empty
GitHub repo, push it:

```sh
# On GitHub: create a new repo named "protryx-web" (empty, no README).
cd protryx-web
git remote add origin https://github.com/riteshtummalawork/protryx-web.git
git branch -M main
git push -u origin main
```

## Step 2 — Connect the repo in Hostinger (auto-deploy)

In **hPanel**:

1. Open the website for **protryx.com** → **Advanced → GIT** (Git Version Control).
2. **Repository:** `https://github.com/riteshtummalawork/protryx-web.git`
   **Branch:** `main`
   **Directory:** leave blank (deploys to the site root / `public_html`).
3. **Create** / **Deploy**. hPanel clones the repo into your site root.
4. Enable **Auto-deployment**: hPanel shows a **webhook URL** — add it in the
   GitHub repo under **Settings → Webhooks** (content type `application/json`,
   event: push). After that every `git push` redeploys automatically.

> If your plan shows GitHub as a sign-in option instead of a repo URL, choose
> **Connect GitHub**, authorize Hostinger, then pick `protryx-web` / `main`.

## Step 3 — Point protryx.com at the hosting

If `protryx.com` is already on this Hostinger hosting plan, it serves the files
directly — nothing more to do. If the domain's DNS is elsewhere, in Hostinger
**Domains → DNS** (or your DNS provider) set the domain's A record to the
hosting's IP (shown on the website's dashboard).

HTTPS: enable the free SSL in hPanel (**Security → SSL**) if it isn't automatic.

---

## Subdomains already in the ecosystem (leave as-is)
- `tambola.protryx.com` → the real Tambola app — unrelated to this static deploy.
- `exam.protryx.com` → the exam platform (see the exam repo's `deploy/vps/`).

## Updating the site later
With auto-deploy on: edit files, `git push`, done. Without it: in hPanel's GIT
page click **Deploy** to pull the latest `main`.

## Manual alternative (no Git)
hPanel **Files → File Manager** (or FTP): upload the contents of this folder into
`public_html`. Re-upload to update.
