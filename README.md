# scrumbuddy-legal

Static GitHub Pages site hosting ScrumBuddy's Privacy Policy and Terms of Service.

---

## File Structure

```
scrumbuddy-legal/
├── index.html       ← Landing page with links to both documents
├── privacy.html     ← Full Privacy Policy (GDPR + CCPA + COPPA)
├── terms.html       ← Full Terms of Service
├── style.css        ← Mobile-first Material Design 3 styling
├── README.md        ← This file
└── .gitignore
```

---

## ⚠️ TODO Items Before Going Live

These **must** be resolved before submitting to the App Store or Google Play:

1. **Replace placeholder email addresses**
   - Search both HTML files for `<!-- TODO: replace with real email -->`
   - Replace `privacy@scrumbuddy.app` with the real, monitored privacy inbox
   - Replace `support@scrumbuddy.app` with the real support inbox
   - Configure email routing (Gmail alias, ProtonMail, or company domain)

2. **Replace jurisdiction placeholder**
   - Search `terms.html` for `<!-- TODO: replace with actual jurisdiction -->`
   - Replace `"jurisdiction of ScrumBuddy Developer's residence"` with the actual governing law
   - Example: `"laws of the State of California, United States"`

3. **Remove `noindex` meta tags** (once documents are final)
   - Both `privacy.html` and `terms.html` contain `<meta name="robots" content="noindex, nofollow" />`
   - Remove or change to `index, follow` when docs are ready to be publicly indexed

---

## How to Update Legal Documents

The source of truth lives in the ScrumBuddy app repo:
- `ScrumBuddy/docs/privacy/privacy-policy.md`
- `ScrumBuddy/docs/privacy/terms-of-service.md`

**Update workflow:**
1. Edit the `.md` files in the ScrumBuddy app repo (via `@legal` → `@po` → `@eng` pipeline)
2. Re-convert changed sections to HTML in this repo (manually or via the AI pipeline)
3. Update the "Last updated" date in the `<p class="last-updated">` element and the footer
4. Commit and push to `main` — GitHub Pages deploys automatically within ~30 seconds

---

## Enabling GitHub Pages

1. Create a new GitHub repository named `scrumbuddy-legal`
2. Push this directory to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "chore: initial legal pages for ScrumBuddy"
   git remote add origin https://github.com/<username>/scrumbuddy-legal.git
   git push -u origin main
   ```
3. Go to **Settings → Pages**
4. Under "Source", select **Deploy from a branch**
5. Select branch: `main`, folder: `/ (root)`
6. Click **Save**
7. GitHub Pages will be live at `https://<username>.github.io/scrumbuddy-legal/` within ~2 minutes

---

## Live URLs (once deployed)

| Page | URL |
|---|---|
| Landing | `https://<username>.github.io/scrumbuddy-legal/` |
| Privacy Policy | `https://<username>.github.io/scrumbuddy-legal/privacy.html` |
| Terms of Service | `https://<username>.github.io/scrumbuddy-legal/terms.html` |

Register both `privacy.html` and `terms.html` URLs in:
- **Apple App Store Connect:** App Information → Privacy Policy URL
- **Google Play Console:** Store listing → Privacy Policy

---

## Maintenance Notes

- No build step required — pure static HTML/CSS
- No JavaScript — no tracking, no analytics, no cookies
- `meta robots noindex` is set by default to prevent draft indexing; remove when ready for production
- All links between pages use relative paths — works on any subdomain or path prefix
