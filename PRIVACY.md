# LifeOS privacy notice — v0.8

LifeOS is a local-first static web app. It does not operate a user account system, server database, analytics service or shared record storage. Optional AI requests use a separate authenticated Cloudflare Worker and Groq.

## Data stored on your device

Financial records, calendar event titles and descriptions, dates, categories, budgets, payment methods, balances, goals, settings and saved rules are stored in your browser's localStorage. Selected font files are also stored locally under a separate key. Receipt previews are transient; a receipt filename and approved extracted line-item details may be kept in the transaction. Importing ICS, XLSX or JSON files reads them in the browser, not on a server.

Records persist across ordinary tab closures and browser restarts on the same browser profile and website origin, subject to browser storage policies and limits. Private browsing, clearing site data, changing origins or devices, browser eviction and storage errors can affect access. LifeOS warns if a save fails. Data is not encrypted or password-protected by LifeOS; a person with access to the browser profile or malicious code running on the same origin may access it. Public website visitors have separate browser storage and cannot view another visitor's records through LifeOS. GitHub Pages projects on the same host share a browser origin; use a trusted host and avoid untrusted scripts.

## Network requests

LifeOS does not transmit stored transactions, goals or uploaded file contents automatically by default. Optional calendar AI automation can be enabled with explicit consent. When you choose Connect Google Calendar, the browser loads Google Identity Services and requests read-only authorization. It sends requests directly to Google Calendar and retrieves selected calendar records; calendar synchronization itself does not send records to the AI provider unless optional automatic AI classification is enabled and AI is unlocked. Google receives authorization and API requests in accordance with its policies. Access tokens are held in memory and discarded on reload or expiry, and can be revoked via Disconnect. Imported records remain in local storage until removed or reset. By default it may request the Inter font stylesheet and font from Google Fonts; these requests may disclose ordinary connection information such as your IP address. Disable online Inter in Settings → Data & privacy, or use a locally selected Inter font. The web host may process ordinary HTTP requests and hosting logs independently of LifeOS.

## Control and deletion

Settings → Data & privacy provides JSON export, restore and reset. Reset clears workspace records and settings; Settings → Typography → Clear local fonts removes separately stored font data. To remove all site data, use browser site settings. JSON backups are unencrypted personal files; keep them private. Calendar refresh is optional and operates only while the application is open and authorized. No cross-device data sync is enabled.

## Optional AI processing

AI is locked by default. Unlocking sends a fictional test transaction to Cloudflare and Groq. The private Worker access token is held only in page memory and sent over HTTPS in an authorization header to the Worker; it is not written to localStorage or backups. The Groq API key is stored as a Cloudflare secret and not returned to the browser. Do not share either credential. Lock AI or close/reload the page to discard the browser token.

When explicitly requested and confirmed, AI reviews send aggregate financial/time figures and categories, calendar categorization sends selected event titles, colors and labels, expense categorization sends the entered description and available categories, receipt scanning sends a resized receipt photo, bank screenshot import sends a resized transaction screenshot, and bulk expense classification sends selected transaction descriptions and amounts. Remove sensitive details before sending. Cloudflare and Groq process these requests under their own terms and data policies; local storage does not guarantee remote processing is private or zero-retention. With explicit opt-in, automatic calendar classification may run after successful Google sync for the selected period while the site is open and AI is unlocked. No AI runs while the site is closed. AI output may be inaccurate; verify before accepting or saving. The original receipt image is not permanently stored by LifeOS. Reports are held in memory; accepted category changes and receipt details become local records. Never store secrets or personal exports in the public GitHub repository.

## Bank PDFs and batch import (v0.7)

The PDF renderer (PDF.js, version 6.5.438) is loaded from jsDelivr when needed, which receives ordinary network request metadata. PDF bytes are read by the browser; rendered page images and selected bank screenshots are sent to Cloudflare and Groq only after confirmation. Receipt-first scanning also sends the extracted merchant/item information to Groq for categorization. The app does not permanently save original statements or images. Review and redact before sharing. Files and pages are processed sequentially; partial failures are reported, and only user-approved transactions are stored locally.

## Mixed-account detection (v0.8)

When the user chooses automatic account detection, the AI is asked to identify each transaction’s source bank or wallet from visible account labels and branding, not account numbers or counterparty information. Unknown accounts are left blank for manual review. This uses the same approved image upload; the app does not connect to banks or retrieve credentials. Redact unnecessary identifying details.

## v0.8.1 — Direct bank Excel imports

Bank XLSX exports with a Transactions sheet and Date, Account, Description, Amount (PHP), and Flow Type (Editable) headers are parsed locally. Positive signed amounts are inflows and negative amounts are outflows. The Masterfile parser remains available. In auto mode the recorded account is used; a selected source account overrides bank XLSX, PDF and image records but not Masterfile payment methods. Transfers retain the signed account movement but are excluded from spending and income. Possible duplicates and uncertain transactions are unchecked by default; review before saving. Unclassified bank Excel expenses can be saved and classified later. No AI or Worker changes are required for direct Excel imports; mixed-account PDF/image detection still needs Worker v1.2. No source financial files or fonts are bundled.

Incomplete imported transaction drafts are saved locally with other workspace data, included in backups, and can be discarded in Finances → Needs review. They are excluded from calculations until posted.
