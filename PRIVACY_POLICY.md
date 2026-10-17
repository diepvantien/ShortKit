# ShortKit Privacy Policy

Effective date: April 18, 2026  
Last updated: October 17, 2026  
Applies to: ShortKit – TikTok & Douyin Video Tools, version 1.5.1  
Developer: Diep Van Tien — dieptien290620@gmail.com

## Purpose

ShortKit adds tools for watching, understanding, organizing and saving TikTok and Douyin media. It processes website content and viewing activity for those features. The extension does not operate a developer-run analytics or advertising backend. The developer does not receive your watch-history database, playlists or usage statistics through the extension.

Local processing does not mean that the extension makes no network requests. The recipients and purposes of those requests are described below.

## Information processed and stored

- Website content: media addresses, captions, comments, subtitles, thumbnails, post IDs, author names/handles and identifiers, engagement counts, and product information such as prices and seller details. These support playback, downloads, translation and creator tools.
- Viewing activity: video viewing time, counts and recent video visits on supported sites. Tab audio status is observed to pause competing playback. ShortKit does not request Chrome's browsing-history API or maintain a history of unrelated websites.
- Synced preferences: video-background blur settings, LIVE display choices (hide gifts, chat/viewers, host information and recommendations), feature switches, language, playback speed, equalizer settings, themes and shortcuts use Chrome storage sync. Chrome may transmit them through its sync service when sync is enabled.
- Local information: playlists and their entries, player queue state, recent watch history, usage statistics, viewing limits, popup/player appearance and other preferences use extension storage or local browser storage.
- Online-translation consent: a separate device-local choice, off by default including after upgrades. A previously selected language or legacy translation setting does not grant consent.
- Video background: optional blur for regular TikTok videos uses an already loaded cover when available, or samples one decoded frame locally into temporary small canvases. The frozen background does not follow each changing frame. It does not upload or persist images, create another video stream, request additional media, or add network access.
- Temporary information: media metadata, validated URLs, translation text/results and active download queues may be held in memory. A recent successful resolver choice is held temporarily in worker memory for each platform and purpose. Provider cooldown timestamps and failure counts use session storage; that scheduling record does not contain video URLs.
- Files: downloads, screenshots of video frames, recordings, subtitles, playlist imports/exports and creator-data exports are processed on the device. Imported playlist files are not uploaded as files; playing or resolving an imported entry may send its media URL to a resolver. Files are saved using Chrome's download manager, a folder the user selects, or—for a verified Douyin video of 64 MiB or more—a file selected through Chrome's save-file picker. That large-file path can request up to eight byte ranges from the same media host and writes them directly to the selected file. A small in-page panel displays download progress; it does not send progress data to the developer.

Website content may include names or other personal details. ShortKit does not require registration, ask for passwords or payment details, request geolocation, or use a keylogging feature. It does not use the Chrome cookies API.

TikTok LIVE display controls change the visibility of page elements on your device. Their choices may sync through Chrome; toggling them does not send chat content or gift data to the developer or a media resolver.

Analytics and Bulk Download have separate switches, disabled by default. Enabling a switch exposes the profile tool; scans start only when the user opens Analytics or requests a bulk scan. Profile scans stop when the page is hidden or a recognized verification challenge is visible. These are platform-content tools, not developer analytics uploads.

The blur feature prepares a bounded window of the current and nearby feed cards using media already present on the page. While the tab is hidden, it retains the frozen background and layout but suspends rendering/measurement work. Returning to the tab resumes layout updates without uploading frames.

## Network recipients and purposes

### TikTok, Douyin and media servers

ShortKit reads page content and media metadata and requests platform pages, post details, profile lists, subtitles, product information and live-stream information for enabled features. Douyin page-context requests and some live lookups use the existing browser session. The browser may therefore send platform session cookies to that platform. Not all platform requests are anonymous.

Playback, thumbnail display, subtitle retrieval and downloads contact the host supplying the asset. The host receives the requested URL and normal connection information, including your IP address and browser/network headers. Displaying a remotely hosted thumbnail in local history or a playlist also makes an image request; the stored history list itself is not uploaded.

When you start Account Cleanup, it reads the relevant account lists and uses the platform interface to unfollow, unlike, remove favorites or undo reposts under your existing platform session.

### Media-link resolution services

When a feature needs a media link, ShortKit may send the relevant TikTok/Douyin post URL to tikwm.com, api.ttget.com, api.douyin.wtf or api.tiklydown.eu.org. This applies to single/bulk downloads, playlist metadata/playback and supported Shop-video playback. Shop playback prepares sources from metadata already present on the page and contacts external media resolvers when playback is requested. Ordinary browsing does not prefetch Shop media through third-party resolvers. A visibly blocked TikTok video may still trigger a platform product-information lookup.

Resolver requests omit browser credentials and do not forward TikTok/Douyin cookies or passwords. A supplied URL may still contain a public author handle, post ID or necessary short-link parameters. Providers receive that URL, your IP address and ordinary request metadata, and return media links and post metadata. Caches, deduplication, request spacing and cooldowns reduce requests. A failure may cause another listed provider to be contacted.

### Optional Google translation

Online translation is disabled until you read the in-extension disclosure and explicitly enable it on the current device. While enabled and a translated Douyin language is selected, visible text on public Douyin browsing pages, including thumbnail/video titles, captions, public live-room comments and other public-facing page components are sent with the target language to clients5.google.com, translate.googleapis.com or translate.google.com. Google also receives your IP address and ordinary connection metadata. Public text can contain names or other personal details.

Online translation processes text as it becomes visible within the page or a nested scroll area. It is no longer limited to a fixed list of title/comment selectors on public browsing pages. Editable fields, forms, recognized private messaging/login/search-history regions, account/private routes and unsupported page routes are excluded. Profile/following/friends pages are excluded except for recognized public post captions and comment regions inside an opened video overlay. Built-in interface labels and counter templates are translated locally. Other public text uses temporary translation caches; matching text can reuse a cached result. Website markup can change and no DOM-based exclusion can establish every text fragment's audience with certainty.

Turn online translation off in the Douyin section of the popup to clear pending local translation work and the page's translation cache and prevent new authorized requests. This cannot retract requests already sent. Changes to Douyin's page structure may make some text unavailable for translation.

### Support and donation links

Opening the Bank donation dialog loads a QR image from img.vietqr.io containing the developer's bank details. It does not send your bank details or a payment instruction. Like other image requests, it exposes ordinary connection metadata to the host.

GitHub, Facebook, Buy Me a Coffee and Momo links open only when selected. Those sites may use their own cookies and privacy practices. Emailing the developer shares only what you choose to send; ShortKit does not automatically attach your history or logs.

### Third-party handling

The API endpoints used by ShortKit are HTTPS. Third parties may process and retain their own requests and logs under their own practices. The developer does not control their retention, cannot promise they keep no logs, and cannot erase their records. ShortKit does not upload media files, playlists or watch-history databases to the developer.

## Browser permissions

- storage: save preferences, playlists, recent history, usage statistics and local translation consent, and keep temporary provider scheduling state.
- downloads: start user-requested downloads and observe byte progress, completion or interruption, including bulk jobs. The separate save-file picker used for eligible large Douyin videos is a user-initiated browser Web API and does not add a manifest permission.
- alarms: schedule temporary background wake-ups during bulk jobs. This does not guarantee that jobs survive browser shutdown or every worker interruption.
- declarativeNetRequest: set Douyin Referer/Origin headers only for extension-initiated GET/HEAD media requests on specified hosts, and optionally block the known TikTok Story receipt endpoint or selected regional profile analytics uploads. Download rules do not rewrite ordinary TikTok page requests or media response headers.

Host access is limited to:

- Platform pages/APIs: https://*.tiktok.com/*, https://*.douyin.com/*, https://*.iesdouyin.com/*.
- TikTok media: https://*.tiktokcdn.com/*, https://*.tiktokcdn-us.com/*, https://*.tiktokcdn-eu.com/*, https://*.ibytedtos.com/*, https://*.byteoversea.com/*.
- Douyin/shared media and APIs: https://*.douyinvod.com/*, https://*.zjcdn.com/*, https://*.douyinpic.com/*, https://*.byteimg.com/*, https://*.snssdk.com/*, https://*.pstatp.com/*, https://*.amemv.com/*.
- Media resolvers: https://tikwm.com/*, https://api.douyin.wtf/*, https://api.tiklydown.eu.org/*, https://api.ttget.com/*.
- Optional translation: https://translate.googleapis.com/*, https://translate.google.com/*, https://clients5.google.com/*.

Page scripts run only on TikTok, Douyin and iesdouyin sites. Media/translation host permissions do not inject tools into those hosts' pages. ShortKit does not request all-sites, tabs, history, cookies, debugger, webRequest, nativeMessaging or unlimitedStorage permissions, or microphone/camera access.

## Limits of view-report blocking

Anonymous Story View and Anonymous Profile View block specific observed endpoints. Profile protection also suppresses other events in the same analytics batches. They do not hide your IP, remove platform cookies, change native account privacy settings, erase earlier visits or guarantee invisibility in viewer lists. Enable them before opening content. They do not disable ShortKit's local watch history.

## Retention and your controls

- Watch history: up to 200 entries with post URL/ID, author handle, thumbnail URL or local frame snapshot, duration and timestamp. Clear through Watch History → Clear history.
- Usage statistics: up to 30 day entries. Clear through Usage Statistics → Reset all stats.
- Playlists/preferences: remain until changed/deleted or the associated extension storage is removed. Delete playlists in the playlist player. Saved downloads/exports remain in your folder until you delete them.
- Caches: temporary; some media entries expire after minutes, while other in-memory entries last until their page/worker closes or evicts them. Provider scheduling session data clears with the browser session.
- Translation: disable online translation to stop new requests. Select Original (简体中文) for the original Douyin language. Disable Enable on Douyin to disable its tools.
- Uninstalling normally removes extension-local storage. Chrome sync can retain or restore synced preferences under your Chrome settings. Saved downloads and third-party records are separate.

The developer cannot remotely inspect or erase device-local information. If you voluntarily send information for support, include only what is needed.

## Limited Use

ShortKit's use and transfer of information received through its browser-extension features follow the Chrome Web Store User Data Policy, including the Limited Use requirements. Information is used for the stated user-facing features, not sold, used for personalized advertising, transferred for unrelated purposes, or used for creditworthiness or lending decisions. The developer does not allow routine human access to extension data. Information voluntarily provided for support is used to address that request, subject to applicable security and legal obligations.

## Updates and contact

Policy changes will be reflected in the date and version above. Contact Diep Van Tien at dieptien290620@gmail.com with questions about ShortKit's handling of information.
