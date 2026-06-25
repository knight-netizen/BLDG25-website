# New WordPress Site — Build & Deploy Checklist

A high-level outline for creating a new site from scratch using Docker + Bricks + Claude Code.

---

## 0. One-Time Machine Setup (do once, then skip)
- Install Docker Desktop
- Install VS Code
- Install Node.js (LTS)
- Install Claude Code: `npm install -g @anthropic-ai/claude-code` → log in
- Install Git → set name/email
- Password manager + 2FA on key accounts
- Turn on disk encryption

---

## 1. Create the Local Site (Docker)
- Open Docker Desktop (let it start)
- Create a new project folder (e.g., `new-site`)
- Open the folder in VS Code
- Add `docker-compose.yml` + `uploads.ini` (ask Claude to write them)
- Terminal → `docker compose up -d`
- Go to `http://localhost:8080` → finish WordPress install (write down admin login)

---

## 2. Install Theme + Plugins
- Bricks theme → activate → enter license
- Bricks child theme → activate
- Core Framework → activate
- Novamira (free) → activate
- Novamira Pro → activate → license → enable AI Abilities
- UpdraftPlus, Fluent Snippets, WPForms (as needed)
- If app-password is blocked: add `WP_ENVIRONMENT_TYPE = local` via `WORDPRESS_CONFIG_EXTRA` in compose → `docker compose up -d`

---

## 3. Connect Claude (Novamira)
- Novamira → Connect → choose **Claude Code** → generate app password → Copy prompt
- VS Code terminal → `claude` → paste prompt → let it write config → restart (`/exit`, then `claude`)
- Test: `Using novamira-localhost, list active plugins and theme`

---

## 4. Set Up Safety Net
- UpdraftPlus → run a backup + set a schedule
- Git → init repo + `.gitignore` (track child theme + docker files only) → commit
- Create a **private** GitHub repo → push

---

## 5. Build the Site (with Claude)
- Prompt with: `Using novamira-localhost, ...`
- Build: header, footer, homepage, pages
- Preview at `localhost:8080` → refine in the Bricks editor
- Back up before big changes

---

## 6. Publish Locally
- Publish all pages
- Settings → Reading → set static homepage
- Settings → Permalinks → Save

---

## 7. Deploy to Staging
- **Local:** All-in-One WP Migration → Export to File (`.wpress`)
- **Staging:** install plugin → Import file → confirm overwrite
- Log back in → Settings → Permalinks → Save
- Reactivate Bricks license
- **Delete Novamira + Novamira Pro** (never on a live site) + remove app passwords
- Settings → Reading → discourage search engines
- Password-protect the staging site
- Confirm HTTPS → test all pages

---

## 8. Deploy to Production (when ready)
- Same export/import process → production host
- Point domain + enable SSL
- Remove Novamira, lock down, back up

---

## Daily Start Ritual
- Open Docker Desktop (containers green)
- Open project folder in VS Code
- Terminal → `claude`
- Prompt with `Using novamira-localhost, ...`
- Site: `http://localhost:8080`

---

## Security Rules (always)
- Novamira = **local only**, never on a live site
- Always name the server (`novamira-localhost`) in prompts
- Back up before big changes
- Keep WordPress / Bricks / plugins updated (on a backed-up site)
- Never commit secrets (wp-config, passwords)
