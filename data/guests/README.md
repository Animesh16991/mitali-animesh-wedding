# 👥 Guest Lists & Travel Triage (`data/guests/`)

The old 60-person US guest list has been cleared. Guest lists and travel logistics are now managed dynamically inside the **👥 Guests & Travel** tab of the Wedding Planner App (`index.html`) and automatically synced with online RSVPs from the Smart Video Invite (`data/invites/save-the-date/index.html`).

## How Guest Triage Works
1. **Side × Relation Group:**
   - `🤵 Groom Side` vs `👰 Bride Side`
   - `👨‍👩‍👧‍👦 Family / Relative` vs `🎉 Friends / Colleagues`
2. **Separate Event Attendance Flags:**
   - `🏰 Jabalpur Wedding (Jan 22–24, 2027 at Vijan Mahal)`: `Yes` / `No`
   - `🥂 Faridabad Reception (Mon Jan 25, 2027, 7–11 PM at Om Sweets Sector 16)`: `Yes` / `No`
3. **Jabalpur Transport & Airport Cab Follow-Up Pipeline:**
   - **🚆 Groom Family Train (Thu Jan 21 Eve):** Departs Faridabad Thu Jan 21 evening, arrives Jabalpur Fri Jan 22 at 7:00 AM.
   - **✈️ Flight (Own Plane to JLR) / 🚆 Own Train:** Tracks whether tickets are `⏳ Follow-up Needed` or `🎟️ Ticket Booked` (with Flight/Train No. & Arrival Time) so Airport/Station Cabs to Vijan Mahal can be assigned.
   - **💬 1-Click WhatsApp Follow-Up:** Sends a tailored WhatsApp message to any guest asking for their ticket details or confirming their Train Coach, Airport Cab, Vijan Mahal Room, and Guest App Portal link (`?role=viewer`).
