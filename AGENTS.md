# AGENTS.md

- The entire app is one static file: `public/index.html` (inline CSS + JS). No framework, no build step, no package.json.
- `netlify.toml` publishes `public/`.
- Persistence is `localStorage` only (keys like `ziba_gold_app_password_v1`, plus orders and logo keys defined at the top of the script). The password lock is client-side convenience, not real security.
- jsPDF is loaded from cdnjs for PDF order slips.
- Keep edits surgical inside the single file; preserve the gold/obsidian brand variables in `:root`.
- If cross-device sync is requested, add Netlify Database + a Netlify Server/Function API and swap the `localStorage` load/save functions.
