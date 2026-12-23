# 🪷 Saat Phere — Mitali & Animesh Wedding Planner Manager & Smart Video Invite (2027 · India)

Welcome to **Saat Phere**, the complete digital wedding ecosystem for **Mitali Selot** (from Jabalpur, Madhya Pradesh) & **Animesh Jindal** (from Faridabad, Haryana).

> **Meet the `"saathphere"` Agent:** Whenever you open a new session in Antigravity, you can invoke the **`saathphere`** skill/agent directly — it has full context of this repository, your venues, schedule, budget structure, Supabase backend, and dynamic planner architecture.

---

## 🇮🇳 1. Core Wedding Context (Updated from USA → India)

- **Bride:** Mitali Selot (Hometown: Jabalpur, Madhya Pradesh)
- **Groom:** Animesh Jindal (Hometown: Faridabad, Haryana)
- **Our Story ("Met in the USA 🇺🇸 → Shaadi in India 🇮🇳"):**
  - **2023–2024:** Animesh moved to Cincinnati ('23) and Mitali moved to Dallas ('24) in the USA, where their paths crossed.
  - **2025–2026:** Fell in love across Seattle (Marina & Space Needle boardwalk) and Chicago.
  - **January 22–25, 2027:** Returning home to India for their Royal Hindu Wedding in **Jabalpur, MP** and Homecoming Reception in **Faridabad, Haryana**.

---

## 🏰 2. Venues & Celebration Timeline (Jan 21 – Jan 25, 2027)

### Main Wedding & Stay Venue (Jan 22–24, 2027)
- **Vijan Mahal, Jabalpur**
  - **Address:** Mandla–Jabalpur Road (NH30), Tilhari, Jabalpur, Madhya Pradesh 482020
  - **Accommodation:** All out-of-town wedding guests stay at Vijan Mahal.

### Reception Venue (Mon Jan 25, 2027)
- **Om Sweets & Snacks (Banquet Hall), Sector 16, Faridabad** *(Probable — editable anytime in the app)*
  - **Address:** SCO 93 & 94, HUDA Market, Sector 16, Faridabad, Haryana 121002

### Schedule of Events
| Date | Time | Event | Venue |
| :--- | :--- | :--- | :--- |
| **Thu Jan 21, 2027** | Evening → Fri 7:00 AM | 🚆 **Groom Side Family Overnight Train** (Faridabad → Jabalpur); Friends fly into Jabalpur Airport (`JLR`) | Train / Flight → Vijan Mahal |
| **Fri Jan 22, 2027** | 11:00 AM / 12:00 PM | 🌿 **Welcome Party & Mehndi** | Vijan Mahal, Jabalpur |
| **Fri Jan 22, 2027** | 7:00 PM onwards | 💃 **Sangeet & Engagement** | Vijan Mahal, Jabalpur |
| **Sat Jan 23, 2027** | 11:00 AM / 12:00 PM | 🟡 **Haldi Party** | Vijan Mahal, Jabalpur |
| **Sat Jan 23, 2027** | 6:00 PM onwards | 🐎 **Baraat & Shaadi** | Vijan Mahal, Jabalpur |
| **Sun Jan 24, 2027** | 5:00 AM – 7:00 AM | 🔥 **Saat Pheras** | Vijan Mahal, Jabalpur |
| **Mon Jan 25, 2027** | 7:00 PM – 11:00 PM | 🥂 **Reception in Faridabad** | Om Sweets Banquet, Sector 16, Faridabad |

---

## 📱 3. End-to-End App Architecture (100% Free · Netlify + Supabase)

**Live URLs (Option C unified — one Netlify project, two paths):**
| URL | Serves |
| :--- | :--- |
| **`https://mitali-animesh-wedding.netlify.app/`** | 💌 Smart Video Invite + branching RSVP |
| **`https://mitali-animesh-wedding.netlify.app/planner/`** | 🌸 Dynamic Wedding Planner Manager |

Netlify project: `mitali-animesh-wedding` (team "Animesh Jindal's team", Public). Supabase project: `mihauijfzmvasqwhmdmm.supabase.co`. Full deploy playbook, Sync Rule, and Supabase schema in **`data/invites/save-the-date/deployment.md`**.

### A. Video Invitation & Smart Branching RSVP (`data/invites/save-the-date/index.html` & `deploy/index.html`)
1. **Page 1 — Animated "Met in the USA 🇺🇸 → Shaadi in India 🇮🇳" Avatar Story Video:**
   - Uses couple photos (`marina-hero.jpeg`, `together-02.jpeg`), illustrated Seattle boardwalk avatar (`cover-boardwalk-cropped.jpeg`), and animated Indian bridal lehenga & groom sherwani SVG avatar (`character-couple.svg`) across 4 auto-playing chapters:
     - *Chapter 1:* Cincinnati '23 & Dallas '24 — Meeting in the USA
     - *Chapter 2:* Seattle Marina & Chicago '25–'26 — Falling in Love in the USA
     - *Chapter 3:* Jan 22–24, 2027 — Flying Home to Vijan Mahal, Jabalpur
     - *Chapter 4:* Jan 25, 2027 — Grand Reception in Faridabad
   - Also includes a toggle bar to switch to `🎬 Video (.mp4)` (`invite-video.mp4`) or `🖼️ Portrait`.
2. **Page 2 — Vijan Mahal & 6-Event Schedule Preview**
3. **Page 3 — Smart Branching RSVP with Separate Jabalpur & Faridabad Reception Inputs:**
   - **Step 1:** Side (`🤵 Groom Side` vs `👰 Bride Side`)
   - **Step 2:** Relation (`👨‍👩‍👧‍👦 Family / Relative` vs `🎉 Friend / Colleague`)
   - **Step 3A (Event 1):** **Jabalpur Wedding Attendance (Jan 22–24 at Vijan Mahal)** (`✅ Yes` / `❌ No`). If `Yes`, auto-branches transport (`🚆 Groom Family Train Thu Jan 21`, `✈️ Flight to JLR`, `🚆/🚗 Own Train/Car`, `🏠 Local Jabalpur`) and asks Flight/Own-Train guests whether tickets are booked or if they need a **Ticket Follow-up for Airport/Station Cab pickup**.
   - **Step 3B (Event 2 — Separate Input):** **Faridabad Reception Attendance (Mon Jan 25, 7–11 PM)** (`🥂 Yes, Attending Reception` / `❌ Not Attending Reception`).
4. **Page 5 — Post-RSVP Instant Transfer to Guest App Portal:**
   - Unlocks a direct 1-click button → `./planner/?role=viewer&guest=FirstName` (same Netlify project, `/planner/` subpath — logs the guest straight into the Guest Portal without typing a passcode).

### B. Dynamic Wedding Planner Manager (`index.html`, `js/app.js`, `css/theme.css` & `planner-deploy/`)
- **100% Dynamic (No Hardcoded Lock-in):** Every single section can be edited, added, or reset in-app via designated input drawers + `⚙️ Setup`, `☁️ Push Cloud`, `🔄 Pull Cloud`, and JSON Backup/Restore.
- **Role Passcodes:**
  - **Guest (Viewer):** `saatphere2027` (or auto-unlocked via `?role=viewer`)
  - **Couple (Owner — Animesh & Mitali):** `mitali2027`
  - **Budget (2nd Lock for Owner):** `paisa2027`
- **Owner Modules:**
  - **👥 Guests, Travel & Airport Cab Manager:** 9 live stat cards (including separate **🏨 Vijan Mahal Stay Heads** and **🥂 Faridabad Reception Heads**), 1-click segment filter pills (`Groom·Family`, `Groom·Friends`, `Bride·Family`, `Bride·Friends`, `Train Thu Jan 21`, `Flights`, `Needs Ticket Follow-Up`, `Airport Cab Queue`, `Faridabad Reception`), per-row `🏰 JBP: Yes/No` and `🥂 Reception: Yes/No` toggles, inline Coach/Flight, Cab, and Room fields, and 1-click tailored **💬 WhatsApp** button.
  - **💰 Groom Side Budget & 3-Way Return Gifts Calculator (INR ₹):**
    - Active categories: (1) Groom Wedding Shopping, (2) Tickets to Train & Planes, (3) Reception Venue & Catering Cost, and Return Gifts in 3 ways: (4) Mithai Boxes, (5) Lifafa, (6) Home Good Gifts (`Qty × ₹ Unit Cost` calculators).
    - Empty ₹0 Placeholders: (7) Wedding Venue (Vijan Mahal), (8) Accommodation (Vijan Mahal), (9) Wedding Catering (Vijan Mahal).
  - **🏛️ Venues Manager, 🎊 Events Manager, 🏨 Vijan Mahal Room Manager, 🤝 Vendor Recommendations Tracker, 📋 Tasks Manager, 📣 Comms & QR Code Generator.**
