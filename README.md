# Coach Station

Coaches use this page at the 4 event stations (Pluto Hoop, Code, Build Sprint, Drone Simulator)
to call the next pilot, handle no-shows and record results.

- **Front end:** `index.html` and `assets/`, a static page hosted on GitHub Pages.
- **Back end:** `apps-script/Code.gs`, a Google Apps Script web app that reads and writes a Google Sheet.

```
coach-station/
├── index.html              ← the coach page (GitHub Pages serves this)
├── assets/pluto-drone.png  ← Pluto icon, from the website's favicon
```

The Apps Script back end (`Code.gs`, `appsscript.json`) isn't in this repo. It lives in the
Apps Script project attached to the "Tech Fest 2026 – Coach Station" spreadsheet.

## How data flows

1. Visitors register on the website form (Admin → Forms). Set the form's **Sheet name**, for example `Event Registrations`.
   The backend's existing webhook appends each response to that tab.
2. Every 5 s the coach page asks Apps Script for its station's state. Apps Script pulls new registration rows (at most every 8 s).
   Each new registrant gets a random unique 4-digit **Pilot ID** and joins the queue of every station they selected.
3. The script keeps two tabs in the spreadsheet it is bound to:
   - **Pilots**: one row per pilot, with a result column per station. This is the live sheet; use File → Download → CSV to export it.
   - **Runs**: one row per pilot × station, holding status, result, timestamps and the coach's name.

## Queue rules

- Pilots are served in registration order.
- **Not here → priority**: the next pilot plays now. The missed pilot is called for the turn after, ahead of everyone still waiting.
- If several pilots are missed, they come back in the order they were missed.
- Each action checks that the pilot is still first in line. If another screen changed the line first, nothing is saved and the page refreshes.

## Setup

### 1. Apps Script (back end)

1. Open the spreadsheet that receives the form responses and choose **Extensions → Apps Script**.
   (To keep event data separate, use a new spreadsheet and set `CONFIG.REGISTRATION_SPREADSHEET_ID` to the form spreadsheet's ID.)
2. Paste in `apps-script/Code.gs`. In Project Settings, tick "Show appsscript.json" and paste in `apps-script/appsscript.json`.
3. In `CONFIG`, set `REGISTRATION_SHEET` to the form's sheet name. Check that `COLUMNS` lists the form's field labels.
4. **Project Settings → Script properties:** add `COACH_PIN`, for example a 6-digit number.
   **This is required.** Until it is set, the script refuses every request.
5. Run `setup` once from the editor and approve the permissions. The `Pilots` and `Runs` tabs appear.
6. **Deploy → New deployment → Web app.** Execute as: *Me*. Who has access: *Anyone*. Copy the `/exec` URL.
   Opening that URL in a browser should show `{"ok":true,...,"pinSet":true}`.
7. After changing `Code.gs`, choose **Deploy → Manage deployments → Edit → Version: New version**.
   This keeps the same URL; a brand-new deployment would get a new URL.

### 2. GitHub Pages (front end)

1. In `index.html`, set `const API_URL = 'https://script.google.com/macros/s/…/exec';`.
2. Push `index.html` and `assets/` to the repo.
3. **Repo → Settings → Pages:** deploy from the branch and folder that hold `index.html`.
4. Coaches open the Pages URL, enter the PIN once, and pick their station.

## Security

The `/exec` URL is visible in the public page's source, so the PIN is the only lock on the data.
- Use a PIN that's hard to guess, and share it only with coaches.
- Change `COACH_PIN` after the event. Devices that saved the old PIN will be asked again.
- The repo contains no registration data; all data stays in the Google Sheet.

## Form requirements

- **Activities** must be a *Checkboxes* field with the options `Pluto Hoop`, `Code`, `Build Sprint`, `Drone Simulator`.
- The form builder has no conditional fields. For College/School, Organisation and Other details, either:
  - add three optional fields (the first one filled in is used as the affiliation), or
  - add one optional field labelled "College / School / Organisation".

## Preview without Google

Leave `API_URL` empty and open `index.html` in a browser. It runs on demo data and shows a "Demo data" tag.

## Not built yet

- **Showing the Pilot ID to the visitor.** The ID is assigned when Apps Script pulls the row, after the form has already shown its static success message.
- Certificates and WhatsApp messages: the spec mentions them but does not define them yet.
