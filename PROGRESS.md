# Progress Log

## 2026-12-03: Web UI and UX Unslop

### Changes Made
- **index.html**: Added inline SVG favicon to eliminate `/favicon.ico` 404 console error.
- **assets/index-D6KwYmEC.js**:
  - Replaced all em dashes and en dashes with standard hyphens (`-`) and removed leftover `build/RS41ng.bin` example text.
  - **Step 01 (Hardware)**: Converted board selection cards to keyboard-accessible `div[role="button"]` with dynamic `aria-pressed` and made the photo Enlarge trigger a real `<button type="button">` with `aria-label`.
  - **Step 02 (Configure)**:
    - Reordered `Callsign & Basics` to the top of Settings and implemented sequential visible section numbering (`01`, `02`, `03`, `04`...) instead of skipped `_order` numbers.
    - Made the `N0CALL` required badge a clickable button that scrolls to and focuses `#field-callsign`, and added auto-uppercasing for `CALLSIGN`.
    - Updated `PresetSelector` to a 3-column grid (`lg:grid-cols-3`) on desktop so the 9 RS41 presets form a balanced 3x3 layout.
    - Added live MHz readout next to `Hz` in `FrequencyField` (e.g. `Hz (438.4 MHz)`).
    - Added quick-select `.bench-chip` buttons for `RADIO_SI4032_TX_POWER` and `APRS_SSID`.
  - **Step 03 (Firmware)**: Loaded `firmware/manifest.json` on mount for real version/size display, computed `Modes` dynamically from `tx_modes`, clarified the action as `Load for flashing` / `Reload firmware`, and added a `Save .bin` download link.
  - **Step 04 (Flash)**: Added a one-click `Load prebuilt firmware` button inside `FilePicker` when no binary is selected yet.
- **assets/index-F0oxEeq-.css**: Fixed mobile sticky `.bench-actions` alignment/padding to sit flush with `.sheet` and added `.bench-chip` styles.

### Verification
- `node --check assets/index-D6KwYmEC.js`: passed with exit code 0.
- Headless Chromium (Playwright) across desktop (`1440x900`) and mobile (`390x844`): verified zero console/page errors, zero horizontal overflow, sequential section headings, auto-uppercase callsign, TX power chips, live MHz readout, dynamic firmware modes/version, and preloaded `rs41.bin` in Flash step.

## 2026-12-03: Unslop Visual & Typography Redesign

### Direction
- **Product**: Browser-based configurator and WebUSB/Web Serial firmware flasher for 9M2PJU STM32 APRS Tracker radiosondes (RS41 and DFM-17).
- **Character**: Exact, calm, tactile.
- **World**: RF workbench and field calibration sheet (Light Warm paper/ink ramp, matte hardware PCBs, ember signal accent).
- **Moments**: Hardware board identification cards with PCB photography and live codeplug summary & flash progress meter.
- **Signature**: Crisp 6px `#b23a21` status dot marking active board and primary actions.

### Passes Applied
- **Spacing & Layout**: Standardized 4px scale (`20px`/`32px` sheet padding, `16px` panel radius, `12px` card radius, `8px` control/button radius, `6px` chip/stamp radius), quiet 9% opacity hairlines, and soft neutral elevation (`0 1px 2px rgba(31,27,22,.04), 0 8px 24px rgba(31,27,22,.05)`) replacing hard 5px offset shadows and 2px wireframe boxes.
- **Color & Semantics**: Adopted Light Warm neutral ramp (`#f7f4ee` background, `#fdfbf7` surface, `#1f1b16` ink, `#5e554a` secondary, `#7b7266` muted) with `#b23a21` single accent and `--moss` (`#15803d`) reserved strictly for semantic ready/verified states.
- **Type & Copy**: Unified sans-serif headings (weight 500) + `tabular-nums` monospace figures; converted tracked uppercase labels (`STEP 01 / HARDWARE`, `BENCH CHECK`, `CONFIGURE · FLASH · VERIFY`, etc.) to sentence case.
- **Motion**: Unified `150ms cubic-bezier(0.22, 1, 0.36, 1)` transitions and removed `animate-pulse` on non-live indicators.
- **Verification**: `node --check assets/index-D6KwYmEC.js` passed; Playwright verification across desktop (`1440x900`) and mobile (`390x844`) passed with 0 console/page errors.

## 2026-12-03: Cloudflare Pages Deployment

- Identified that `stm32aprs` on Cloudflare Pages (`stm32aprs.hamradio.my`) uses Direct Upload rather than GitHub integration.
- Deployed via `wrangler pages deploy . --project-name=stm32aprs --branch=main` (deployment URL: `https://b20dc376.stm32aprs.pages.dev`).
- Verified `https://stm32aprs.hamradio.my/` serves the updated `index.html` and `assets/index-D6KwYmEC.js` (`Step 1 of 4`).

## 2026-12-03: Automatic GitHub Actions Deploy

- Added `.github/workflows/deploy-pages.yml` to automatically deploy `main` pushes (and manual `workflow_dispatch`) to Cloudflare Pages (`stm32aprs`).
- Configured `CLOUDFLARE_EMAIL`, `CLOUDFLARE_API_KEY`, and `CLOUDFLARE_ACCOUNT_ID` as GitHub repository secrets.

## 2026-12-03: One-Page Web Flasher Redesign

- Converted the 4-step wizard (`Hardware` -> `Configure` -> `Firmware` -> `Flash`) into a single cohesive one-page web flasher (`#sec-board`, `#sec-configure`, `#sec-flash`) with section jump links (`01 Board`, `02 Configure`, `03 Firmware & Flash`).
- Defaulted to `RS41` on load and auto-loaded + SHA-256 verified the matching prebuilt `.bin` on load and on board switch.
- Live-updated the masthead with the active callsign and APRS frequency.
- Removed redundant wizard `Back` / `Next` bars and the `Already have a firmware binary?` banner.
- Verified in headless Chromium (`1440x900` & `390x844`) with 0 console/page errors and 0 mobile horizontal overflow.
- Updated masthead to show the tocall (`APRPJU`) instead of `N0CALL` until a user call sign is entered.

## 2026-12-03: Dark Warm Unslop Theme

- Switched the one-page web flasher to the Dark Warm ramp (`#12110f` masthead/footer, `#161513` background, `#1c1a18` sheet/cards, `#262421` raised inputs/controls, `#efe9de` primary text, `#aaa398` secondary, `#8a847a` muted, 8% opacity hairlines).
- Added subtle `inset 0 1px 0` top highlights on dark buttons and active cards instead of drop shadows or glows, with `#c44429` / `#e57358` ember accent and `#4cc38a` semantic moss green.
- Updated inline SVG favicon in `index.html` to match the dark theme.
- Verified in headless Chromium (`1440x900` and `390x844`) with 0 console/page errors and 0 mobile horizontal overflow.
- Added cache-busting query string (`?v=20261204`) to JS/CSS asset URLs in `index.html` so browsers bypass the 186-day `max-age` cache on unchanged Vite filenames.
- Updated default APRS Comment and `APRS Comment Messages` from `APRS tracker` to `9M2PJU STM32 APRS Tracker`, and synced `aprs.messages[0]` edits to `aprs.comment` (max 47 chars) so Simple-mode edits write to the runtime codeplug.
- Bumped asset cache-buster to `?v=20261204b` in `index.html`.
