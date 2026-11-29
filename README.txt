# Rasm-e-Hina invitation website

## Run locally
Open `index.html` in a browser, or run a local static server from this folder.

## Deploy to Vercel
1. Create a new GitHub repository and upload `index.html` and `vercel.json`.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Keep the framework preset as **Other** and deploy.
4. Share the resulting Vercel URL with guests.

## Personalization
All event wording and styling are in `index.html`.
The YouTube track is embedded using video ID `XZdpT4hh-C4` (set as `VIDEO_ID` near the bottom of `index.html`). The song starts automatically when the guest taps "Tap to open invitation"; if a browser blocks it, the next touch or the "Play Mehndi song" button starts it. "Save the date" opens Google Calendar with the event details (edit the `CAL` block in `index.html` to change them).
