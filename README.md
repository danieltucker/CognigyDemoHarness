# Cognigy Demo Harness

A single-page, zero-dependency harness for demoing [Cognigy Webchat](https://github.com/Cognigy/Webchat). Save endpoint embed snippets, group them into environments with shared JS/CSS, and switch between them instantly. Tweak per-demo JavaScript and CSS in built-in editors — Save applies your changes live (CSS swaps without losing the chat conversation; JS reloads the chat to re-run).

Built for the moments when you're about to demo a chatbot and you'd rather pick "Bank of Westlake — Production" from a dropdown than dig through Notion for the embed code again.

**Live: <https://danieltucker.github.io/CognigyDemoHarness/>**

![Cognigy Demo Harness screenshot](docs/screenshot.png)

> Drop a screenshot at `docs/screenshot.png` (or replace the path above) once you have one.

---

## Quick start

The app is a single `index.html` file with no build step.

**Easiest — open it directly:**

```sh
open index.html        # macOS
# or just double-click the file in Finder / Explorer
```

Works fine from `file://` because all JS is inlined and all external imports are HTTPS.

**Or serve it statically** (recommended if you want to share over LAN):

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

**Or deploy to GitHub Pages:**
Push the repo, enable Pages under **Settings → Pages → Source: Deploy from a branch → `main` / root**. Done.

---

## Features

- **Endpoint configs** — paste a Cognigy embed snippet once, give it a title, switch between them via a dropdown.
- **Environments** — group endpoints under named envs. Each env carries its own JS/CSS that applies to every endpoint inside it, so brand-level styling lives in one place and per-demo overrides layer on top.
- **CodeMirror 6 editors** for JS and CSS, with syntax highlighting and a shared line-wrap toggle.
- **Smart Save** — `Cmd/Ctrl + S` (or the header Save button) persists your edits *and* pushes them to the live chat. CSS-only changes swap without a reload so the conversation is preserved; JS changes reload the chat to re-run.
- **Dark / light / system theme** — the entire app *and* the chat canvas follow the theme. Theme picker lives in the Configuration panel.
- **Configuration panel** — one place to manage environments, endpoints, and preferences.
- **Copy & edit endpoints** — duplicate any saved endpoint (with its JS/CSS) or edit its title and embed snippet after the fact.
- **Keyboard shortcuts** for save, panel toggle, and help.
- **localStorage persistence** — endpoints, env config, theme, panel sizes, line-wrap state all survive a refresh.
- **Single file**, no build tooling, no `node_modules`, ~95KB.

---

## How to use it

### Getting started

A fresh install opens to an empty state — there are no environments yet, and you need at least one before you can add endpoints.

1. **Create an environment.** Click the **New environment** button on the empty-state card (or pick **+ New env…** from the env dropdown in the header). Give it a name like `Production`, `Staging`, or `Demo accounts`.
2. **Add an endpoint.** Pick **+ New endpoint…** from the endpoint dropdown in the header. Paste the full Cognigy embed snippet (both `<script>` tags) and give it a title:
   ```html
   <script src="https://github.com/Cognigy/Webchat/releases/latest/download/webchat.js"></script>
   <script>
     initWebchat("https://endpoint-app-us.cognigy.ai/<your-token>");
   </script>
   ```
   The endpoint URL is extracted automatically. The chat loads in the canvas with the bubble in the bottom-right.

The header shows the hierarchy: env (parent, accent-tinted) **›** endpoint (child). Pick env first, then endpoint — both pickers include `+ New …` actions inline.

### Editing JS/CSS for an endpoint

1. With an endpoint loaded, leave the **Changes apply to** toggle (top of the dock) set to **This endpoint**.
2. Type into the JS or CSS editor on the left.
3. Click **Save** in the header (or hit `Cmd/Ctrl + S` — or `Cmd/Ctrl + Enter` from inside an editor). Your edits persist *and* go live in the chat. CSS-only changes swap without reloading the chat (your conversation stays). JS changes trigger a chat reload so the new code runs.

### Editing env-level JS/CSS

Env-level styles share across every endpoint in the env — useful for brand colors, fonts, or shared event handlers.

1. Flip the **Changes apply to** toggle in the dock to **Whole env**. The active half lights up purple; section labels show a small `Env` badge so you know which scope you're editing.
2. Edit the JS or CSS as normal.
3. Save. Env-level styles apply *under* the endpoint's own JS/CSS — the endpoint can override via CSS specificity, and endpoint JS runs after env JS.

When the chat loads, the order is: env CSS, then endpoint CSS; env JS runs, then endpoint JS runs.

### Configuration panel

Click **Configuration** in the header to open the panel. The sidebar groups environments at the top and a **Preferences** section at the bottom:

- **Environments** — select any env to:
  - Rename it inline (live-saves on blur)
  - Manage its endpoints: click the **pencil** to edit title/embed snippet, the **copy icon** to duplicate, or **✕** to delete
  - Hit **+ New endpoint** to add a fresh one to this env
  - Delete the whole env (Danger zone — including the last one, which returns you to the empty state)
- **Preferences → Appearance** — set the theme (Dark / Light / System). Applies to the harness and the chat canvas in lockstep.

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Cmd/Ctrl + S` | Save current scope (endpoint or env, whichever is active) |
| `Cmd/Ctrl + Enter` | Save from inside an editor |
| `Cmd/Ctrl + B` | Show / hide the code dock |
| `Cmd/Ctrl + /` | Open the help dialog |
| `Esc` | Close the active dialog |

---

## Storage

All data lives in your browser's `localStorage`:

| Key | Contents |
|---|---|
| `cognigy-demo-envs` | Array of envs, each containing its endpoints |
| `cognigy-demo-active-env` | ID of the active env |
| `cognigy-demo-active-endpoint` | ID of the active endpoint |
| `cognigy-demo-ui` | Theme, dock width, panel sizes, line-wrap state, scope |

**Caveats:**

- **Single browser, single user.** Configs don't sync across machines or browsers. Clearing site data wipes everything.
- **No backup.** There's no built-in export/import yet. If you have configs you can't lose, copy out the `cognigy-demo-envs` localStorage value manually (DevTools → Application → Local Storage).
- **Auto-migration from v0.1.0.** If you previously used the v0.1.0 flat config format, opening v0.2.0+ auto-wraps your existing configs into a `"Default"` env. No data lost. Fresh installs (no prior data) start with no envs — you create your first env explicitly.

---

## Browser support

Modern evergreen browsers. Specifically requires:

- `<dialog>` element — Chrome 37+, Firefox 98+, Safari 15.4+
- `<script type="importmap">` — Chrome 89+, Firefox 108+, Safari 16.4+
- ES2022 module syntax

Tested on recent Chrome, Edge, Safari, and Firefox. The chat canvas uses an iframe that needs network access to `github.com` (for the webchat bundle) and your Cognigy endpoint domain.

---

## Tech notes

- **No build step.** The entire app is one `index.html` with inline `<style>` and inline `<script type="module">`. Open and run.
- **CodeMirror 6** loaded from [esm.sh](https://esm.sh) via an `<script type="importmap">`. The import map pins shared packages (`@codemirror/state`, `@codemirror/view`, `@lezer/*`, etc.) so each transitive dependency resolves to a single module instance — without this, esm.sh would ship multiple copies of `@codemirror/state` and break CodeMirror's `instanceof` checks.
- **Iframe-hosted webchat.** The Cognigy webchat library exposes no teardown API, so each config switch reloads an iframe with a fresh srcdoc. This also sandboxes user-provided JS away from the harness itself.
- **postMessage protocol** between the parent and the iframe shim:
  - `init` (parent → iframe): URL + combined CSS + combined JS + theme
  - `apply-css` (parent → iframe): live CSS swap without reload
  - `apply-theme` (parent → iframe): theme follows the harness
  - `js-error` / `webchat-error` (iframe → parent): bubble runtime errors as toasts

The iframe template uses `<\/script>` escape sequences inside the JS string literal so it doesn't prematurely close the outer script tag.

---

## Project status

- **v0.5.3** — current. Fix Flash of Wrong Theme on initial load — synchronous theme bootstrap reads the saved preference before first paint; iframe srcdoc receives the resolved theme directly so it paints in the right palette.
- **v0.5.2** — added a top border to the CSS section header so the split between the JS editor and the CSS panel reads cleanly.
- **v0.5.1** — removed the header Delete button — endpoints are now only deleted from within the Configuration panel (via the ✕ icon on each endpoint row), making the header lighter.
- **v0.5.0** — UI consolidation: single Save button (Apply removed; Save smart-applies CSS without reload), `+ New endpoint…` inline in the endpoint picker, single shared Wrap toggle, header **Configuration** button replaces the buried "Manage envs" link, theme picker moved into Configuration → Preferences → Appearance.
- **v0.4.0** — copy + edit endpoint flows, scope-toggle copy clarified, drag/resize fix for the dock when the cursor crosses the iframe.
- **v0.3.0** — reworked top bar with hierarchical env › endpoint pickers, no auto-default env, amplified scope toggle, info-glyph button.
- **v0.2.0** — environments + endpoints, cascade, scope toggle, manage-envs modal.
- **v0.1.0** — flat config list (auto-migrated forward).

Possible future work (no commitments):

- JSON export / import for configs
- Custom dropdown popovers instead of native `<select>` for the env picker actions
- Per-endpoint device-frame toggle (mobile / desktop preview)
- Versioning or undo for JS/CSS edits
- Move endpoints between envs

---

## Contributing

This started as a personal tool, but pull requests and issues are welcome.

If you're filing a bug, include:

- Browser and version
- A short description of what you did and what happened
- Any console errors

If you're adding a feature, please open an issue first to discuss — the single-file no-build constraint is deliberate, and feature creep can quietly violate it.

---

## Acknowledgments

The visual language (logo monogram, dark palette, pill components, uppercase section labels) is inspired by [CognigyCodeSandbox](https://github.com/danieltucker/CognigyCodeSandbox), a sister project for testing Cognigy Code Node JavaScript without spinning up a session.

Cognigy Webchat itself: [Cognigy/Webchat](https://github.com/Cognigy/Webchat).

---

## License

MIT — see [LICENSE](LICENSE) when added.
