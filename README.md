# فِكدار | FIKDAR — Free Preview, static only

**Purpose:** Deploy the free public demonstration on Render; no user registration, payment, admin access, database, or connected AI model.

**What to publish:** Only `public-demo/`. This Git source intentionally excludes the private/backend project, records, credentials and user data.

**Render:**
1. Store these contents (not their containing ZIP filename) in a GitHub/GitLab/Bitbucket repository.
2. On Render, create **Static Site** from that repository. Use default branch `main` (or the actual branch), build command `echo 'Static build: no dependencies'`, and publish directory `public-demo`. Alternatively use `render.yaml` Blueprint and review its plan before approval.
3. Use the free static-site option only; do not enable paid instances, card payments, or custom domains without approval.
4. Wait for a successful deploy before sharing its actual `*.onrender.com` URL, then test live HTTPS, `index.html`, JS/CSS, privacy and terms, file download, and absence of private endpoints.

**Limits:** This preview is not a paid learning platform or live support desk; no real AI chat or talking presenter. The name is provisional pending trademark/domain checks. The canonical project record is in the separate ChatGPT Library, not this public repository.

**Deployment safety:** `public-demo/robots.txt` requests no indexing. Check static security headers applied in Render dashboard. Review accessibility/privacy before sending visitors.