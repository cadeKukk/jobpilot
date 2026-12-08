# JobPilot Autofill — Chrome extension

Autofills job application forms (Greenhouse, Lever, Workday, Ashby, and
more) with your JobPilot profile: name, email, phone, LinkedIn, GitHub,
portfolio, location, desired role, and a summary blurb pulled from your
master resume.

<p>
  <img src="../docs/screenshots/extension-autofill.png" alt="A sample job application form after autofill: first and last name, email, phone, LinkedIn, website, location and cover letter filled and outlined in green, the résumé upload and 'How did you hear about this job?' left empty, with a 'JobPilot filled 8 fields.' toast above the green Autofill with JobPilot button" width="620">
  <img src="../docs/screenshots/extension-popup.png" alt="The extension popup: synced profile card, '8 fillable fields detected on this page', Autofill this page, Save this job to JobPilot and Re-sync profile buttons" width="230">
</p>

*Rendered in headless Chrome from this folder's own `content.js`,
`popup.html`, `popup.css` and `popup.js`, with the `chrome.*` APIs stubbed
and a demo profile ("Alex Rivera" is not a real person), on a sample form
made for the picture rather than a real ATS page. The file input and the
"how did you hear" question stay empty: neither matches a profile field.*

## Install (developer mode)

1. Start the JobPilot app (`npm run dev`) — no sign-in needed, it's a
   single-user app.
2. Open `chrome://extensions`, enable **Developer mode** (top right).
3. Click **Load unpacked** and select this `extension/` folder.
4. Pin "JobPilot Autofill" and click it — your profile syncs automatically
   from the running app.

## How it works

- **Popup** — shows your synced profile, how many fillable fields were
  detected on the current page, and an **Autofill this page** button that
  works on any site.
- **Floating button** — on known ATS job application pages, a green
  "Autofill with JobPilot" button appears in the corner once at least three
  fillable fields are detected; one click fills every empty matching field.
- **Field matching** — labels, names, placeholders, and autocomplete
  attributes are matched against rules for each profile field. Values are
  set with React-compatible events, existing answers are never
  overwritten, and filled fields flash green.
- **Profile source** — `GET /api/extension/profile` in the app returns
  the owner's contact details (phone/LinkedIn/GitHub/website are extracted
  from the master resume; location and desired role come from the Profile
  page). The app is single-user with no login, so there is no session to
  sign in to.
- **Save this job** — the popup's **Save this job to JobPilot** button
  reads the posting off the current page (JSON-LD `JobPosting` structured
  data first — most ATS pages embed it — falling back to meta tags,
  headings, and visible text) and `POST`s it to `/api/extension/capture`.
  The job lands in the JOBS feed (source "extension", deduped by URL)
  with the full analyze → apply → tailor flow available.
- **Tailored handoff** — clicking **APPLY WITH TAILORED RÉSUMÉ** in a
  tailoring workspace snapshots the current drafts, marks that application
  as the active handoff, and opens the apply page. For the next 12 hours,
  autofill uses those exact documents: cover-letter boxes get the tailored
  cover letter, "paste your résumé" boxes get the tailored résumé, the
  floating button reads "Autofill — tailored for {company}", and the popup
  shows which job is armed. The background worker fetches the handoff from
  `GET /api/extension/active` (content scripts can't reach localhost).

Resume file uploads can't be automated by extensions — use **PRINT / PDF**
in the workspace to save the tailored resume and attach it manually.

## Message flow

How the app, the popup, the background worker and the content script talk
to each other in the three flows above: syncing the profile, a tailored
handoff from the workspace, and saving a job.

```mermaid
sequenceDiagram
  participant W as Tailoring workspace<br/>(app page)
  participant S as JobPilot app<br/>(Next.js + Postgres)
  participant P as Popup
  participant B as Background worker
  participant C as content.js<br/>(apply page)

  Note over S,P: Profile sync: first popup open, or Re-sync profile
  P->>S: GET /api/extension/profile
  S-->>P: name, email, phone, links,<br/>location, desired role, summary
  P->>P: save to chrome.storage.local

  Note over W,C: APPLY WITH TAILORED RÉSUMÉ
  W->>C: window.open(job URL)
  W->>S: handoffToExtension(drafts)
  S->>S: save edited drafts as new versions,<br/>set activeApplicationId + activeHandoffAt
  C->>C: scan the page, show the floating<br/>button once 3+ fields match
  C->>B: GET_ACTIVE (for the button label,<br/>and again on click)
  B->>S: GET /api/extension/active
  S-->>B: latest tailored résumé + cover letter,<br/>or null after 12 hours
  B-->>C: active handoff
  C->>C: on click: fill empty fields from the stored<br/>profile, tailored text in cover letter<br/>and résumé boxes

  Note over S,C: Save this job to JobPilot
  P->>C: EXTRACT_JOB
  C-->>P: title, company, description, URL<br/>(JSON-LD first, then meta tags)
  P->>S: POST /api/extension/capture
  S-->>P: jobId (deduped by URL)
```

The popup's **Autofill this page** button skips the background worker: it
fetches `/api/extension/active` itself, merges the tailored text into the
stored profile and sends the content script a `FILL` message. On pages
outside the known ATS list, the popup injects `content.js` the first time
it needs it.

## Pointing at production

Update `APP_URL` in `popup.js` and `background.js`, and the
`host_permissions` entry in `manifest.json`, to your deployed app URL.
