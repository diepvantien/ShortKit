# ShortKit Extension Privacy Policy

Effective date: April 18, 2026  
Last updated: December 18, 2026  
Applies to: ShortKit Browser Extension, version 2.0.4  
Official Privacy Policy URL (Chrome Web Store): https://shortkit.net/en/extension-privacy (Vietnamese: https://shortkit.net/vi/extension-privacy)  
Official service: https://shortkit.net  
Contact: support@shortkit.net

## Purpose

ShortKit provides local playback and audio controls on TikTok, Douyin, and optional user-selected websites alongside original-quality public media downloads across 14 supported platforms through the ShortKit popup and ShortKit API v2 (`https://shortkit.net`). Local watch history, viewing statistics, and playlists remain on your device. ShortKit never collects personally identifiable information (name, email, phone, or address) inside the extension and never reads TikTok or Douyin passwords or login cookies.

## Information Processed and Stored

- **Website content:** Public post URLs, media stream addresses, captions, comments, subtitles, thumbnails, post IDs, public author handles, engagement counts, and tagged product details (such as prices and ratings) needed for playback, downloads, creator analytics, and optional translation.
- **Local viewing activity:** Video watch time, counts, and up to 200 recent video entries on TikTok and Douyin stored locally in your browser. Tab audio state is observed locally to support Auto-Pause. ShortKit does not request Chrome's browsing-history API or record visits on unrelated websites.
- **Synced preferences:** Feature switches, interface language, playback speed, 10-band equalizer curves, volume boost, interface theme, enabled Universal Audio & EQ sites, and custom keyboard shortcuts use `chrome.storage.sync`.
- **Local device storage:** Playlists, queue state, watch history, 30-day viewing statistics, personal viewing limits, theme mode, custom EQ preset bands, and Douyin online-translation consent use `chrome.storage.local` or extension `localStorage`.
- **Optional account & session tokens (zero PII in extension):** If you choose to sign in to a Free ShortKit account on `https://shortkit.net`, the extension receives only your account tier and daily allowance counters (never your email, name, or phone number). ShortKit session tokens (`Guest` or `Free`) are stored in trusted `chrome.storage.session` and an extension-origin IndexedDB vault (`credential-store.js`) to maintain your session across browser restarts. Credentials are never stored in `chrome.storage.sync` and are never exposed to web page scripts.
- **Files and local downloads:** Downloads, frame captures, subtitles, live recordings, playlist JSON exports, and creator data exports are saved directly to your device via Chrome's download manager, a user-chosen folder, or (for verified Douyin videos of 16 MiB or larger when supported) Chrome's user-initiated Save File Picker using parallel HTTP byte ranges.

ShortKit is 100% free and does not require account registration to use Guest mode or local playback controls. It does not collect payment card numbers or financial information in the extension, does not request geolocation or microphone/camera access, and does not read platform authentication cookies through `chrome.cookies`.

## Network Recipients and Purposes

### 1. ShortKit API v2 and Account Authentication (`https://shortkit.net`)

- **Usage admission and media resolution:** When you analyze or download a public post from any of the 14 supported platforms (`TikTok`, `Douyin`, `Instagram`, `Facebook`, `Threads`, `X`, `Reddit`, `Bilibili`, `Xiaohongshu`, `Weibo`, `Kuaishou`, `Haokan`, `Pinterest`, `SoundCloud`) or open a TikTok Shop video, ShortKit sends the public post URL, an idempotent operation ID, and your ShortKit bearer token strictly to `https://shortkit.net` (and `https://stream.shortkit.net` when streaming media tickets). No third-party media-resolver services are contacted.
- **Optional account sign-in (PKCE):** Signing in or creating a Free account uses `chrome.identity.launchWebAuthFlow` with RFC 7636 PKCE (`S256`) against `https://shortkit.net/auth/extension`, backed by Firebase Authentication (Google OAuth or Email/Password + Email OTP) and ShortKit's account service (including optional TOTP 2FA). Signing out revokes the device grant and clears local credentials. You can inspect and revoke individual browser sessions anytime at `https://shortkit.net/account#security`.

### 2. TikTok, Douyin, and Platform Media CDNs

- On TikTok and Douyin tabs, ShortKit reads page metadata and requests post details, subtitles, profile lists, tagged product details, or live-stream metadata needed for enabled features. Same-site platform requests may carry your existing browser session for that platform.
- Downloading or playing media contacts the official CDN or ByteDance/Volcengine redirect CDN supplying the asset (`tiktokcdn`, `douyinvod`, `byteimg`, `bdcgslb`, etc., or `stream.shortkit.net`), which receives standard HTTP connection metadata including your IP address.
- Activity Manager runs only when you explicitly open it on TikTok and manually select items on your own profile to review follows, likes, favorites, or reposts within your active TikTok page session.

### 3. Optional Google Translate (`Douyin` Public Text Only)

- Online translation is **off by default** and requires both explicit device-local consent and runtime optional host permission approval after reading the in-extension disclosure.
- When enabled on Douyin, visible public text (such as video captions, titles, and public live comments) is sent with your chosen target language to `translate.googleapis.com`, `clients5.google.com`, or `translate.google.com`. Private messages, login forms, search history, and editable text inputs are excluded. Turn the toggle off at any time in the popup to stop new requests and clear pending queues.

### 4. Optional Voluntary Support Links

- Opening the optional Support section in the popup displays external links (Buy Me a Coffee, MoMo) and loads a static VietQR image from `img.vietqr.io` only if you explicitly select the bank transfer option. ShortKit does not collect, process, or store payment or financial details.

### 5. Optional Anonymous Bug Reports & Feature Feedback (`https://shortkit.net/api/v2/feedback`)

- Sent only when you explicitly submit the Feedback / Report Issue form. Submissions inside the extension are strictly anonymous (no email address or name is asked for or transmitted) and contain only the message you write, optional media link, optional screenshot (PNG, JPEG, or WebP up to 2 MB, re-encoded on the server to metadata-free WebP, visible only to ShortKit administrators, and automatically deleted after 30 days), and opt-in technical context (extension version, browser/OS family, enabled feature summary, and active host strictly limited to supported TikTok/Douyin domains). Deleting your account at `https://shortkit.net/account#security` anonymizes linked feedback and removes any stored screenshot.

## Browser Permissions

- `storage`: Store user settings, playlists, local watch history, daily viewing limits, enabled EQ sites, local translation consent, and isolated session state.
- `downloads`: Save user-requested media files and monitor byte progress or completion for extension-initiated transfers.
- `identity`: Complete secure OAuth/PKCE sign-in handoffs via `chrome.identity.launchWebAuthFlow` when you choose to sign in to your ShortKit account.
- `alarms`: Keep the background service worker responsive only while an active user-started bulk download queue is running.
- `declarativeNetRequest`: Apply scoped Referer/Origin compatibility headers for TikTok Shop and Douyin media downloads, and optionally block known TikTok Story view-receipt or regional analytics endpoints when enabled by the user.
- `activeTab`: Read the active tab URL/origin only when you open the popup or click Enable site in Audio & EQ, supporting one-click link prefill and user-initiated audio controls on the current tab.
- `scripting`: Inject the bundled local audio controller (`eq-universal.js`) into tabs where you explicitly enable Universal Audio & EQ so the 10-band ISO equalizer, volume boost (up to 200%), and anti-clip limiter run locally.
- `optional_host_permissions`: Optional site access (`https://*/*`, `http://*/*`) is never requested at install time. Chrome prompts only when you explicitly click Enable/Add site or Smart Auto-Detect in Audio & EQ for additional websites, or when you explicitly enable Douyin online translation (Google Translate endpoints). You can remove any site or revoke optional access anytime in Chrome's extension settings.
- `host_permissions`: Restricted at install time to `https://shortkit.net/*`, `https://stream.shortkit.net/*`, and TikTok/Douyin page and media CDN/redirect domains. ShortKit requests zero install-time `<all_urls>` or Google Translate permissions.

## Limits of View-Report Blocking

Anonymous Mode (Story & Profile) blocks specific observed TikTok reporting endpoints via `declarativeNetRequest` and automatically pauses on your own account. It does not hide your IP address, strip platform cookies, alter native TikTok privacy settings, or guarantee complete absence from platform viewer lists.

## Data Retention and User Controls

- **Account deletion & device revocation:** Manage connected devices or permanently delete your ShortKit account from `https://shortkit.net/account#security` (re-authentication + `DELETE` confirmation immediately locks the account, revokes all extension grants, and purges your Firebase Auth identity and contact records).
- **Local watch history & stats:** Clear anytime in the popup under `Watch History -> Clear history` and `Usage Statistics -> Reset all stats`.
- **Playlists & settings:** Edit or delete playlists in the ShortKit Player; uninstalling the extension removes extension-local storage.

## Chrome Web Store Limited Use Disclosure

ShortKit's use and transfer of information received from browser APIs strictly adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements. Data is used solely to provide and improve ShortKit's user-facing media playback, organization, and download features. ShortKit never sells user data, never uses data for personalized advertising, and never transfers data for creditworthiness, lending, or unrelated brokerage purposes.

## Contact

Questions regarding privacy or data handling can be sent to `support@shortkit.net` or submitted via `https://shortkit.net`.
