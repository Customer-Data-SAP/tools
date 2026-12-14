# Internal Tools — Landing Page (`tools`)

Static landing page that lists the internal LATAM company-data tools
(APIs: Argentina, Brazil, Chile, Colombia, Ecuador, Mexico, Peru, and the LATAM Portfolio) as cards.

---

## Repository files

| File | Purpose |
|---|---|
| `index.html` | The page itself (all the tool cards). This is what you edit. |
| `logo_transparent.png` | Logo shown in the header. |
| `README.md` | This file. |

---

## How the page is published (READ FIRST)

The **official, protected** version is hosted on **SAP BTP / Cloud Foundry** by the application
**`internal-tools-approuter`** — an AppRouter that serves this page **behind SSO login**
(XSUAA → SAP Cloud Identity Services/IAS → Azure AD). Only authenticated SAP employees can access it.

- **Access URL:** `https://internal-tools.cfapps.us10.hana.ondemand.com`
- **Cloud Foundry Org / Space:** `DH_dev-dh-sq8z7dlt` / `DEV` (region us10)

> **IMPORTANT — the most common gotcha:** BTP serves a **COPY** of `index.html` (bundled in the
> AppRouter deploy, at `internal-tools-approuter/resources/index.html`). Therefore, **editing
> `index.html` in this repository does NOT update the BTP site automatically.** You must also update
> that copy and redeploy the AppRouter (see "Publishing changes to BTP"). The public GitHub Pages
> site has been disabled; the official entry point is the BTP URL.

---

## LINK convention (most important rule)

Every tool must point to the API's **AppRouter** (which enforces login), **NEVER** to the backend
directly.

- Correct: `https://<app>-approuter.cfapps.us10.hana.ondemand.com/app/`
- Wrong: `https://<app>.cfapps...` or `https://<app>-api.cfapps...` → direct backend access returns
  **401** (blocked on purpose).

Current correct links:

| Tool | Link |
|---|---|
| Argentina | `https://api-argentina-approuter.cfapps.us10.hana.ondemand.com/app/` |
| Brazil | `https://api-brasil-approuter.cfapps.us10.hana.ondemand.com/app/` |
| Chile (SII) | `https://sii-chile-approuter.cfapps.us10.hana.ondemand.com/app/` |
| Colombia | `https://camara-colombia-approuter.cfapps.us10.hana.ondemand.com/app/` |
| Ecuador | `https://sri-ecuador-approuter.cfapps.us10.hana.ondemand.com/app/` |
| Mexico | `https://api-mexico-approuter.cfapps.us10.hana.ondemand.com/app/` |
| Peru | `https://sunat-peru-approuter.cfapps.us10.hana.ondemand.com/app/` |
| LATAM Portfolio | `https://latam-portfolio-approuter.cfapps.us10.hana.ondemand.com` |

> Naming note: the AppRouter sometimes **replaces** the `-api` suffix (e.g., backend
> `sunat-peru-api` → approuter `sunat-peru-approuter`) and sometimes **appends** `-approuter`
> (e.g., backend `api-argentina` → approuter `api-argentina-approuter`). Confirm the real name with
> `cf apps` / `cf routes`.

---

## How to ADD a new tool (card)

Inside `<div class="grid">`, copy an existing card block and adjust the fields. Template:

```html
<a class="card" href="https://NEW-APP-approuter.cfapps.us10.hana.ondemand.com/app/" target="_blank" rel="noopener" data-search="keywords for the search">
  <div class="card-row1">
    <div class="card-left"><span class="card-cat cat-api">API</span><span class="card-audience">Everyone</span></div>
    <div class="card-status" role="status"><span class="card-status-dot" aria-hidden="true"></span>Available</div>
  </div>
  <div class="card-title">Tool Name</div>
  <div class="card-desc">Short description of what the tool does.</div>
  <div class="card-foot">
    <span class="card-url" aria-hidden="true">NEW-APP-approuter.cfapps.us10.hana.ondemand.com</span>
    <span class="card-cta" aria-label="Open Tool Name">Open <svg viewBox="0 0 24 24" fill="none" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14M12 5l7 7-7 7"/></svg></span>
  </div>
</a>
```

Fields to fill:
- **`href`**: the tool's **AppRouter** URL (+ `/app/` when applicable).
- **`data-search`**: lowercase keywords so the page's search can find the card.
- **`card-cat`**: category (e.g., `API`). The `cat-api` class controls the color.
- **`card-audience`**: audience (e.g., `Everyone`).
- **`card-status`**: status (e.g., `Available`).
- **`card-title`**: display name.
- **`card-desc`**: description.
- **`card-url`**: the **same host** as `href`, without `https://` (display text only).
- **`card-cta` / `aria-label`**: `Open <name>`.

## How to EDIT or REMOVE
- **Edit:** find the tool's `<a class="card" ...>` block (tip: search by name or host) and adjust the fields.
- **Remove:** delete the entire `<a class="card"> ... </a>` block.

## Test locally
Open `index.html` in a browser (double-click). The cards and search work offline; the links will
open the real tools (which require login).

---

## Publishing workflow

### 1. Commit to the repository (source of truth)
```bash
git add index.html
git commit -m "Describe the change"
git push
```

### 2. Publish to BTP (sync the protected version)
Because BTP serves a copy, after changing `index.html`:
1. Copy the new `index.html` into `internal-tools-approuter/resources/index.html` (the AppRouter deploy package).
2. In the `internal-tools-approuter` folder (with `cf` logged in to org `DH_dev-dh-sq8z7dlt` / space `DEV`):
   ```bash
   cf push -f manifest.yml
   ```
3. Validate at `https://internal-tools.cfapps.us10.hana.ondemand.com` (asks for login and shows the page).

> **Suggested future improvement:** set up a **GitHub Action** that runs `cf push` automatically on
> every commit to `main`, removing the manual sync step.

---

## Security
- The page and all tools require **SSO login (SAP account)**. Do not put sensitive data directly in
  the HTML.
- **Always** point links to the **AppRouter** (`-approuter`), never to the backend — the backend is
  blocked directly (401) specifically to enforce login.
