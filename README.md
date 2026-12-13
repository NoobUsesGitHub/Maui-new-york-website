# New York · Maui · Honolulu trip guide

Phone-friendly trip guide for 6–21 Feb 2027 (Tel Aviv → San Francisco → Maui → Honolulu → New York → home).
Live at https://noobusesgithub.github.io/Maui-new-york-website/

It reads everything from the Google Sheet **"New York, Honolulu & Maui schedule"**, so edit the sheet, not this page:

| Sheet tab | Shown as |
|---|---|
| Trip plan | Itinerary (one subway "line" per day; colours = categories) |
| Explanations | "What it is / Practical" inside each stop |
| Book in advance | To book (tick boxes) |
| Packing | Packing (Oz / Ayelet columns, tick boxes) |
| Quests | Quests (points) |

Only confirmed bookings go on **Trip plan**; ideas stay in **Wishlist** and the idea tabs.

## Settings (top of the `<script>` in `index.html`)

- `SHEET_ID` – the sheet. It must be shared as *Anyone with the link → Viewer*.
- `API_KEY` – Google API key, restricted to `noobusesgithub.github.io/*` and the Sheets API.
- `WRITE_URL` – the sheet's Apps Script web app (`…/exec`). Empty = tick boxes are view-only.
- `STOPS` – city and time zone per day. "Now / Next / Expired" use the local time of each day's stop.

Preview any moment with `?at=2027-02-16T14:30` (local time of that day).
Saved data uses the browser keys `nyc-guide-cache-v1` / `nyc-guide-ui-v1`, so it doesn't clash with the Vienna site.
