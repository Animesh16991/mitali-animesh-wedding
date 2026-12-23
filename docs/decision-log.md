# 📜 Decision Log — Saat Phere (Mitali & Animesh · 2027)

Chronological log of major wedding planning & application architecture decisions.

---

## 2026-11-18 — Full Pivot from USA (Seattle) to India (Jabalpur & Faridabad) + Dynamic Manager & Avatar Story

### 1. Wedding & Reception Locations Moved to India
- **Old Plan (Removed):** Trillium Nursery Farm, Deming/Seattle, WA, USA. All legacy US venue files, pricing PDFs, Karisa vendor sheets, and the old 60-person US guest CSV have been removed.
- **New Main Wedding & Stay Venue (Jan 22–24, 2027):** **Vijan Mahal, Jabalpur, Madhya Pradesh** (Mandla–Jabalpur Road, NH30, Tilhari, Jabalpur 482020) — Mitali's hometown. All out-of-town guests stay at Vijan Mahal.
- **New Reception Venue (Mon Jan 25, 2027 · 7:00 PM – 11:00 PM):** **Faridabad, Haryana** — Animesh's hometown. Most probably **Om Sweets & Snacks (Banquet Hall), Sector 16, Faridabad** (SCO 93 & 94, HUDA Market).

### 2. Travel & 6-Function Schedule
- **Thu Jan 21, 2027 (Evening) → Fri Jan 22 (7:00 AM):** Groom's side family travels together by overnight train from Faridabad to Jabalpur. Friends fly into Jabalpur Airport (`JLR`) on their own.
- **Fri Jan 22, 2027 · 11:00 AM / 12:00 PM:** Welcome Party & Mehndi (Vijan Mahal, Jabalpur)
- **Fri Jan 22, 2027 · 7:00 PM onwards:** Sangeet & Engagement (Vijan Mahal, Jabalpur)
- **Sat Jan 23, 2027 · 11:00 AM / 12:00 PM:** Haldi Party (Vijan Mahal, Jabalpur)
- **Sat Jan 23, 2027 · 6:00 PM onwards:** Baraat & Shaadi (Vijan Mahal, Jabalpur)
- **Sun Jan 24, 2027 · 5:00 AM – 7:00 AM:** Saat Pheras (Vijan Mahal, Jabalpur)
- **Mon Jan 25, 2027 · 7:00 PM – 11:00 PM:** Reception in Faridabad (Om Sweets Banquet, Sector 16 — probable)

### 3. Groom-Side Budget Structure (INR ₹)
- **Active Budget Categories:**
  1. Groom Wedding Shopping
  2. Tickets to Train & Planes (Faridabad ↔ Jabalpur)
  3. Reception Venue & Catering Cost (Faridabad, Jan 25)
  4. Return Gifts — Way 1: Mithai Boxes (with live `Boxes × ₹/Box` calculator)
  5. Return Gifts — Way 2: Lifafa / Shagun Envelopes (with live `Envelopes × ₹/Lifafa` calculator)
  6. Return Gifts — Way 3: Home Good Gifts (with live `Gifts × ₹/Unit` calculator)
- **Empty Placeholders (`₹0`):**
  7. Wedding Venue Cost (Vijan Mahal — placeholder)
  8. Accommodation Cost (Vijan Mahal — placeholder)
  9. Wedding Catering Cost (Vijan Mahal — placeholder)

### 4. Invite Story Video & Smart RSVP Pipeline
- **Animated "Met in the USA 🇺🇸 → Shaadi in India 🇮🇳" Avatar Story Video:** Built right into Page 1 of `data/invites/save-the-date/index.html` (and `deploy/index.html`) using the couple's Seattle Marina photos (`marina-hero.jpeg`, `together-02.jpeg`), their illustrated Ghibli boardwalk avatar (`cover-boardwalk-cropped.jpeg`), and their Indian bridal lehenga & groom sherwani SVG avatar (`character-couple.svg`), alongside the `.mp4` Video Invite and Portrait card toggles.
- **Separate Jabalpur & Faridabad Reception RSVP Inputs:** Guests RSVP separately for:
  - **Event 1:** Jabalpur Wedding (Jan 22–24, 2027 at Vijan Mahal) + Smart Transport & Airport Cab Follow-up Triage.
  - **Event 2:** Faridabad Reception (Mon Jan 25, 2027, 7–11 PM at Om Sweets Sector 16).
- **Post-RSVP Transfer to Guest App:** Submitting the RSVP unlocks a 1-click button (`?role=viewer&guest=Name`) that opens the Guest App Portal directly.

### 5. Custom `"saathphere"` Agent / Skill
- Created the persistent `saathphere` agent skill & workspace rules so future sessions immediately know the entire India wedding context.
