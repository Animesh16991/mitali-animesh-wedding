# 🎬 Smart Video Invite + Branching RSVP (`data/invites/save-the-date/`)

The mobile-first invitation and RSVP experience for **Mitali Selot & Animesh Jindal** · Jan 22–25, 2027 · **Vijan Mahal, Jabalpur** (Jan 22–24) + **Reception in Faridabad** (Mon Jan 25).

## Files in this folder

| Path | Purpose |
|---|---|
| **`index.html`** | Live source for the invite + RSVP. Edit this. |
| **`deploy/index.html`** | Netlify-facing self-contained mirror of `index.html` with local asset paths. **Re-generate via the Deploy Sync Rule — see `deployment.md`.** |
| `deploy/assets/photos/together/` | Local assets served alongside `deploy/index.html` (self-contained for Netlify Drop). |
| **`deployment.md`** | Live stack — Netlify sites, Supabase schema, deploy commands, sync rule, open items. |
| **`design.md`** | Design decisions for the current invite (crimson + gold + ivory refined stationery). |
| `mockups/` | Remaining design-exploration helpers — `ganesha-compare.html`, `name-styles.html`. |
| `references/` | Reference images/inspo. |

## Current design

- **Universal 420px refined stationery card layout** — identical on iOS / Android / desktop.
- **Palette:** crimson (`#641428`) + gold (`#C29B48`) + ivory (`#FAF7F0`). Great Vibes cursive for names, Cormorant Garamond for body, Montserrat for buttons.
- **4-page flow:**
  1. **Cover** — eyebrow "Shree Ganeshaya Namah" · standing portrait (`cover-boardwalk-cropped.jpeg`) · names in cursive · dates · "Tap to RSVP" gold CTA.
  2. **The Wedding Celebrations** — Vijan Mahal illustration (`vijan-mahal-illustrated.jpg`) · venue card with Maps deep link · **2-column grid of 6 events** (Welcome & Mehndi, Sangeet & Ring Ceremony, Haldi, Baraat & Wedding, Saat Pheras, Reception highlight).
  3. **Your RSVP** — single-page form:
     - First / Last name
     - **Joining From** (Animesh's Side / Mitali's Side) + **Relationship** (Family / Friends)
     - **Jabalpur Wedding** (Joyfully Attending / Unable) with transport subflow → Family Train (Jan 21 Eve) · Flight · Own Train/Car · Local Jabalpur → ticket booking status → airport/station pickup request
     - **Separate** Faridabad Reception attendance
     - Phone + Spouse + Additional guests + City of travel
  4. **Confirmation** — personalized message branched on event combination + transport mode + ticket status; unlocks **Wedding Guest App** button → `https://saatphere-am.netlify.app/?role=viewer&guest=FirstName`. If both events declined → Wishes & Blessings page instead.

## Supabase wiring

The RSVP POSTs to `https://mihauijfzmvasqwhmdmm.supabase.co/rest/v1/rsvps` with the anon key embedded in `index.html`. The `wish_message` field carries `[META]` + JSON for anything beyond the base columns (transport mode, ticket status, pickup need, attendingReception flag, etc.). Failed POST falls back to `localStorage.wedding.manager.v3.india` so the guest's confirmation still renders.

## Deploy — Option C unified

Both the invite and the Planner app ship as ONE Netlify project under two paths:

| URL | Serves |
|---|---|
| `https://mitali-animesh-wedding.netlify.app/` | this invite |
| `https://mitali-animesh-wedding.netlify.app/planner/` | the Planner app |

Full playbook (sync rule, slim rules, zip command, upload steps, Supabase schema, known gotchas) → **`deployment.md`**.

TL;DR per edit:
1. Edit `index.html` (invite source) → re-copy to `deploy/index.html` swapping `../../../assets/` → `./assets/` and `../../../index.html?role=viewer` → `./planner/?role=viewer`.
2. Stage the planner into the unified deploy: `cp -r /c/Users/anime/Desktop/wedding/planner-deploy/* deploy/planner/`.
3. `cd deploy && npx --yes bestzip ../mitali-animesh-wedding.zip *` — must stay under 10 MiB for the Claude-in-Chrome upload path.
4. Upload to `https://app.netlify.com/projects/mitali-animesh-wedding/deploys` → file input "Choose files for a new version" → confirm "Publish new version".

## Archived (US-era)

The pre-decision variants and the 3 A/B/C mockup concepts from the Seattle-era design pass have moved to `../../_archive/us-era/`. See `../../_archive/us-era/README.md` for what's in there and why.
