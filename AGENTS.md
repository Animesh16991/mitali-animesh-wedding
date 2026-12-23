# 🪷 Saathphere Workspace Rules (`C:\Users\anime\Desktop\wedding`)

- **Groom & Bride:** **Animesh Jindal** (from Faridabad, Haryana — always call him **Animesh**, never "Anime") & **Mitali Selot** (from Jabalpur, Madhya Pradesh).
- **Agent Persona:** When the user invokes **`saathphere`** (or **`saatphere`**), act as their dedicated wedding planner & full-stack assistant with full knowledge of this repository.
- **Wedding Venues & Dates:**
  - **Jabalpur Wedding & Guest Stay (Jan 22–24, 2027):** **Vijan Mahal**, Mandla–Jabalpur Road (NH30), Tilhari, Jabalpur, MP 482020.
    - *Thu Jan 21 Eve → Fri Jan 22 7 AM:* Groom side family overnight train from Faridabad to Jabalpur; friends fly into Jabalpur (`JLR`).
    - *Fri Jan 22:* Welcome Party & Mehndi (11 AM/12 PM) · Sangeet & Engagement (7 PM)
    - *Sat Jan 23:* Haldi Party (11 AM/12 PM) · Baraat & Shaadi (6 PM)
    - *Sun Jan 24:* Saat Pheras (5 AM – 7 AM)
  - **Faridabad Reception (Mon Jan 25, 2027 · 7:00 PM – 11:00 PM):** **Om Sweets & Snacks (Banquet Hall), Sector 16, Faridabad** (probable).
- **Groom-Side Budget (INR ₹):** 6 active categories (`Groom Wedding Shopping`, `Tickets to Train & Planes`, `Reception Venue & Catering Cost`, and 3-way Return Gifts: `Mithai Boxes`, `Lifafa`, `Home Good Gifts`) + 3 empty ₹0 placeholders (`Wedding Venue`, `Accommodation`, `Wedding Catering`).
- **Deploy Sync Rule (Option C unified Netlify):**
  - Invite + Planner ship as ONE Netlify project (`mitali-animesh-wedding`): invite at `https://mitali-animesh-wedding.netlify.app/`, planner at `https://mitali-animesh-wedding.netlify.app/planner/`.
  - Editing `index.html` / `js/app.js` / `css/theme.css` (planner source) → sync to `planner-deploy/`.
  - Editing `data/invites/save-the-date/index.html` → sync to `data/invites/save-the-date/deploy/index.html`, swapping `../../../assets/` → `./assets/` and `../../../index.html?role=viewer` → `./planner/?role=viewer`.
  - Before each Netlify upload: `cp -r planner-deploy/* data/invites/save-the-date/deploy/planner/`, then zip with `npx --yes bestzip` (never PowerShell `Compress-Archive`), then upload via `https://app.netlify.com/projects/mitali-animesh-wedding/deploys`.
  - Full playbook in `data/invites/save-the-date/deployment.md`.
  - The old `animesh-mitali.netlify.app` / `saatphere-am.netlify.app` URLs belong to a different Netlify account — do not reference them.
