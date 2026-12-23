# Deployment — Live Stack (Option C unified)

**Current status:** Invite + RSVP + Planner all ship as **one Netlify project** under two paths, writing to and reading from one Supabase project. No runtime secrets beyond the Supabase anon key (safe to ship public).

---

## Live URLs

| URL | Serves |
|---|---|
| **`https://mitali-animesh-wedding.netlify.app/`** | Invite + branching RSVP |
| **`https://mitali-animesh-wedding.netlify.app/planner/`** | Planner App (Owner + Guest views) |

- **Netlify project:** `mitali-animesh-wedding` (team "Animesh Jindal's team", Free plan, signed in as `animeshjindal2@gmail.com`).
- **Visibility:** Public (production + deploy previews). **Do not** re-enable Private — guests need unauthenticated access to the invite.
- The old `animesh-mitali.netlify.app` and `saatphere-am.netlify.app` URLs live in a different Netlify account we do not control. Do not reference them anywhere.

---

## Live architecture

```
Guest opens invite              https://mitali-animesh-wedding.netlify.app/
       ↓
Fills 4-page RSVP flow          (browser)
       ↓
Submit → Supabase REST insert   POST .../rest/v1/rsvps with anon key
       ↓
Postgres row inserted           public.rsvps  (with [META] + JSON in wish_message)
       ↓
Planner Guests tab              https://mitali-animesh-wedding.netlify.app/planner/
                                reads via Pull Cloud, mirrors to localStorage wedding.manager.v3.india
       ↓
Animesh + Mitali see the RSVP   in 👥 Guests, Travel & Airport Cab Manager
```

**Fallback:** failed Supabase POST → mirror to guest's `localStorage.wedding.manager.v3.india` + warn in console; confirmation page still renders. See `handleRsvpContinue()` in `index.html`.

---

## Deploy Sync Rule (hard rule)

Whenever you edit a source file, mirror it in the **same action**:

- **Invite** — `data/invites/save-the-date/index.html` → `data/invites/save-the-date/deploy/index.html`
  *(while copying, swap `../../../assets/` → `./assets/` and `../../../index.html?role=viewer` → `./planner/?role=viewer`)*
- **Planner** — `index.html`, `js/app.js`, `css/theme.css` at repo root → `planner-deploy/` (one-to-one)

Then, before each Netlify upload, re-stage the planner into the invite's deploy folder (see redeploy flow below).

---

## Redeploy flow — end to end

```bash
# 1. Mirror source edits (already done inline per Sync Rule)

# 2. Stage planner into the unified deploy folder
cp -r /c/Users/anime/Desktop/wedding/planner-deploy/* \
      /c/Users/anime/Desktop/wedding/data/invites/save-the-date/deploy/planner/

# 3. Build the zip (bestzip = forward-slash paths; NEVER PowerShell Compress-Archive — broke a deploy once)
cd /c/Users/anime/Desktop/wedding/data/invites/save-the-date/deploy && \
  rm -f ../mitali-animesh-wedding.zip && \
  npx --yes bestzip ../mitali-animesh-wedding.zip *

# 4. Check size: must stay <10 MiB if uploading via Claude-in-Chrome; up to 100 MB if dragging from browser
ls -lh /c/Users/anime/Desktop/wedding/data/invites/save-the-date/mitali-animesh-wedding.zip

# 5. Upload at:
#    https://app.netlify.com/projects/mitali-animesh-wedding/deploys
#    — hidden file input "Choose files for a new version"
#    — confirm "Publish new version" in the dialog (Netlify validates "Website found" first)
```

### Asset slim rules (for the zip-under-10MiB path)

The `deploy/` folder must stay slim enough for the Claude-in-Chrome upload path. Only ship referenced assets:

- **Invite deploy/assets/photos/together/** — only `cover-boardwalk-cropped.jpeg` and `vijan-mahal-illustrated.jpg`.
- **deploy/planner/assets/photos/together/** — only `cover-boardwalk-cropped.jpeg`, `vijan-mahal-hero.png`, `vijan-mahal-lawn.png`, `vijan-mahal-lobby.png`, `om-sweets-faridabad.jpg`.

If a planner tab starts referencing a new asset, add it to this list and re-stage before the next zip.

---

## Supabase

- **Project:** `mihauijfzmvasqwhmdmm` ("Mitali- Animesh - Wedding"), us-west-1. Status must be `ACTIVE_HEALTHY`. Free tier **auto-pauses after 7 days of inactivity** — if DB calls start failing, call `restore_project` (non-destructive, ~2 min) and the stack comes back with URL + anon key unchanged.
- **URL:** `https://mihauijfzmvasqwhmdmm.supabase.co` · anon key embedded at the top of the inline `<script>` in `index.html` (and in `js/app.js`). Safe to ship — publishable key gated by RLS.
- **Tables** (both with anon INSERT + SELECT policies):
  - `public.rsvps` — id, submitted_at, side, rsvp, first_name, last_name, phone, traveling_from_outside, arrival_date, arrival_time, spouse_name, kids_count, wish_message.
  - `public.wishes` — id, created_at, first_name, message, side. **Dual-purpose:** `first_name = '__PLANNER_SYNC_V3__'` rows carry the Push/Pull Cloud snapshot JSON; other rows are public wishes-wall entries.
- **Storage:** `wedding-photos` public bucket, 12 MB per file.
- **Known gotcha (fixed 2026-11-19):** the Storage list API requires `{ prefix: "", ... }` in the POST body. `js/app.js` `fetchPhotos()` passes this. Do not regress.

---

## RSVP flow (page-by-page)

1. **Cover** — portrait · names · dates · "Tap to RSVP".
2. **The Wedding Celebrations** — Vijan Mahal illustration · 6-event grid including Reception highlight · Google Maps deep link.
3. **Your RSVP** — single-page form: name + Side (Animesh's / Mitali's) + Relationship (Family / Friends); Jabalpur Wedding attendance with transport subflow (Family Train Jan 21 Eve / Flight / Own Train-Car / Local) + ticket booking status + airport pickup; **separate** Faridabad Reception attendance; phone + spouse + additional guests + city.
4. **Confirmation** — personalized message branched on event combination + transport mode + ticket status; unlocks **Wedding Guest App** button → `./planner/?role=viewer&guest=FirstName`. If both events declined → **Wishes & Blessings** page instead.
