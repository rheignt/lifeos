# LifeOS

A local-first personal operating system for time and money. Built as a static single-page web app with vanilla HTML, CSS and JavaScript. Uses PHP (Philippine peso) and the Asia/Manila time zone. The core app requires no account, API key, build process or backend. Optional AI uses an authenticated Cloudflare Worker.

## Features

- Overview, daily/weekly/monthly/yearly analytics, time and finance goals, and rule-based insights (Upside, Downside, Next Steps).
- Inflow/outflow logging, needs/wants, fixed and variable expense categories, payment methods, customizable recurring bills and savings funds.
- Google Calendar ICS import, automatic completion, calendar/label/color mapping, title/description rules and manual corrections.
- Local browser persistence, JSON backup/restore, and optional local font loading.

## Run locally

Open `index.html` in a modern browser. For reliable storage use a stable HTTP origin (e.g. `python -m http.server 8000` and visit `http://localhost:8000/`). Browser behavior for `file://` local storage varies. First-time visitors start with an empty workspace; optional sample data is in Settings. No real records are included in the repository.

## Deploy to GitHub Pages

1. Create a GitHub repository, e.g. `lifeos`.
2. Upload the contents of this ZIP directly to the repository root (`index.html`, `README.md`, `LICENSE`, `PRIVACY.md`, `.gitignore`, `.nojekyll`).
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/(root)`, then save.
5. Open the published URL once GitHub Pages reports deployment. Bookmark that URL and use the same browser profile to retain your data.

No build tools or GitHub Actions workflow are required. Do not commit calendar exports, JSON backups, receipts, private spreadsheets, API keys or proprietary font files. `.gitignore` is an extra safeguard for Git CLI users, not a substitute for reviewing uploads made through the web interface.

## Typography

The UI uses Inter and Awesome Serif. The CSS checks installed fonts by their full/PostScript names, then looks for `fonts/AwesomeSerif-Regular.otf` and `fonts/AwesomeSerif-BoldRegular.otf`. On macOS, install your existing licensed regular and bold files using Font Book and reopen the site; the CSS can load them locally without uploading files to the public repository. The Awesome Serif font is not distributed with the repository. In **Settings → Typography**, select your own licensed `AwesomeSerif-Regular.otf` or `Awesome Serif VAR-VF.ttf` and optionally `Awesome Serif Italic VAR-VF.ttf`, then choose **Apply & save fonts locally**. The font will load in this browser and be remembered locally. If not provided, headings fall back to Georgia. Inter can be loaded from Google Fonts (default) or from a locally selected Inter file. Disable the Google Fonts request in Data & privacy if desired. Only publish font assets if your license explicitly allows web redistribution.

## Google Calendar API (v0.4)

The deployed LifeOS instance at `https://rheignt.github.io/lifeos/` is configured with its public Google OAuth web client ID. No client secret, refresh token or AI API key is included. The app requests only `calendar.readonly` with Google Identity Services. A different deployment needs its own authorized JavaScript origin and OAuth client ID (edit `GOOGLE_CLIENT_ID` and the origin check in `googleConnect`).

1. In Time, open Google Calendar sync and click Connect Google Calendar. The first click may load Google Identity Services; click again when ready.
2. Sign in with the Google account holding your calendar (UP Mail for the project owner). Grant read-only access. The account must be an authorized test user while OAuth is in Testing, and its Workspace administrator must permit access.
3. Choose calendars and click Save & sync. Timed events from January 2022 through one year ahead are fetched, including recurring instances. All-day events are excluded. Event IDs and calendar IDs identify API records; matching ICS records are reconciled by UID and exact start where possible. Unmatched historical ICS records remain; review them for duplicates.
4. Use Calendar category rules to map actual event colors or calendar names. Google Calendar color IDs do not necessarily include your custom display labels. Saved category and status overrides survive refreshes.
5. Sync now refreshes selected calendars, including deleted events in the covered period. Automatic refresh runs every five minutes while the tab is visible and the access token is valid. Tokens are held in memory only; reconnect after reloading or expiry. Disconnect revokes the current token and retains local records. Unselected calendars' existing records remain locally. No background synchronization while closed.

## Calendar workflow

1. In Google Calendar, open Settings → Import & export → Export. Extract the downloaded ZIP if needed.
2. Open LifeOS → Time → Import .ics. Select the calendar files. Imported timed entries are assumed completed, including future entries. This is a deliberate user preference, not proof of actual activity. You can override individual statuses.
3. If a color/calendar/label is available in the file, use **Calendar category rules** to map it to a LifeOS category. Quiz/Test, Internship and academic label variants are recognized; broad non-academic labels use title/description context. Exact-title corrections take priority. Google exports may omit colors or labels; unavailable metadata cannot be inferred reliably. No AI is involved.
4. Re-export and reimport to refresh records. Keep the same filenames to identify the same calendar source. Matching event UIDs (and occurrence IDs) are updated; manual category and status overrides are retained. If importing a complete snapshot, leave replacement enabled to remove records missing from that same calendar file. Cleanup is conservatively skipped when a file has unsupported or skipped events; partial exports should have replacement disabled. Old v0.2 imports may require a fresh backup/reset/reimport if missing old source metadata prevents a clean refresh.

ICS exports are snapshots, not live synchronization. The parser supports timed entries, common daily/weekly/monthly/yearly recurrence rules, explicit occurrence exceptions, EXDATE and RDATE. Recurrence expansion covers 2022 through one year ahead, and is limited to Manila/UTC and selected fixed-offset time zones; complex recurrence patterns and all-day events are skipped. Calendar import does not verify attendance. Overlapping time is deduplicated in overall hour totals; category totals may overlap.

## Privacy and backup

See [PRIVACY.md](PRIVACY.md). Personal records are automatically saved in localStorage for the current browser profile and origin. Other site visitors cannot retrieve those records through LifeOS. Local storage is not encrypted by the app, and anyone with access to your browser profile or malicious same-origin scripts may be able to read it. No account or cross-device sync is included. Export a JSON backup in Settings before changing browser/device/website or clearing storage. Backups contain private data and must not be uploaded publicly.

## Upgrading from earlier versions

Export a JSON backup from v0.2 and restore it in v0.4 if using a different origin or browser. Same-origin records normally carry over. Existing imported Scheduled entries are migrated to Completed unless a recorded override exists. Reimport the calendar for the new metadata and classification rules. Font choices are device-local and not included in JSON backups.

## Optional AI (v0.7)

On the published site, go to Settings → LifeOS AI → Unlock AI. Enter your private `LIFEOS_ACCESS_TOKEN` configured in the Worker (not the Groq API key). Unlock runs a fictional expense classification as a connection test. The token is held in memory only; re-enter it after a reload. Lock AI to discard the token and current review. Never share or commit either secret.

- Insights → Generate AI review sends only selected-period aggregate statistics. Reports are temporary and do not replace deterministic totals.
- Time → Smart calendar classification sends titles and label/color metadata in batches of 25, automatically applies validated categories, and preserves manual corrections. Use the optional automatic classification setting if desired.
- Outflow → choose receipt image → Scan receipt with AI → Use extracted details. Review the amount, date, merchant, and line items. One receipt is one expense; item details are saved locally only if accepted and saved. Receipt scanning supports JPEG, PNG and WebP; PDF bank statements are supported separately. Use Suggest expense category to request a category and needs/wants suggestion.

The frontend points to `https://lifeos-ai.rheign-teodoro628.workers.dev/api/ai`. The separately deployed Worker checks the private bearer token and allowed browser origin, limits requests, and calls Groq with its server-side API key. The free tier may rate-limit requests. AI processing is manual by default. Optional automatic contextual calendar classification runs only for the selected period after a successful sync while AI is unlocked, after an explicit opt-in. See PRIVACY.md before enabling AI.

## Roadmap

Cross-device storage and advanced multi-period conversational analysis remain pending.

## License

MIT for the application source code; personal logo, branding, and third-party fonts are excluded. See [LICENSE](LICENSE). The project owner should review the license before publishing.

## v0.6 upgrade

- Google Calendar custom event labels: retrieve calendar labelProperties.eventLabels and list events with eventLabelVersion=1; map named labels first, with legacy event color fallback. Sync again to retrieve labels. Manual category edits are preserved.
- Finances → Import records: supported numbered Budget Masterfile sheets with Date, Identification, Amount, MoP and Specifics expense columns; data is parsed in the browser. Historical inflow summary cells lack reliable transaction/account details and are excluded. Older layouts may not match. Review rows, fill blank classifications or accounts, and check duplicates before saving. No private spreadsheet is included.
- Bank screenshot extraction and bulk AI expense classification require Worker v1.1 (separate download). Crop/redact sensitive details. Potential transfers and ambiguous rows are excluded. Verify amounts, dates, descriptions, direction and categories before saving.
- Upgrade the public static website by replacing the files at the repository root, then replace Cloudflare Worker code with Worker v1.1. Existing secrets and Google OAuth client remain unchanged.
- Insights shows up to three evidence-backed items per section; AI review is a concise narrative.

## v0.7 upgrade

- Use **Upload receipt** in the top action bar to scan a receipt first. The amount, merchant, date and purchase purpose are filled from that receipt; AI suggests the category and Needs/Wants. Review the draft, choose the payment method and save. No transaction is created automatically.
- **Import records** accepts multiple XLSX files, bank PDFs and JPEG/PNG/WebP screenshots (up to 10 files, 30 bank pages/images per batch, PDF limit 25 MB). Select one bank account per batch. The browser renders PDFs with pinned PDF.js from jsDelivr; only rendered page images are sent to the existing AI Worker. Failed files/pages are reported; review duplicates, dates, amounts and transfers. Password-protected PDFs must be unlocked locally first.
- The existing Worker v1.1 is sufficient; no change to Cloudflare or API credentials is needed. PDF.js requires network access on first use.

## v0.8 mixed-account imports

- In Finances → Import records, choose one source account for all PDF/image files or **Auto-detect accounts (mixed files)**. The latter asks Worker v1.2 for the source account for each transaction, not the recipient account. Ambiguous or missing accounts are left blank; select them in the review table before saving. Excel retains its recorded payment methods.
- Update Cloudflare to Worker v1.2 as well as the GitHub site. Existing secrets, OAuth credentials, storage keys and records are unchanged.
- Rate-limit failures with zero extracted rows are identified separately from unreadable files. This update does not remove Groq rate limits or add automatic retries.

## v0.8.1 — Direct bank Excel imports

Bank XLSX exports with a Transactions sheet and Date, Account, Description, Amount (PHP), and Flow Type (Editable) headers are parsed locally. Positive signed amounts are inflows and negative amounts are outflows. The Masterfile parser remains available. In auto mode the recorded account is used; a selected source account overrides bank XLSX, PDF and image records but not Masterfile payment methods. Transfers retain the signed account movement but are excluded from spending and income. Possible duplicates and uncertain transactions are unchecked by default; review before saving. Unclassified bank Excel expenses can be saved and classified later. No AI or Worker changes are required for direct Excel imports; mixed-account PDF/image detection still needs Worker v1.2. No source financial files or fonts are bundled.

## v0.8.2 — Save incomplete imports
Missing account, category, Needs/Wants or description no longer blocks import. A known date, positive amount and direction allow posting; otherwise the row is kept as a local draft in Finances → Needs review. Drafts do not affect totals and are included in JSON backups. Unassigned accounts do not affect individual account balances. Review possible duplicates and transfers. Worker v1.2 may still omit unreadable rows before the frontend receives them; rate limits are unchanged.
