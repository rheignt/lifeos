# LifeOS privacy notice — v0.4

LifeOS is a local-first static web app. It does not operate a user account system, server database, analytics service or AI API in this version.

## Data stored on your device

Financial records, calendar event titles and descriptions, dates, categories, budgets, payment methods, balances, goals, settings and saved rules are stored in your browser's localStorage. Selected font files are also stored locally under a separate key. Receipt previews are transient; only a receipt filename may be kept in the transaction. Importing ICS or JSON files reads them in the browser, not on a server.

Records persist across ordinary tab closures and browser restarts on the same browser profile and website origin, subject to browser storage policies and limits. Private browsing, clearing site data, changing origins or devices, browser eviction and storage errors can affect access. LifeOS warns if a save fails. Data is not encrypted or password-protected by LifeOS; a person with access to the browser profile or malicious code running on the same origin may access it. Public website visitors have separate browser storage and cannot view another visitor's records through LifeOS. GitHub Pages projects on the same host share a browser origin; use a trusted host and avoid untrusted scripts.

## Network requests

LifeOS does not transmit stored transactions, goals or uploaded file contents. When you choose Connect Google Calendar, the browser loads Google Identity Services and requests read-only authorization. It sends requests directly to Google Calendar and retrieves selected calendar records; it does not send these records to a LifeOS server or AI provider. Google receives authorization and API requests in accordance with its policies. Access tokens are held in memory and discarded on reload or expiry, and can be revoked via Disconnect. Imported records remain in local storage until removed or reset. By default it may request the Inter font stylesheet and font from Google Fonts; these requests may disclose ordinary connection information such as your IP address. Disable online Inter in Settings → Data & privacy, or use a locally selected Inter font. The web host may process ordinary HTTP requests and hosting logs independently of LifeOS.

## Control and deletion

Settings → Data & privacy provides JSON export, restore and reset. Reset clears workspace records and settings; Settings → Typography → Clear local fonts removes separately stored font data. To remove all site data, use browser site settings. JSON backups are unencrypted personal files; keep them private. Calendar refresh is optional and operates only while the application is open and authorized. No cross-device data sync or AI sharing is enabled.

Future online integrations will require separate disclosure, authorization and secure credential handling. Never store secrets or personal exports in the public GitHub repository.
