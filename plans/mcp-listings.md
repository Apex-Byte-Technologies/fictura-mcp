# FTA-63: Claim the Fictura MCP listings and show the logo everywhere

Branch: `arsh/mcp-listings` (cut from `origin/main` at 2ee01cc). Status: **plan only, waiting for Arsh's approval.** Nothing has been written anywhere outside this file.

## What I found

### 1. The repo's own logos are wrong
Every logo file in this repo is an old pixel-art globe, not the Fictura "F":

| File | Size | Used by |
| --- | --- | --- |
| `assets/fictura-icon.svg` | 512 | nothing yet |
| `assets/fictura-icon-{48,128,256,400,512}.png` | 48 to 512 | README header (128), Cursor plugin `logo` (512) |
| `assets/fictura-logo-plate-512.png` | 512 | nothing yet |
| `openai/assets/icon.png`, `openai/assets/logo.png` | 128, 512 | `openai/plugin.json` |
| `plugins/fictura/assets/icon.png` | 512 | Claude Code plugin |

So the README already "opens with the logo", but it is the wrong logo.

### 2. The hosted icons match Arsh's files
- `https://fictura.co/brand/fictura-icon.svg` and `https://fictura.co/brand/dark/icon-512.png` both load (200) and show the same cream "F" (`#f7deb6`) on dark green (`#1c3f28`) as `~/Desktop/fictura_logo.jpg`.
- Only difference: the hosted ones have rounded corners; the Desktop file is a full square. Same mark, same colors. Directories that crop to a circle or rounded square look fine with either.

### 3. Most directories show the GitHub org avatar
Glama's repo listing and MCP Market both pull the **Apex-Byte-Technologies org avatar**, not anything in the repo. So the cleanest fix for those two is the new Fictura org (FTA-64) having the Fictura logo as its avatar.

### 4. Where each directory stands (checked 2026-11-28)

| Directory | Listed now? | Logo now | How to claim, submit or fix | Account needed | Docs |
| --- | --- | --- | --- | --- | --- |
| Official MCP Registry | Yes, `co.fictura/mcp` 0.1.2 | Fictura "F" | Nothing to do. Repo URL needs updating after the org move (FTA-64 owns `server.json`). | none | registry.modelcontextprotocol.io |
| Glama (repo listing) | Yes, **unclaimed** | Apex org avatar | Add `glama.json` with `maintainers` at repo root, then press Claim. Org repos must use the file. Logo is set in Glama admin after claiming. A repo moved to a new org becomes a new listing and needs a new claim. | Glama, GitHub sign-in | glama.ai/llms.txt, glama.ai/mcp/faq, glama.ai/blog/2025-07-08-what-is-glamajson |
| Glama (connector listing) | Yes, `glama.ai/mcp/connectors/co.fictura/mcp`, **ownership verified** (via registry namespace) | Llama placeholder | Set thumbnail in Glama admin. Not affected by the org move. | same Glama account | same |
| Smithery | No | n/a | **Cannot be done.** Smithery joined Arcade; CLI, accounts and publishing stopped on 2026-10-31. Only a hand-picked set of verified servers is shown. No submit path exists. | n/a | smithery.ai/future |
| mcp.so | Yes, `mcp.so/servers/fictura` (from our issue chatmcp/mcpso#6421, closed) | Plain "F" placeholder | No logo field. Ask on the issue or email support@mcp.so to set the icon, add the repo link, fix "no auth" (we use OAuth) and the 44 vs 88 tools mismatch. Paid $39 form exists; not needed. | GitHub | mcp.so/llms.txt, mcp.so/submit |
| MCP Market | Yes, `mcpmarket.com/server/fictura` | Apex org avatar | No claim flow. Logo follows the GitHub org avatar. Fix via the new org avatar, or email support@mcpmarket.com. Optional $29 for "Official" badge. | unclear | mcpmarket.com/submit |
| PulseMCP | No | n/a | Submissions and edits **paused** (since 2026-09-03). It auto-imports from the Official Registry once reopened. Nothing to do but keep the registry entry current. | n/a | pulsemcp.com/submit, pulsemcp.com/api |
| Cursor | No | n/a | Publisher application at `cursor.com/marketplace/publish` (sign-in needed, form hidden until then). Each plugin is reviewed. Needs a valid `.cursor-plugin/plugin.json` with `logo` pointing at a repo file. Community fallback: cursor.directory. | Cursor | cursor.com/docs/reference/plugins, cursor.com/docs/mcp/install-links |
| Claude connector directory | No | n/a | Paid Claude account (Owner on Team/Enterprise) submits at `claude.ai/directory/manage` > Submit new > MCP connector. Every tool needs a `title` and `readOnlyHint` or `destructiveHint`. Needs privacy policy URL, support contact, docs URL, icon, permanent slug, test of every tool. Optional second submission: Claude Code plugin bundle from this repo. Auto-scanned, listed as "Community" first. | paid Claude | claude.com/docs/connectors/building/submission, .../review-criteria, claude.com/docs/plugins/submit |

### 5. Other things that matter
- **Codegraph** is not installed (no CLI, no MCP tool), so I could not build a map. This repo has no source code (config, docs and images only), so I read the few files directly.
- **Open PR #4** (`arsh/tools-refresh`) also edits `README.md`, `plugin.json`, `.cursor-plugin/plugin.json`, `openai/plugin.json`. My README edit is one line to keep conflicts small.
- **FTA-64** will edit `README.md` GitHub URLs, `plugin.json` and `server.json` `repository.url`. New org name is final: `fictura`, so the repo becomes `fictura/fictura-mcp` (not transferred yet).
- **GitHub social preview** is not set (`usesCustomOpenGraphImage: false`). GitHub has no API for it; it is a manual upload in Settings. GitHub recommends 1280x640; `fictura_logo_v2.jpg` is 1280x853 (15 KB), which GitHub accepts. A repo transfer keeps it.

## Plan

### Rule from Arsh: add the new one first, remove the old one last
Nobody can lose access to any Fictura MCP at any point, and each directory should end with exactly **one** Fictura listing. So:
- Where we are already listed (Glama, mcp.so, MCP Market, the Official Registry), keep the listing and update it in place if the directory allows that.
- Where a new submission is needed instead (for example a new Glama repo listing after the org move), submit the new one, wait until it is approved and live, then remove the old one so only one remains.
- Never delete, unclaim or change an existing listing, connector, registry entry or config until its replacement is set up **and** checked working (listing loads, logo shows, the server connects).
- The endpoint `https://mcp.fictura.co/mcp`, the `co.fictura/mcp` registry entry and the `@fictura/mcp` npm package stay as they are in this ticket.
- After the org move: claim the **new** Glama repo listing first, check it, and only then ask Glama to retire the old Apex one. Same for any listing that shows the old repo URL: add or update to the new URL, check it, then clean up the old.
- GitHub keeps redirecting the old repo URL after a transfer, so old links keep working in the meantime.

### Step A. Repo changes on `arsh/mcp-listings` (after approval, no external writes)
1. **Replace every logo file** with the Fictura "F", keeping the same file names and sizes so nothing that points at them breaks:
   - `assets/fictura-icon.svg` = the hosted `fictura.co/brand/fictura-icon.svg`.
   - `assets/fictura-icon-{48,128,256,400,512}.png`, `openai/assets/icon.png` (128), `openai/assets/logo.png` (512), `plugins/fictura/assets/icon.png` (512) = resized from the rounded-corner hosted 512 PNG (400 and up made from the SVG so they stay sharp).
   - `assets/fictura-logo-plate-512.png` = full-square version from `fictura_logo.jpg`, for directories that want a square upload.
   - Add `assets/fictura-social-preview.jpg` = copy of `fictura_logo_v2.jpg`, so the upload source lives in the repo.
2. **Add `glama.json`** at the repo root:
   ```json
   {
     "$schema": "https://glama.ai/mcp/schemas/server.json",
     "maintainers": ["Arshroop-Saini"]
   }
   ```
   (Final list depends on question 2.)
3. **README, one line only:** change the tagline under the header so it starts with "Fictura". Draft:
   > Fictura gives your AI agent your mobile app's real paywalls, funnels, experiments, attribution and crashes, and lets it build paywall and onboarding drafts you review before anything goes live.

   Leave the Glama badge comment for later, filled in once the listing is claimed under its final URL.
4. Check: open each image, confirm the README header renders on the branch, confirm `.cursor-plugin/plugin.json` and `openai/plugin.json` paths still resolve, grep the diff for keys/tokens, em dashes and "Apex".
5. Commit, push, open the PR into `main` (not merged). PR body: what changed, what was tested, what was not done (Smithery, PulseMCP), no AI trailer.

### Step B. External steps (each one needs Arsh's yes; Arsh does every sign-in)
| # | Action | Who clicks | Result URL |
| --- | --- | --- | --- |
| B1 | GitHub social preview: upload `fictura_logo_v2.jpg` in repo Settings | Arsh, or me in the browser after Arsh signs in | repo page |
| B2 | Glama: sign in with GitHub, Claim repo listing (after `glama.json` is on `main`), set Fictura logo | Arsh signs in | glama.ai/mcp/servers/fictura/fictura-mcp |
| B3 | Glama connector: set Fictura thumbnail | Arsh signs in | glama.ai/mcp/connectors/co.fictura/mcp |
| B4 | mcp.so: comment on chatmcp/mcpso#6421 asking to set the icon (hosted PNG URL), add the repo URL, mark OAuth auth, fix tool count | me via `gh`, text approved by Arsh | mcp.so/servers/fictura |
| B5 | MCP Market: email support@mcpmarket.com (or rely on new org avatar) | Arsh sends, I draft | mcpmarket.com/server/fictura |
| B6 | Cursor: publisher application + submit plugin | Arsh signs in | cursor.com/marketplace/<slug> |
| B7 | Claude directory: MCP connector submission (+ optional plugin bundle) | Arsh signs in (paid account) | claude.com/connectors/<slug> |
| B8 | Smithery, PulseMCP: report to Jeff as "not possible right now" with the reason | n/a | n/a |

### Step C. Finish
- Collect every live listing URL in the PR description and a short list for Jeff.
- Comment on FTA-63 and move it only when everything above is done or Jeff agrees the blocked ones can wait.

## Open questions for Arsh
1. **Org move timing:** wait for FTA-64 to move the repo before the Glama claim and submissions, or submit now and update later? My pick: do Step A now, do B4 to B7 now (they use `mcp.fictura.co` and `co.fictura`, not the repo URL), but **wait on the Glama repo claim (B2)** because the move makes a new Glama listing anyway.
2. **Glama maintainers:** just `Arshroop-Saini`, or also `JeffreyEscobar` / `JeffApex` / `Anurag-Apex` (all have write access)?
3. **README one-liner:** OK with the draft above, or use the registry wording ("Fictura: paywalls, onboarding, subscription analytics, A/B tests, attribution and errors for mobile apps.")?
4. **Smithery and PulseMCP:** OK to report them to Jeff as blocked (Smithery closed, PulseMCP paused) instead of finding workarounds?
5. **Paid options:** skip MCP Market $29 "Official" and mcp.so $39? (My pick: skip.)
6. **Claude directory:** which paid Claude account submits, and is the privacy policy URL `https://fictura.co/privacy`? Before submitting I need to confirm every Fictura tool has `title` plus `readOnlyHint`/`destructiveHint` (server code is in another repo; if any are missing, that is a separate fix).
7. **New org avatar:** can FTA-64 set the new org avatar to `fictura_logo.jpg`? That alone fixes the Glama repo and MCP Market icons.
