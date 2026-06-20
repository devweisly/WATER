# Update Summary — Tenth Iteration

## Login polish
- **Input icons now clearly visible** — username/password icons darkened to
  #5B6B82 (was too faint on white inputs); input text is now weight-500.
- **"Welcome back" pill removed** — it implied you were already logged in.
  The card now just shows the logo, "Water Monitoring System", and a
  "Sign in to access your dashboard" sub-line.
- Confirmed all user-facing "Live" / "real-time" wording is gone (sidebar
  sub-line is "Consumption dashboard"; camera modal says "Camera Stream").

## Reports
- The Daily / Monthly / Yearly report types are already mutually exclusive:
  Daily shows ONLY a date picker, Monthly shows ONLY a month picker, Yearly
  shows ONLY a year dropdown. The sidebar "Reports → Daily/Monthly/Yearly"
  are just shortcuts that open the page pre-set to that type.

## Submeter editing (NEW)
- New **"Edit current submeter"** button (admin only) under the submeter list.
- Edit modal lets admins change the **name/code, location, and baseline**,
  with validation and a **Delete** option (kept readings, can't delete the
  last submeter).
- Backend: the PUT /api/devices/submeters/<id> endpoint now updates code
  (unique-checked), location (on the paired device), and baseline; a new
  DELETE endpoint removes a submeter.

## Meter ring — shows the ESP capture, no timestamp on the image
- The captured image fills the ring and **stays until the next capture**
  replaces it.
- The **on-image "Captured HH:MM" timestamp overlay was removed** so the photo
  is unobstructed (the next-capture time still shows in the heading above the
  ring).
- Fixed the ring to use the real submeter id (was hardcoded A=1/B=2); switching
  submeters now refreshes the ring to that submeter's latest capture.

## Email for password reset (already built — confirmed)
- Resend AND Brevo are both wired in (HTTPS API on port 443, which Railway
  allows; SMTP is blocked there). Set the env vars for whichever you use.

## ESP firmware (cleaned for shipping)
- watermeter_esp32.ino already uses the correct push model: capture every
  8 hours → POST JPEG to /api/esp32/image-upload with X-Api-Key +
  X-Submeter-ID → server runs OpenAI OCR → validated + stored.
- Hardcoded WiFi/keys replaced with clear placeholders to fill in.

## NEW: DEPLOYMENT.md
- Full step-by-step Railway + PostgreSQL guide.
- **Complete list of all environment variables** with what each does and
  where to get the values (DATABASE_URL, SECRET_KEY, ESP32_UPLOAD_KEY,
  OPENAI_API_KEY, OCR_MODEL, RESEND_* / BREVO_*).
- ESP32 flashing steps and the capture-flow explanation.

## Files changed
- `static/css/hydratrack.css`         — visible input icons
- `static/js/hydratrack.js`           — edit/delete submeter, ring uses real
                                         submeter id, no timestamp overlay
- `templates/components/sidebar.html` — Edit Submeter button + modal
- `templates/components/dash_main.html`— removed on-image timestamp overlay
- `routes/devices.py`                 — full submeter PUT + DELETE
- `watermeter_esp32.ino`              — placeholder creds
- `DEPLOYMENT.md`                     — NEW deployment + env-var guide
- `templates/components/index.html`   — cache-bust v=20260618b
