# Qattous SM — Project Handover

**Last updated:** 2026-12-15
**Web app:** live (Liquid Glass design + Reports tab) · **APK:** v2.1.0 (versionCode 3)
**Owner:** Qattous Group (La Familia stores + warehouse `W0001`)
**Workspace:** `C:\Users\AhmadAlFasfous\OneDrive - Qattous Group\Desktop\Automations\WH aPP`

> This file replaces the 2026-11-25 handover. `ARCHITECTURE_AND_FILES.md` and `OPERATIONS_AND_APK_GUIDE.md` describe the old PC-publishing setup and are out of date. For moving to a new PC, read `RESTORE.md`.

---

## 1. What the app does

Qattous SM is a bilingual (Arabic / English) stock lookup for staff phones, Android PDAs (hardware scanner) and desktop browsers. It does these things:
- **Lookup:** scan or type an item code, barcode, model / ART NO, bin or transfer order, and see the quantity per store, the warehouse quantity and the bin locations.
- **Product photos:** shown for every item, barcode and model result.
- **Views:** cards, or a **wide table** (one row per barcode, stores across the columns, WH quantity and locations).
- **Excel export:** the wide table, an item, or a server report. On phones it goes out through the share sheet (WhatsApp etc.).
- **Accounts:** permissions (`manage_data`, `manage_users`). Each user can change their own password (10+ characters). The admin can reset a forgotten one, and the user must change it at next sign-in.
- **Reports (section 4):** Sales Velocity, warehouse → stores distribution, store → store transfer, each with an Excel export in the laptop layout with photos.
- **Updating data:** any account with `manage_data` can update from any device. It uploads the Excel sheets in the app, and the cloud rebuilds and publishes to everyone in about 30 s.

The business logic was not changed by the redesigns: lookups, the data model and the reports are the same.

---

## 2. Links

| What | Where |
|---|---|
| Web app (same as the APK) | https://ahmadalfasfous89-hue.github.io/qattous-wh-app/ |
| APK download | https://ahmadalfasfous89-hue.github.io/qattous-wh-app/Qattous_Stock_Management_App.apk (QR: `Qattous_SM_APK_QR.png`) |
| Liquid Glass demo page | https://ahmadalfasfous89-hue.github.io/qattous-wh-app/prototype/liquid-glass.html |
| Photos site | https://ahmadalfasfous89-hue.github.io/qattous-wh-images/ |
| Gateway (Cloudflare Worker) | https://qattous-sm.ahmadalfasfous89.workers.dev (`/health` to check it) |
| Local PC server (optional) | http://localhost:8900 (`Run_Qattous_App.bat`) |

---

## 3. Architecture (four layers + backup)

```
Phone / PDA / browser ──loads──► GitHub Pages: qattous-wh-app (index.html, data_bundle.json, users_bundle.json)
        │                                   ▲ published by Actions
        │ upload sheets / user changes      │
        ▼                                   │
Cloudflare Worker (qattous-sm) ──commits──► private repo qattous-wh-data ──GitHub Actions──► builds bundles
        │
Photos ◄── GitHub Pages: qattous-wh-images (WebP + index.json)
```

| Layer | Repo / place | Local folder | What a change there takes |
|---|---|---|---|
| **App UI** | `qattous-wh-app` (public, Pages) | project root | Push `index.html`. Live on every device in about 1 min, **APK included** (the WebView loads Pages with no cache). |
| **Cloud build** | `qattous-wh-data` (private) | `cloud_pipeline/` | Push. Actions rebuilds and publishes the bundles. Always `git pull --rebase` first, because the app commits here too. |
| **Gateway** | Cloudflare Worker `qattous-sm` | source `cloud_pipeline/worker.js` | No Node on the PC: paste the code in the Cloudflare editor (Ctrl+A, Ctrl+V, Deploy). |
| **Photos** | `qattous-wh-images` (public, Pages) | `images_web/` | `Update_Photos.bat` (build plus push). |
| **APK** | file in `qattous-wh-app` | `build_apk.py`, `android_apk_build/` | A reinstall is needed **only** for native changes. |
| **Backup** | `qattous-sm-backup` (private) | `pc_backup/` | `Backup_To_GitHub.bat`. |

The PC **no longer publishes**: the flag file `CLOUD_PIPELINE_ON` makes `cloud_sync.push_to_github` refuse. `Update_Cloud_GitHub.bat` is legacy.

### 3.1 Cloud build (`qattous-wh-data`)
- **Inputs:** `sheets/*.xlsx`, the latest file of each type. All five are required:
  - `Retail Item List`
  - `AL Najma Item Variant Registration`
  - `Item Variant Inv. By Location`
  - `Bin Contents`
  - `Al Najma Transfer Line`
- **Users:** `users.json` (password hashes only).
- **Build steps:** `ci_build.py` uses copies of `db_engine.py` and `cloud_sync.py` (env `QSM_BASE_DIR`, `QSM_DB_PATH`, `QSM_OUT_DIR`).
- **Workflow:** `.github/workflows/build.yml`. Triggered on every push to `main` (no paths filter, so re-uploading an identical file still completes) and on `workflow_dispatch`.
  - TZ `Asia/Amman`, uv installer.
  - Concurrency group.
  - `actions/cache` keeps `build.db`, keyed on the Retail and Registration file hashes (`MASTER_CACHE_HIT` skips re-reading the two big master sheets).
- **Publishing:** pushes `data_bundle.json` and `users_bundle.json` to the public repo, with a retry loop.
- **Secret:** `PUBLIC_REPO_TOKEN`.
- **Copies kept in sync:** if you change `db_engine.py` or `cloud_sync.py` in the root, copy them into `cloud_pipeline/` as well.

### 3.2 Gateway (`worker.js`)
- **Auth headers:** `X-QSM-User`, `X-QSM-Pass`, `X-QSM-Session`.
- **Sessions:** 30-day HMAC sessions, with the key derived from `GITHUB_TOKEN`. A session embeds part of the password hash, so a password change or reset signs the user out everywhere.
- **Rate limit:** 8 failed attempts per 15 min.
- **Password length:** `MIN_PASSWORD = 10`.
- **Endpoints:**
  - Status: `/health`, `/me`
  - Sheet upload and build: `/blob` (streams into the git blobs API), `/commit-sheets`, `/run`
  - Users: `/users`, `/users/save`, `/users/reset`, `/users/delete`
  - Velocity report: `/velocity/meta`, `/velocity/section`, `/velocity/commit`
  - Weekly report: `/weekly/report?sec=`, `/weekly/cost?sec=` (see 4.5)
  - Notifications: `/notify/list`, `/notify/read`, `/notify/send`, `/notify/delete` (see 4.6)
  - Item photos: `/photos/list`, `/photos/wait`, `/photos/add`, `/photos/review`, `/photos/delete`, public `/photos/img/<item>.jpg` (see 4.9)
- **Username-only reads:** `/velocity/meta`, `/velocity/section`, `/weekly/report`, `/notify/list` (GET) and `/notify/read` (POST) need only `X-QSM-User`; section permissions still apply. Everything else needs the password or a valid session.
- **Deploy:** the Worker is not deployed by git. After changing `cloud_pipeline/worker.js`, paste the whole file into the Cloudflare editor (Workers → `qattous-sm` → Edit code) and press Deploy.
- **Secret:** `GITHUB_TOKEN`. It's the same fine-grained PAT as `PUBLIC_REPO_TOKEN` and covers both repos (Contents RW, Actions Read).

### 3.3 Passwords
- **Hash:** `"s1:" + sha256("qattous-sm|" + password)`, the same in Python (`cloud_sync.password_hash`), JS (`hashSecret` plus the pure-JS `sha256Hex` fallback) and the Worker.
- **Bundle contents:** `users_bundle.json` carries `pw_hash` and `must_change`, never plaintext.
- **In the browser:** the gateway password stays in memory only. The session token is in localStorage `qattous_gw_session`, so users aren't asked for the password after every upload.

### 3.4 Photos
- **Builder:** `build_images.py` converts photos to WebP (600 px, q72) into `images_web/` and writes `index.json`. It prunes photos removed from the sources (manifest `images_web/sources.json`).
- **Sources, in priority order (first one wins):**
  1. `..\Image All Years\ALL Years Images - Compressed 2000px`: main photos, `I…` names.
  2. `images/`: colour photos named `612…-A`. The `-A` and the last two digits are stripped, and an `I` is added.
- **Online names:** `I<item>.webp` (main) and `I<item>-<cc>.webp` (colour). Barcode = 11-digit item + 2-digit colour + size.
- **Coverage (2026-12):** 7,673 items, 13,369 files, about 103 MB.

### 3.5 APK (`build_apk.py`)
- **What it is:** a WebView shell around the Pages URL. APP_VERSION `2.1.0`, code 3.
- **Native bridge:** `AndroidBridge.shareBase64File`, `saveBase64File`, `openExternalUrl`, plus a `ShareProvider` (authority `com.qattousgroup.warehouse.share`).
- **Build note:** javac needs `-encoding UTF-8` (Arabic strings).
- **Signing key:** `qattous_release.jks`. It's backed up in the private backup repo, and its password is inside `build_apk.py`. **Never replace the key**: without it, updates can't install over the existing APK.
- **When you bump the version:** update `version.json` as well.

---

## 4. Key code map (`index.html`)

| Area | Functions / ids |
|---|---|
| Data loading | `fetchBundle`, `refreshInFlight` (single download), `updateSyncStatus` + `#dataBanner` (stale / offline) |
| Lookup | `findKey`, scanner-burst auto-enter, `getModelIndex` / `findModelItems` (ART NO col 4, model col 6), `renderEmptyState` (recent scans), `renderNotFound` |
| Wide view | `resultViewMode` (`qattous_view`), `wideBarcodesFor`, `buildWideRow`, `buildWideModel`, `buildWideTableHtml`, `renderWideView`, `exportWideExcel` |
| Export / share | `offerExport`, `#exportSheet`, `shareExportFile` (native bridge → `navigator.share` → old-APK hint), `saveExportFile`, `exportItemExcel`, `exportServerReport` |
| Gateway / upload | `GATEWAY_URL`, `gw()`, `ensureGatewayAuth`, `primeGatewaySession`, `uploadSheetsToCloud`, `waitForCloudBuild` (polls; stops waiting after 75 s if no run starts) |
| Users | `authenticateUser` (PC server, then cloud fallback), `restoreSession`, `syncCurrentUserFromCloud`, `changeOwnPassword`, `resetUserPassword`, `renderUsersTable`, `cloudUserWrite` |
| Photos | `IMG_BASE`, `loadImageIndex`, `photoUrl`, `attachPhotos`, `openPhoto` (lightbox), `.desk-photo-row` |
| Liquid Glass | "V3 LIQUID GLASS" CSS block before `</style>`; SVG filter `#qsmGlass`; `html.solid` / `html.dark` (localStorage `qattous_solid` / `qattous_dark`, applied by a head script before paint); `toggleDisplayPref`; `#loginWall` |

**Design:**
- Brand colours: bronze `#906f49` / `#745736`, warm background `#f7f5f2`.
- **Reduce transparency** switches on automatically when the browser can't blur, or the device has 4 or fewer cores and 3 GB or less RAM.
- Prototypes are in `design/` (local only).

---

### 4.0 Reports hub (added 2026-12-15)
The "التقارير" tab in the bottom bar opens three reports: Sales Velocity (4.1), Warehouse → stores distribution (4.2) and Store → store transfer (4.3).

**Transfers need the cost permission (2026-12-23):** 4.2, 4.3, the "top-priority stores" button on an item opened from Sales Velocity, and the old distribution page all check `canTransfer()` (= `weekly_cost`). `generate_reports` now only gives the item Excel on the scan screen.

### 4.1 Sales Velocity report (added 2026-12-15)
- **Screen:** Reports, then "سرعة البيع". Tabs: رجالي، نسائي، أحذية وشنط، أطفال.
- **Permissions:** `velocity_men` / `velocity_women` / `velocity_kids`, one per section, ticked in the Users tab. The admin preset has all three.
- **Shoes, bags & belts tab ("أحذية وشنط"):**
  - No separate file or permission: it comes inside the Women file and uses `velocity_women`. The Worker didn't change.
  - The app splits it by item code: family `13` (footwear) or `14` (bags & belts) at code positions 7–8, e.g. `I62262130…`, `I62262140…` (`velIsShoe`, `VEL_SRC`). Those items are kept out of the نسائي tab.
- **Scope:** every La Familia item of season `2620` (Men, Women incl. shoes/bags, Kids; Teens count as Kids), plus items first received after the base period.
- **Excel:** `velExportExcel` writes the laptop layout ("Details Color & Size" + "Details with Color"), with a photo per item, a Total row per item and formulas. File name `Updated_<section>_Sales_Velocity_<dd-mm-yyyy>_With_Images.xlsx`.
- **Data stays private:**
  - The numbers are never in the public bundle.
  - The cloud build (`cloud_pipeline/velocity_build.py`) writes `meta.json` and `Men/Women/Kids.json` to the private branch `velocity-out`.
  - The Worker streams each section only to accounts with that section's permission (`/velocity/meta`, `/velocity/section`).
- **Inputs** (private repo `velocity/`):
  - `base.json`: weeks 1–17 imported from the old Excel reports.
  - `sales/<week_start>.json`: weekly sales, uploaded from the app.
  - `ledger.json`: Item Ledger, uploaded only now and then.
  - `received_fixed.json`: fixed Received for the I6126 items, taken from the weekly "Done" files.
  - `history_extra.json`: weekly history for season items the old Excel reports missed (mainly Women shoes/bags/belts). Built with `cloud_pipeline/make_velocity_history.py extra <Transaction Sales files>`; it never reads customer columns.
- **Week files from the PC:** `make_velocity_history.py week <sales.xlsx>` writes `velocity/sales/<week_start>.json` for full 7-day weeks (used to rebuild week 13, which the old Excel had as a copy of week 14).
- **Check after any change:** section totals must match the weekly "Done" files (`Weekly Report\<date>\Main Folder\Done`).
- **Upload:** a `manage_data` account drops `Transaction Sales Entries*.xlsx` and/or `Item Ledger Entries*.xlsx` in the Update tab.
  - The app reads the file on the device and uploads only barcode/store/qty/date (customer data never leaves the phone).
  - The week (Sun–Sat, week 1 = 16-Aug-2026) comes from the dates in the file. Re-uploading a week replaces it.
- **Received rules:**
  - Ledger net quantity per barcode, through the variant registration.
  - I6126 items use their fixed value, spread over barcodes by sold + stock (shown as an estimate).
  - An item sold more than it received is listed under "مراجعة المستلم".

### 4.2 Warehouse (Sahab W0001) → stores distribution (added 2026-12-15)
- **Screen:** Reports, then "ترانسفير من المستودع للمحلات" (`openWhDist`, overlay `#wdView`).
- **Logic:** a JS port of the owner's `series_distribution.py`, phases 1–3 only (warehouse → stores; no store → store here). `wdCompute`.
  - Stores and series (`WD_STORES`): Avenue Mall 3, Mecca Mall 3, Khalda 2, Tabarbour 2, Marj Al Hamam 2, Irbid 2, Zarqa 2.
  - `WD_WH_ONLY`: vendor items that stay in the warehouse.
  - Incoming transfers count as stock; bins are attached for picking.
- **Checked:** same results as the Python script on the same data (order, after, bins: 0 differences).
- **Excel:** `Warehouse_Distribution_<date>.xlsx`: Distribution, Summary, From Warehouse (with photos), Transfers Added, Series Plan.

### 4.3 Store → store transfer (added 2026-12-15)
- **Screen:** Reports, then "ترانسفير من المحلات للمحلات" (`openTransfer`, `trCompute`). Choose section (Men/Women/Kids) and one or more seasons.
- **Rules:** fill missing sizes by store priority; the warehouse first (max 2), then the richest lower-priority store. Online is counted with Avenue.
- **Excel:** one "From <store>" sheet per source with the laptop columns and a photo, plus a Summary.

### 4.4 Excel exports (all, 2026-12-15)
- Every export matches the owner's laptop files and includes photos. ExcelJS 4.4.0 is loaded on demand (`trLoadExcelJS`).
- Shared helpers: `xlPhoto`, `xlLoadPhotos`, `xlPutPhoto`, `xlSave`, `xlHeader`, `xlFill`. Photos are per item + colour (`photoUrl(item, barcode)`), drawn as JPEG.
- Also styled: series report (`exportReportExcelStyled`), scan wide table (`exportWideExcel`), any table (`exportTableStyled`). Each falls back to the old plain export on error.

### 4.5 Weekly FW26 report (added 2026-12-16)

- **Women's shoes, bags & belts are their own section in every report (2026-12-22).** App key `Shoes`, permission and data file stay `Women`. Rule: `isShoesItem()` in index.html (12-character codes: family 13 / 14; longer codes: the description). Same rule in `slow_build.py` (`report_sec`) and, by department, in `publish_weekly.py` (`app_section`).
- **Screen:** Reports, then "التقرير الأسبوعي" (`openWeekly`, overlay `#wrView`). Tabs: Summary / Weeks / Items, with filters for section, country and supplier.
- **Where the numbers come from:** the laptop builds the report (`Weekly Report\<date>\WeeklyFW.py`), then `Weekly Report\Publish_Weekly_To_App.bat` runs `cloud_pipeline/publish_weekly.py`. It reads the Final summary and the Done files and force-pushes per-section JSON to the private branch `weekly-out` (a temp repo; `main` is never touched). `--dry` writes the same files to `cloud_pipeline/out/weekly/` (gitignored) without sending.
- **Files per section** (`Women`, `Men`, `Kids`, `YIWU`):
  - `report_<Sec>.json`: quantities only (received, sold, stock, Full/BF/Sale pieces, history of pieces).
  - `cost_<Sec>.json`: costs **and all JOD sales** (`amt`, `amtFull`, `amtBf`, `amtSale`, history `<Sec>_amt`), same row order as the report file. `publish_weekly.py` stops if any cost or `amt*` field reaches a report file.
- **Permissions:** `weekly_women` / `weekly_men` / `weekly_kids` / `weekly_yiwu` (one per section) and `weekly_cost` (costs, JOD sales, break-even). The Worker enforces them; `/weekly/cost` also needs the password or a session.
- **App rules:**
  - Stock on hand = Received − Sold (`publish_weekly.py`), so the app matches the laptop Final summary. Item status: sell-out = sold / (sold + stock); Strong ≥10%, Normal 5–10%, Slow 2–5%, Dead <2%; Top 10 per section.
  - JOD sales are merged into the rows only after the cost files load (`wrLoadCost`); without `weekly_cost` they are not shown anywhere, including the Excel export.
  - Costs load automatically when the device already has a session; otherwise the "اعرض التكاليف" button asks for the password.
  - **Break-even:** BE = sales reach the packing-list cost (`T.Cost Po`, what is actually paid); **Double BE** = 2 × that cost. % = sales ÷ cost (100% = BE, 200% = Double BE). Shown as a scale (`wrBeLine`): 0–300% of cost, marks "BE" at 1/3 and "Double BE" at 2/3, dot = the item; words بعيد / قريب / ✓ وصل BE / ✓ دبل BE (`wrBeState`). Item card and sorts closest/furthest (`wrBeItem`, `wrBeCard`). Excel: Break Even, Break Even %, Left to BE, Double BE, Left to Double BE.
  - **Fabric & Cut (Kids):** `cloud_pipeline/ref/<Sec>_FW26_Models_Fabric_Cut.xlsx` (Item Model | Picture | Fabric | Cut), joined on ART NO.. by `publish_weekly.py`. Names are unified there (`FABRIC_NAME`, `CUT_NAME`); the sheet wording is kept as `fabSrc` when it adds mill/code/composition. New names are printed as "[i] New fabric/cut names" on publish. Shown in the item sheet, search and the Excel export.
- **YIWU photos:** the Done_YIWU file holds in-cell pictures; `cloud_pipeline/yiwu_photos.py` (called by the publisher) saves new ones to `images/` and pushes the photo site. Only items with no photo get one.
- **WeeklyFW.py** (laptop) writes Qty on hand = Received − Sold and Sell Out % = Sold ÷ Received per cell (block formula writes skip rows hidden by an AutoFilter).

### 4.6 In-app notifications (added 2026-12-16)
- **Who:** only `manage_users` accounts send and withdraw (checked by the Worker, strong password or session). Every signed-in account gets a bell in the header (`#ntBell`).
- **Storage:** private repo, branch `notices`, file `notices.json` (not `main`, so sending never starts the cloud build). Each notice: id, title (≤60), body (≤400), important flag, time, expiry (day / week / month), sender, label, recipient usernames, readers. Expired ones are dropped on the next write; at most 200 kept.
- **Recipients:** all active accounts, chosen accounts, or by permission group (weekly / velocity / reports / data), resolved to usernames when sent. The sender is never a recipient.
- **App:** `ntStart` / `ntStop` (sign-in / logout), `ntFetch` (on start, on return to the app, every 2 min), inbox / compose / sent tabs (`ntBody`), important notices show a pop-up until "تمام" (`ntPopNext`), read state sent with `/notify/read`. Admin sees "read by x of y" and can withdraw.
- Notices arrive when the app is open; there is no phone push notification.

### 4.7 Automatic app update (added 2026-12-16)
- The APK keeps the page alive in the background, so new versions used to need a full close.
- On return after 30 s or more, the page asks the site for its version (HEAD, ETag / Last-Modified). If it changed: reload at once and return to the same screen (`qsm_update_view`), or show a "tap to update" bar while a dialog is open. While in use it checks every 15 min and only shows the bar. Code: `qsmCheckUpdate`.

### 4.8 360° photos (added 2026-12-16)
- Source: turnaround sheets made by Antigravity (built-in image tool, free quota of about 5–8 a window) in `design/3d/sheets/<item>-<cc>_sheet.png` (4×3 = 12 angles, 4×2 = 8), queue and progress in `design/3d/queue_2620.csv` (ranked by sales). Prompt: `design/3d/ANTIGRAVITY_360_PROMPT.md`.
- `build_360.py` (run by `Update_Photos.bat`) cuts each sheet into one strip `images_web/360/<item>-<cc>.webp` (480×640 per angle, same scale for all angles, ~50 KB) and writes `images_web/360/index.json` `{key: angles}`.
- App: `p360(url)` finds the 360° for a photo (same item + colour, or for a main photo the item's first 360° colour). A "360°" badge (`b360`) shows on photos in scan/availability, velocity and the weekly report. `openPhoto` opens the viewer `open360` instead of the plain photo: it turns only when dragged (no auto-spin, user decision), front / side / back buttons, angle dots, and a "الصورة" switch back to the original photo.

### 4.9 Item photos added from the app (added 2026-12-22)
- **Scope:** only items of the weekly reports (`info.json` items, `II_MAP` entries with `wk`) that have no photo in `qattous-wh-images`. The Worker checks both again.
- **Permissions:** `add_photo` (button on the scan result, list of items without a photo) and `photo_direct` (published without review). `manage_users` reviews, refuses with a reason and deletes; its own photos publish at once.
- **Storage:** private repo, branch `photos` (never `main`, so no cloud build): `photos.json` (one entry per item: state, colour, user, time, version), `ok/<item>.jpg` (published), `wait/<item>.jpg` (not public). Each change is one commit, retried on a conflict.
- **App:** block "ITEM PHOTOS ADDED FROM THE APP" (`AP`, `ap*`). `photoUrl` falls back to these photos, so reports and Excel exports show them; our own photo wins as soon as it exists. Who added a photo (blue "يوزر" badge, source line, list "من اليوزرات") reaches the admin only.
- The Android app's file chooser cannot open the camera, so there the camera opens inside the sheet (`apCam`).
- The laptop Excel reports use the laptop photo folders and do not contain these photos.


### 4.10 Shared store-employee permissions (added 2026-12-23)
- In the user editor, an account tied to a store shows 6 lines (`STORE_SET` in index.html) instead of the full permission list; the full list opens on request.
- Saved as the same single permission keys, so the Worker and the other screens are unchanged. Changing `STORE_SET` does not update existing accounts: update them in the private `users.json` too.
- The users list shows one tag for the set, plus a tag for each extra or missing permission.

### 4.11 Physical count sessions check (added 2026-12-24)
- **Who:** `manage_users` accounts that are not tied to a store (`canCount()`); the Worker checks the same on `/counts/*`. Store accounts never see it (user decision).
- **Input:** the "Kapyöd Scans" export, dropped in the normal upload box. `cncTake` recognises it (file name, or a `Phys. Inv. Session` column), reads it on the device and never sends it as a stock sheet. The store comes from `Location Code`; several stores in one sheet are checked separately.
- **Checks (`cncAggregate`, `cncAnalyze`):** the session serial is the last number of the session name. Series (store / warehouse / queue) are detected from the numbers in the sheet, because the ranges change with every count. Missing numbers, sessions with more than one user, duplicate numbers, stray numbers. A gap whose previous session was still being scanned in the last 15 minutes of the sheet is "not arrived yet", not missing.
- **Type guess:** WH in the name = warehouse; 3000s = queue; without WH, the series that started first = warehouse. Type and from / to can be changed on the screen and are saved.
- **User by day (`cncDays`):** sessions, scans and pieces per user per calendar date, from the scan time; a session that passes midnight counts in both dates. Sheets saved before this was added need to be uploaded again.
- **Excel:** Serial Summary (from / to / missing per place), Serial From-To (runs in order), Missing, Users by Day, Users Total, More than one user, Duplicates, All sessions.
- **Storage:** private repo, branch `counts` (never `main`): `index.json` (summary per store) and `<store>.json` (last sheet). An older sheet never replaces a newer one.

---

### 4.12 Device model in the activity log (added 2026-12-24)
- Worker `devOf()` builds the device text: PDA + brand + model, phone + model, iPhone, or laptop, then app/web. PDA brands are matched in `PDA_MODELS`; add a line there when a new terminal shows up as a plain phone model.
- The APK gives the model in its User-Agent. Chrome on Android hides it, so the app sends it as `?dm=` (`withDev()`). Older log rows keep the old text.

## 5. Daily operations

- **Update stock data:** sign in with a `manage_data` account → upload the Excel files → wait for "published" (about 30 s with the cache, longer when the master sheets change).
- **Add or change users:** Users tab (needs `manage_users`). Forgotten password: use the reset button and pass the temporary password to the user, who must change it at sign-in.
- **New photos / new 360° sheets:** drop them into the source folders (360°: Antigravity saves to `design/3d/sheets`) → `Update_Photos.bat`.
- **Back up PC-only files:** `Backup_To_GitHub.bat`.
- **Local PC server:** `Run_Qattous_App.bat` (optional; the cloud doesn't need the PC).
- **Weekly report:** run the report on the laptop, then `Weekly Report\Publish_Weekly_To_App.bat`. Phones get it on the next open.
- **Send a notification:** bell → "إرسال إشعار" (admin only).

---

## 6. Deadlines and known issues

- **GitHub PAT expires around 11/2027.** Create a new one with the same scope and put it in both places: the `PUBLIC_REPO_TOKEN` secret (in `qattous-wh-data`) and the Worker `GITHUB_TOKEN` secret.
- **Old plaintext passwords are in the public repo's git history** (from before hashing). Recommended: reset or change every user's password.
- **Dark mode:** the old desktop cards-view tables look plainer than the rest of the app.
- **Liquid Glass on real hardware:** not yet checked on a real phone or PDA. If it's slow, tune the auto-solid rules.
- **iPhone:** the web app works from Safari (Share → Add to Home Screen), except camera barcode scanning: Safari has no `BarcodeDetector`. Typing the code works. A fallback scanner library was offered but not built yet.
- **Ownership of the hosting:** the GitHub and Cloudflare accounts are in the owner's personal name, not the company's.
- **Not built (by decision):** the replacement report. Admin reports wait until the user sends the report code.

## 7. Future idea (not started)

Replace the Excel sheets with a Microsoft Dynamics API:
- A scheduled cloud build every ~3 h pulls stock and bin locations into the same `data_bundle.json`. Screens never call the API.
- An optional live lookup for filtered items (item variant by location) goes through the Worker and shows in the same wide view, marked "live", up to about 50 items per request.
- **Needs from IT:**
  - Entra App Registration (read-only), Tenant ID, Client ID and Secret.
  - Dynamics environment URL.
  - Confirmation of the entity names.

---

## 8. Rules for whoever works on this next

- Pick the lowest layer that fits (section 3). Most changes are only `index.html`.
- **Secrets:**
  - Never commit secrets to the public repo.
  - `users.json` holds hashes only.
  - Tokens live only in GitHub and Cloudflare secrets.
- **UI work:** make a prototype first, then wait for approval, then implement, then do visual QA (owner's workflow).
- **Before pushing:**
  - `cloud_pipeline/`: always `git pull --rebase`.
  - Public repo: retry if the push races with a cloud build.
