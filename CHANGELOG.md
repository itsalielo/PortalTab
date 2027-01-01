# Changelog

All notable changes, fixes, redesigns, and architectural milestones in **PortalTab** are documented here, from the very first release through the latest build.

---

## v5.2.0: Clearer Accounts, Update Notice & Privacy

### Added
- **Automatic account colors:** accounts on the same site no longer look alike. The oldest keeps the default icon and each new one gets its own color. Colors you pick yourself are never changed.
- **Optional update notice:** PortalTab can check GitHub for the latest version once a day and show a small `Update available` button. Off by default; turn it on in **Settings -> General**.
- **Where your data is kept:** a new row in **Settings -> Privacy**, with a button that opens the folder.
- **Open source credits:** open source components are listed in **Settings -> About** and in `THIRD-PARTY-NOTICES.md`.

### Changed
- **Add account** starts with a site, a name, and an address. Icon, colors, and note are under `Customize`. A second account on a site is named for you, such as `WhatsApp 2`.
- **Privacy** has a clearer PIN row. The PIN field only shows when you set or change it.
- **Readability and hit targets:** text is never smaller than 12 px (except numbers in badges at 11 px), and small buttons are easier to click.
- **Website and README** updated with direct download first, plain privacy details, and fresh screenshots.

### Fixed
- **Remove PIN prompt:** clicking **Remove** now opens a prompt asking for your current PIN, with inline error feedback if it does not match.
- **Permissions popover icon:** the small yellow active portal badge on account icons is no longer clipped.

---

## v5.1.6: Quiet Update Check & Stability Fixes

### Added
- **Quiet on-demand update check:** added an `Updates` row with a `Check for updates` button inside **Settings -> About**. Checks GitHub only when clicked (zero background polling, zero telemetry), and shows a clickable **Download** button if a newer version is available.

### Fixed
- **Account switching and sleep reliability:** fixed race conditions when reordering or deleting accounts while pages are still loading or going to sleep.
- **Active account tracking:** kept the selected account, focus target, and notification deduplication aligned when deleting or moving accounts.
- **Per-account notifications on startup:** ensured accounts with Notifications blocked never briefly initialize with notifications enabled.
- **Custom CSS preservation:** prevented editing unrelated account fields (name, icon, address) from overwriting live custom CSS.
- **PIN lock enforcement:** blocked non-unlock actions while PortalTab is locked.
- **Input and link safety:** hardened URL validation for new accounts, external links, and cloud voice endpoints, and improved bounds safety across account actions.
- **General polish:** added clearer toast feedback when putting accounts to sleep manually and cleaned up unused UI code.

---

## v5.1.5: Refined App Icon, Brand Guidelines & Landing Page

*Build `#18`*

### Changed
- **Refined app and small icons:** updated `portaltab.ico` (all 7 frames, 16 to 256 px), website favicons (`32 px` and `128 px`), and brand kit icons to a softer, blurred forest-emerald radial gradient (`#C9B253` to `#003325`) with a tactile monochrome grain overlay (`0.44`) and `+1 px` optical right centering while keeping the warm yellow small front portal identical.
- **Refreshed system tray icon cache:** bumped `TRAY_GUID` so Windows immediately displays the new icon in the notification area without waiting for a shell restart.
- **Updated brand guidelines:** synced `brand/portaltab-brand-system.html`, `brand/README.md`, and `brand/kit/icon/` (`.ico`, 7 PNG sizes, and SVGs).
- **Updated landing page and README:** switched to the centered typographic hero with bleeding live app window, fixed Download button hover contrast and focus rings, integrated the daily-use note into the feature section, clarified that Microsoft flags on VirusTotal are false positives from having no paid Windows code signature, and corrected `"Discord servers"` to `"Discord accounts"`.

---

## v5.1.4: About Info & GitHub Link

*Build `#16`*

### Added
- **Project info in Settings → About:** added `Created by` (`Ali El Otmani`) and a clickable **GitHub** link (`github.com/itsalielo/PortalTab`) inside the top info card.
- **Validated external link handler (`open_external_url`):** opens only clean `http://` or `https://` URLs without control characters or whitespace in your default browser.
- Added unit test `safe_external_url_allows_only_clean_http_urls` (**42/42** passing, 0 compiler warnings).

### Changed
- Updated the **Settings → About** tagline to `All your accounts. None of the bloat.`

---

## v5.1.3: Notification Click Restore, Forwarding & Per-Account Mute

*Build `#15`*

### Fixed
- **Stopped clicking Windows notifications from shrinking a maximized window:**
  - Replaced unconditional `ShowWindow(hwnd, SW_RESTORE)` in `WM_TRAY` and the tray menu with `bring_window_to_front(hwnd)`, which only calls `SW_SHOW` when hidden and `SW_RESTORE` when minimized (`IsIconic`). Maximized windows stay maximized when brought forward.
- **Forwarded notification clicks back to the sending account:**
  - Replaced `last_notify_service: Option<usize>` with profile-keyed `last_notify_profile: Option<String>` and kept the native `ICoreWebView2Notification` COM handle (`last_notify_wv`).
  - Clicking a Windows toast switches accurately to that account (even after reordering/deleting accounts) and calls `ReportClicked()` (with a JS `onclick` / `dispatchEvent` fallback for page-created `window.Notification` instances).
  - Called `ReportShown()` on incoming WebView2 notifications and preserved the native handle across the 3-second JS/WebView2 deduplication window.
- **Removed stale pane index captures across `wire_pane`:**
  - Updated `add_IsDocumentPlayingAudioChanged`, `add_WebMessageReceived` (`focus`, `chatbox_picked`, `web_notify`, `pane_hd_icon`), `add_DocumentTitleChanged`, and `add_NewWindowRequested` to look up the owning account by immutable `profile` ID instead of the original `idx`.
- **Clearer notification titles:**
  - Prefixed the sending account name before the notification title whenever a site's title doesn't already include it.

### Added
- **Per-account Notifications toggle in Permissions manager:**
  - Added `notifications` to `PERM_CORE`, `PERM_LABELS`, `PERM_ICONS`, `perm_key_to_kind`, and `perm_key_label`, plus `effective_notif_allowed(global_on, cfg)` enforced consistently in `sync_pane_permissions_for_origin`, `add_PermissionRequested`, `show_windows_notification`, `toggle_notifications` (top bar & tray), `acct_perm_set`, and `acct_perm_reset`.
- Added unit test `effective_notif_allowed_respects_global_and_per_account_deny` (**41/41** passing, 0 compiler warnings).

---

## v5.1.2: Permission Quietness & State Persistence

*Build `#14`*

### Fixed
- **Eliminated random unsolicited permission prompts ("X needs authorizations"):**
  - Added `decide_ask_permission(kind_key, user_init, is_visible)` gating on WebView2 `PermissionRequested` events.
  - Background (non-visible) tabs no longer interrupt your workflow with popup requests; they receive a transient deny (`save_in_profile = false`) so no permanent block is written.
  - Ambient, non-user-initiated page probes (`!IsUserInitiated`) for clipboard, sensors, fonts, and unmapped permissions now stay silent instead of popping prompts randomly on page load.
  - User-initiated requests (plus active-tab microphone and camera requests triggered asynchronously after a click) continue to display the native PortalTab permission prompt cleanly.
- **Fixed reopening the app losing your last active account and collapsed sidebar state:**
  - Previously, `migrate()` re-read legacy `config.json` on every launch and unconditionally overwrote `persist.active` (from `activeId`) and `persist.collapsed`.
  - Added a fast path in `migrate()` so once a migration marker and `state.json` exist, PortalTab loads `state.json` directly and never reads legacy config files again.
  - Guarded initial migration fallbacks with `!had_state` so existing state always wins.
- **Remembered "Site permission" choices per account:**
  - Checking **"Remember for this account"** now persists unmapped/generic `"other"` (`Site permission`) decisions in `cfg.permissions`, matching the behavior of the 11 standard permission kinds.

### Changed
- Added a direct-write fallback inside `App::save()` when atomic temp-file rename (`state.json.tmp` → `state.json`) briefly fails due to Windows file locking or indexing.
- Moved `v5.1.1` tag in **Settings → About** changelog from `Current` to `Permissions`.

### Testing
- Added unit tests `permission_prompt_policy_blocks_background_and_ambient_probes` and `migrate_preserves_existing_state_active_and_collapsed_over_legacy_config`.
- Verified **40/40** Rust unit tests pass with zero compiler warnings.

---

## v5.1.1: Site Permission Reliability & Redirect Origin Sync

*Build `#13`*

### Fixed
- **Stopped duplicate permission requests from silently blocking sites:**
  - Previously, back-to-back checks for the same `(account, origin, permission)` hit a duplicate guard that responded with `DENY` and `save_in_profile = true`, permanently locking sites out inside WebView2 while PortalTab still displayed **Ask**.
  - Duplicate in-flight requests now attach to the open prompt's `extras` deferral list and resolve together via `PendingPermission::resolve_all`.
- **Cleared stale hidden `DENY` entries inside WebView2:**
  - Introduced `ALL_PERM_KEYS` covering all 11 standard permission kinds (`microphone`, `camera`, `clipboard`, `geolocation`, `files`, `downloads`, `autoplay`, `window`, `midi`, `sensors`, `fonts`).
  - Upgraded `sync_pane_permissions_for_origin` to explicitly write `COREWEBVIEW2_PERMISSION_STATE_DEFAULT` for **Ask** permissions, wiping stale hidden denies from older builds.
- **Synced permissions and notifications across redirected origins:**
  - Added per-account runtime tracking (`synced_perm_origins`) and hooked `NavigationCompleted` to sync the actual navigated origin (e.g., after subdomain or login redirects), not just the originally configured URL.
  - Updated `acct_perm_set`, `acct_perm_reset`, and `toggle_notifications` (top bar & tray) to apply across configured, current, and all previously synced origins.

### Added
- Routed unmapped Web API permission kinds into the native in-app permission prompt as **"Site permission"** (`kind: "other"`) instead of silently denying them.
- Expanded `acct_perm_reset` to reset all 11 standard permission types (previously 6).
- Added unit test `all_perm_keys_match_roundtrip_and_unknown_handled` (**38/38** passing).

### Changed
- Removed 3 redundant `unused_unsafe` warnings in `main.rs`.
- Synced release changelog into both `Settings → About` and `CHANGELOG.md`.

---

## v5.1.0: Smart Edge-Detected Fill Icons, Two-Portal Folders & Built-In Changelog

*Build `#12`*

### Added
- **Smart Edge-Detected Fill Icon Engine (`analyzeIconDataUri` in `shell.html`):**
  - Cached client-side `128×128` offscreen canvas processor (capped at 160 entries) that classifies icons automatically into:
    - **Full-bleed solid rectangles:** edge-cropped cleanly (edge-averaged fill for non-square images).
    - **Circular / squircle / rounded badges on transparent canvases:** samples the outer opaque rim. Uniform rims flood the entire portal arch with the exact detected RGB color and trim 1 px cutout halos. Multi-color / gradient badges use inward ray-marching bleed from the opaque edge so corners fill seamlessly.
    - **Sparse transparent glyphs:** stays cleanly in **Fit** mode on Auto; when forced to **Fill**, renders on a contrast-matched cream or dark backdrop (or the user's chosen `Icon background`).
- **Two-Portal Folder Hierarchy:**
  - Expanded sidebar headers upgraded to tinted `18×20 px` tall-arch `.wsBadge` badges (`11×11 px` folder icon; subtle outlined arch for `Other`) with stronger `30 px` semibold headers and tighter `30 px` account doors.
  - Docked sidebar open workspace groups reshaped into `44 px` tall-arch outer portal pills (`border-radius: 22px 22px 10px 10px`) with a refined `14×14 px` folder crown and `26 px` nested account doors, contrasting clearly against `30 px` standalone ungrouped doors and `40×42 px` collapsed folder tiles (`15×15 px` icon + count pill).
- **In-App Changelog in Settings → About:**
  - Styled, scrollable release history covering `v1.0` through current right below Shortcuts.

### Changed
- Bumped `Cargo.toml` version to `5.1.0` and added `cargo:rerun-if-changed=Cargo.toml` to `build.rs`.
- Replaced remaining hardcoded `"5.0.0"` strings in backup README generation and migration marker with `env!("CARGO_PKG_VERSION")`.
- Added `.door.isFill { background: transparent !important }` to eliminate 1 px subpixel colored halos around filled arches.
- Reduced `HD_ICON_JS` transparent-trim padding from `8%` to `2%` to avoid double-shrinking icons.
- Updated `Fill | Fit` helper copy to `"Full-bleed fills the arch. Switch to Fit to use a background color."`

---

## v5.0.6: UX/UI Audit, Unified Edit Account, 56 Icons & HD Icon Extraction

*Build `#11`*

### Added
- **Unified `#acctEditor` panel (`448 px`, scrollable on small windows):**
  - Replaced 5 duplicate right-click edit items (`Rename`, `Edit note`, `Edit address`, `Icon and color`, `Address, zoom, proxy and CSS`) with a single **`Edit account`** flow.
  - Live account row preview plus **Appearance** (2-col Name/Address, Note, Site icon/Upload, categorized 56-icon grid, contextual `Fill | Fit`, Icon background, Card color) and **Advanced** (Zoom, Proxy, User agent, Custom CSS, direct **`Manage permissions`** jump).
  - Atomic `acct_edit` IPC handler (legacy handlers retained for backward compatibility).
- **56 Categorized Icons (`GENERIC_ICONS` + `SERVICE_ICONS`):**
  - Expanded icon choices to **32 generic icons** (4×8 grid) + **24 service icons** (3×8 grid) mirrored identically in both **Edit account** and **Add account**.
  - Added auto-inference & quick URLs for Gemini, Perplexity, Outlook, GitLab, Figma, and Linear.
- **High-Resolution Site Icon Extraction (`HD_ICON_JS` + `fetch_pane_hd_icon`):**
  - Scans `<link rel="apple-touch-icon">`, `<link rel="icon">`, same-origin web app `manifest` icons, and falls back to `/apple-touch-icon.png`.
  - Renders onto a `128×128` PNG with aspect-ratio preservation (`contain` when non-square), opaque vs transparent edge/corner detection (`favicon_opaque`), transparent-margin trimming, PNG magic + size validation, and guard preventing `GetFavicon` from overwriting an HD icon for the same page URL.
- **Pure-Rust Base64 Decoder (`b64_decode`)** with unit test `b64_decode_roundtrip_and_invalid`.

### Changed
- Raised `--text-dim` to `#ADA6A8` (7.02:1 on `#1F1D1E`, 4.53:1 on `--bg-hover`) while keeping clear hierarchy below `--text-muted` and `--text`.
- Added subtle rim border to `--shadow-pop` (`inset 0 0 0 1px rgba(255,248,238,.08)`) so panels separate cleanly over dark websites.
- Improved legibility of disabled buttons (`opacity: .52`), muted top-bar buttons, and sleeping doors (`saturate(.32) brightness(.72)`).
- Replaced typed `PortalTab` text in **Settings → About** with the official `#pt-word` SVG wordmark, added `Ctrl + \` split-view shortcut, and wired `#aboutVoiceKey` to update live when `#hotkeySelect` changes.
- Removed dead legacy CSS and markup from earlier v4/v5 prototypes (`asBody`, `ipHead`, `ipBody`, `presetCell`, `bgSwatch`, `powerGrid`, `colorBar`, `colorPickTile`, `ctxWsBlock`, `dropAttachZone`, `#wsColorPicker`, `ADD_QUICK`, and superseded edit forms).

---

## v5.0.5: Native Site Permissions & Docked Workspace Folders

*Builds `#8`–`#10`*

### Added
- **Native Site Permission Prompt (`#permPrompt`) & Manager (`#permPop`):**
  - Intercepts WebView2 `PermissionRequested` events with async deferrals so sites wait cleanly for your decision in PortalTab's own UI.
  - Top-right shield button (`#permBtn`) with active grant dot / pulsing pending request indicator.
  - Two-tab Permissions manager (**This account** and **All accounts**) supporting Allow / Deny / Ask overrides across all 11 WebView2 permission kinds plus per-account Reset.
  - Saves overrides in `ServiceCfg.permissions` and syncs directly into WebView2 via `ICoreWebView2Profile4::SetPermissionState`.
- **Full-Bleed Fill / Fit Icon Toggle (`icon_fit`):**
  - Persists `""` (Auto), `"fill"`, or `"fit"` per account so opaque avatars and logos fill the portal arch edge-to-edge while transparent marks sit cleanly centered.
- **Discord-Style Docked Workspace Pills:**
  - Wrapped expanded docked workspace members inside rounded `#232123` pills headed by a colored solid folder icon.
  - Rendered collapsed docked workspaces as compact folder tiles with numeric member count badges.

---

## v5.0.4: Smooth GPU Drag Engine, Dark App Icon & Unified Add Flow

*Builds `#6`–`#7`*

### Fixed
- **Sidebar drag-and-drop root-cause fix:** Moved `ReleaseCapture()` after `send_mouse(WM_LBUTTONUP)` in `WndProc` so `WM_CAPTURECHANGED` no longer cancels drags on drop.
- **Mouse capture routing:** Added `mouse_capture_target` so dragging windows or handles over live web panes never traps the pointer or leaves stuck overlays.
- **Add/Edit URL handling:** Split `addNameAuto` and `addUrlAuto` flags so typing a custom account name and then picking an icon never overwrites the URL; added `acct_url_set` for editing an account URL after creation.

### Added & Changed
- Smooth GPU-composited `translate3d` drag ghost, pinned `#ungroupDrop` bar, edge auto-scrolling inside `#accounts`, and hover-expand timer for collapsed workspaces.
- Replaced the app icon with the new 7-frame `portaltab.ico` (138,226 B) and bumped `TRAY_GUID` so Windows refreshes taskbar/tray icons cleanly.
- Removed the redundant Workspace selector from `#ctxMenu` (use drag-and-drop instead) and unified the initial Add/Icon picker.

---

## v5.0.3: Top-Bar Memory Strip Cap, Smooth Rail & Build Info

*Build `#5`*

### Added
- **Top-bar 8-portal memory strip cap:** Shows up to 8 portals with distinct semantics (green gradient for awake, half-yellow for paused/suspended, empty dark for asleep) plus overflow count (`+N`).
- **Subtle inner shell border:** Added a 20% opacity light hairline on the inner content edge so pages sharing the dark shell color remain visually distinct.
- **Settings → About with live build metadata:** Embedded real version, auto-incrementing build number (`git rev-list --count HEAD`), short commit hash (`-dirty` aware), UTC build date, and target triple via `build.rs`.

### Fixed & Changed
- Smooth 160 ms GPU rail collapse/expand animation replacing flicker-prone toggling.
- Non-dimming drag targets and Shelf drag-out fixes so files drop reliably into web chat boxes.
- Dark-tile Windows notification icons with `NIF_GUID` so notifications always display the correct dark PortalTab mark.
- Default account icon background switched to the brand green gradient.

---

## v5.0.2: Complete v5 Interface Overhaul

*Builds `#2`–`#4`*

### Added & Changed
- **Base system:** Embedded offline **Funnel Display** & **Funnel Sans** variable fonts (`woff2`), Warm Ink token palette (`#0F0E0F` → `#4E484A`), and inline `i-*` SVG icon sprite + portal gradients.
- **Account rail:** Tall portal account icons with small lit front portal pips when awake (replacing the old pip column), live unread/muted/playing/split states, clickable logo to expand when docked, and minimal `<` collapse arrow.
- **Top bar & small panels:** Inline recording inside the Voice button, synced total RAM between top bar and dissection panel, refreshed Shelf, Clipboard, Folders, Notes, Add, Workspace, and Context menus.
- **6-section Settings:** Reorganized from 3 tabs into **General**, **Memory and sleep**, **Voice**, **Privacy**, **Files**, and **Advanced** (plus **About**).
- **First run & PIN lock:** Redesigned **State Zero** and **PIN Lock Screen** with procedural ambient light (`light.js`) and dynamic 4–8 digit portal PIN indicators that never reveal PIN length.

---

## v5.0.0: PortalTab Brand System & Warm Ink Identity

*Build `#1`*

### Added & Changed
- Synced the complete PortalTab v5 brand package (`brand/portaltab-brand-system.html`, `brand/kit/` logos, fonts, shaders, collateral, and `brand/source/`).
- Embedded 7-size Windows `.ico`, updated `PANE_RADIUS = 12.0`, Warm Ink backing `#191819`, and dark pane/popup backgrounds `#0F0E0F`.
- Added updated WCAG luminance contrast helper (`isLightHex`) for custom card colors and brand swatch palettes.
- Reworked `brand/landing.html` to match the new paper/ink + Forest-to-Candlelight visual system.

---

## v4.20.x: Power-User Privacy, Auto-Clips & Workflow Polish

### Added
- **State Zero empty workspace** with quick-start service presets, custom add form, and backup restore entry.
- **Salted SHA-256 PIN auto-lock (`Ctrl+Shift+L`)** with warning/confirmation modal, idle auto-lock timer, and notification preview hiding while locked.
- **Opt-in tracker & popup blocker** (zero bytes allocated when disabled), custom blocklist support, and smart OAuth/login popup allowlist so sign-in flows aren't broken.
- **Automatic long-clipboard file conversion** into `.md` or `.txt` files for easy drag-and-drop into cloud apps (configurable minimum length, format, and toggle).
- **Drag-to-hover switching** (350 ms hover on an account switches to it while dragging) and clear visual separation between stashing on the top-bar Shelf vs dropping straight into the active chat box.
- **Custom default folder settings** for Downloads, Voice models, and Auto-clips inside Power settings, plus optional watched folder inside Shelf.
- **Full rename cleanup** standardizing internal paths and nomenclature on `PortalTab`.

### Fixed
- Resolved false active voice state after Alt-Tab when no recording was in progress.
- Resolved zip download handling and safe unique filename resolution (`resolve_download_filename`).

---

## v4.15–v4.19: Workspaces, Split View & Custom Icons

### Added
- **Collapsible Workspaces** with custom folder colors, inline rename, drag-and-drop account grouping, and "Sleep every account in it".
- **Custom card backgrounds** per account with automatic light/dark text contrast.
- **Side-by-side Split View** with quick toggle pill and per-account **Mute** & non-intrusive **Zoom**.
- **Per-account Power settings:** custom HTTP/SOCKS5 **Proxy**, **User agent**, and **Custom CSS** injection.
- **Custom icon support:** favicon extraction, uploaded images, icon presets, and custom icon backgrounds.
- **Native Windows toast notifications** with discreet top-bar bell toggle and tray menu controls.
- **Portable backup & restore (.zip)** with explicit sensitivity warnings, optional session cookie inclusion, and embedded `HOW-TO-RESTORE.txt` instructions.

---

## v4.7–v4.14: DirectComposition Shell & Chatbox Detection

### Added & Changed
- Consolidated onto a **single-window Rust + Win32 + DirectComposition architecture** (opaque dark backing bottom, isolated WebView2 panes middle, transparent HTML shell top) eliminating z-order, clipping, and focus lag.
- Added multi-layer **chatbox auto-detection** (adapters, Shadow DOM traversal, pinned targets, focus tracking, and heuristic scoring) for reliable voice auto-paste.
- Added `try_borrow` re-entrancy guards across Win32 handlers, startup logging, panic reporting, and idempotent migration from legacy data folders.
- Added 5-item Clipboard history cap, quick-open Folders tiles, universal Project Notes, and background download routing.

---

## v3.x: Offline Voice Engine & Shelf

### Added
- **Disposable offline Voice worker** supporting selectable engines:
  - **Parakeet** (high fidelity, higher RAM)
  - **Moonshine** (ultra-light RAM, fast takes)
  - **Cloud API** (OpenAI-compatible endpoint with custom URL, model, and key)
- Configurable **voice model unload** (`Right after each take` or idle timeout) so voice RAM drops back to `0 MB` when not dictating.
- **1-click top-bar voice recording** with live transcript preview, pause/resume, audio level RMS meter, anti-aliasing resampler (48 kHz → 16 kHz), DC removal + peak normalization, and configurable hotkey.
- **Drag-in / drag-out Shelf** supporting text snippets, links, and local files dragged straight into web chat boxes.

---

## v2.x: Memory Control & Dockable Sidebar

### Added
- Configurable **awake-account cap** (1–6 live accounts) keeping the active and most-recently-used panes warm while sleeping the rest.
- **Ultra-Light mode** (0 MB cold sleep on switch) and automatic idle sleep timer.
- **Live per-account RAM breakdown** popover showing host process, voice engine (or `Inactive`), active account, and background accounts.
- **Dockable/collapsible left rail**, unread count/dot parsing from document titles, per-account notes, and instant sidebar account filtering.

---

## v1.0: Foundation

### Added
- Initial release of PortalTab: lightweight Windows desktop browser built with **Rust**, **Win32**, **DirectComposition**, and isolated persistent **WebView2** profiles per account.
- Side-by-side duplicate accounts for the same web service without logging out or switching browser profiles.
