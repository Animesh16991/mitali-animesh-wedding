# 🎨 Design & Flow Spec — Save the Date & Smart Video Invite

- **Theme Palette:** Modern Royal Hindu Wedding — Sindoor Crimson (`#6B132B`), Marigold Saffron (`#E88D14`), Haldi Gold (`#F4B41A`), Palace Gold (`#D4A359`), and Warm Ivory (`#FDFBF5`).
- **Cover Media Modes (Page 1):**
  1. `✨ USA → India Avatar Story` (4-chapter animated story player featuring the couple's Seattle Marina photos, Ghibli boardwalk avatar, and animated Indian bridal/groom SVG avatar)
  2. `🎬 Video (.mp4)` (`invite-video.mp4`)
  3. `🖼️ Portrait` (`cover-boardwalk-cropped.jpeg`)
- **Supabase Integration:** Posts directly to `https://mihauijfzmvasqwhmdmm.supabase.co/rest/v1/rsvps` and serializes rich branching metadata (`group`, `attendingJabalpur`, `attendingReception`, `transportMode`, `ticketStatus`, `flightTrainNo`, `needCab`, `note`) inside `wish_message` prefixed with `[META]`.
