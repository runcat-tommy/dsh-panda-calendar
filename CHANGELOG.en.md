# Changelog

All notable changes to **dsh-panda-calendar** are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-23

### Release

- npm: `dsh-panda-calendar@2.0.0`
- GitHub: https://github.com/runcat-tommy/dsh-panda-calendar

### Changed
- **DeepSeek Harness 0.3 support**: added `engines.dsh: ^0.3.0-rc.4` and aligned the four client host peers.
- Verified the browser bundle on the DSH 0.3.0-rc.4 React 19 runtime and corrected the footer version constant so it follows `package.json` (`2.0.0`).
- Both READMEs now state DSH `0.3.0-rc.4` or newer. 2.0.0 drops the 0.1.x / 0.2.x support claims.

## [1.2.4] - 2026-09-11

### Changed

- **The on-this-day expand/collapse control is now a prominent solid primary button**: it used to be an 11px brand-tinted outlined pill (`border-radius: 999px`, `padding: 3px 11px`), and in the **monochrome host theme** — where `--dsw-alias-brand-primary` and the body text colour both resolve to near-black — it read as small print sitting next to the title, which is how it was reported ("the expand/collapse button is not obvious enough"). It now shares the timestamp card's primary-action treatment: solid fill (`--dsw-alias-button-primary-fill`), 8px corners, a `0 2px 8px` shadow, a 13px/600 label and `8px 14px` padding — brightening and lifting on hover, sinking on press, outlining on keyboard focus. Both states are affected: "Show all N ▾" collapsed and "Collapse ▴" open.
  - Collapsed-state behaviour is **unchanged**: it already showed the first entry as a preview with the "first entry · click to expand" hint, so this release addresses only the "control is not obvious enough" half of the report.

### Tests

- The suite grew from 87 to **88 tests**: a new "the on-this-day toggle reads as a prominent action" case asserts it is a real `<button>` starting at `aria-expanded="false"`, and that its CSS uses a solid fill, a shadow, 600 weight and 8px corners (**no longer a 999px pill**), with a label of at least 13px and padding of at least 8px/14px — so it cannot silently regress to flat small print.

### Release

- v1.2.4 released: code pushed to GitHub + `v1.2.4` published on npm (a UI-detail patch release; the npm page keeps the Chinese README, so no README swap was needed).

## [1.2.3] - 2026-09-11

### Changed

- **The "Now" shortcut is now the card's primary action**: it used to be a flat, transparent outlined chip (the same look as the Auto / Seconds / Milliseconds unit pills), which was easy to miss. It is now a **solid primary button**: 🕒 clock icon, 13px/600 label, 8px corners, solid fill and a `0 2px 8px` shadow (brightens and lifts on hover, sinks on press, outlines on keyboard focus), grown from 24px to 35px tall — clearly bigger than the 24px unit pills beside it. Applies to both directions (to the right of the input in Timestamp → Date, below the date fields in Date → Timestamp).
  - Why not a colour accent: the host theme is **monochrome** — measured live, `--dsw-alias-brand-primary` and `--dsw-alias-button-primary-fill` both resolve to `rgb(15, 17, 21)`, so no saturated accent exists and hierarchy has to come from form (size, weight, icon, elevation). The label contrast measures 18.9:1.

### Tests

- The suite grew from 86 to **87 tests**: a new "the Now button reads as a prominent action" case asserts it is a real `<button>` with a clock icon, solid fill, shadow and 600 weight, and that its font size and padding are deliberately **larger** than the `.pc-city` pills with 8px corners rather than 999px (so it cannot silently regress to the flat style).

### Release

- v1.2.3 released: code pushed to GitHub + `v1.2.3` published on npm (a UI-detail patch release).

## [1.2.2] - 2026-09-11

### Added

- **⏱ Timestamp converter card**: a standalone card below the "City weather" card, computed purely on the client so it **works offline** with no network and no API key.
  - **Timestamp → Date**: paste a number and get the full date & time instantly; 10-digit (seconds) vs 13-digit (milliseconds) values are **auto-detected** and labelled ("detected milliseconds"), or you can pin the unit to Auto / Seconds / Milliseconds; invalid input is reported immediately and the field is flagged in red.
  - **Date → Timestamp**: fill in Y/M/D h:m:s to get both **epoch seconds and milliseconds**, read back in the selected zone for verification (e.g. 2026-09-11 14:33:20 in Beijing/Shanghai → 1789108400 / 1789108400000).
  - **Time-zone selector**: Local / UTC / Beijing–Shanghai / Hong Kong / Taipei / Tokyo / Singapore / New Delhi / Dubai / Moscow / London / Paris–Berlin / New York / Chicago / Los Angeles / Sydney. Offsets come from `Intl.DateTimeFormat`, so **DST applies automatically** (same instant: Shanghai 14:33:20, UTC 06:33:20, New York 02:33:20); wall-clock → epoch uses a two-pass offset correction that survives DST jumps.
  - Results carry the **weekday, UTC offset and ISO 8601 (UTC)** with one-click copy per line (including an `execCommand` fallback); a "Now" button fills the current instant; input and selections persist across tab switches.

### Fixed

- **Wikitext leftovers in the on-this-day text**: markers such as `<ref></ref>` used to reach the UI verbatim (e.g. "…死亡`<ref></ref>`。"). The build script now strips tags and entities uniformly (`<ref>`, `<br>`, `<small>`, HTML comments, `&nbsp;`, …) and the snapshot was regenerated offline: entries containing markup dropped from **16 to 0** across 3257 texts over 366 days.
- **Missing English dictionary key**: `refresh` existed only in the Chinese dictionary (zh 103 keys / en 102 keys); it is now present in both, with new tests guarding full zh/en key parity and non-empty timestamp keys.

### Tests

- The suite grew from 74 to **86 tests**: the timestamp converter (seconds/milliseconds detection and the `1e11` split, Date-range rejection, multi-zone formatting and inverse conversion, 2026 US/EU DST transitions, invalid and empty input, card placement below the weather card, dictionary parity and bilingual zone names) plus on-this-day data hygiene (no markup, no drift between the fixture and the inlined snapshot).

### Docs

- `README.md` / `README.en.md`: new "⏱ Timestamp converter" feature bullet and usage step, plus an updated test-coverage summary.

### Release

- v1.2.2 released: code pushed to GitHub + `v1.2.2` published on npm.

## [1.2.1] - 2026-09-09

### Fixed

- **Live-fetch fallback semantics corrected**: `PandaHistory.fetchHistoryLive` now treats an explicit `fetchImpl: null` as "host has no network capability" — it resolves null and never calls the global fetch; only an absent `fetchImpl` (undefined) falls back to the global fetch (the browser runtime path is unchanged). Previously `null` silently degraded into the global fetch and issued a real request, which made the silent-fallback test depend on network reachability: on CI (Chinese Wikipedia reachable) the real request returned that day's events and the `null` assertion failed, while the sandboxed local environment passed only because the request was rejected instantly.
- **Environment-independent tests**: with the fix the 74 unit tests produce identical results with or without internet access, and the local suite dropped from ~10.7 s to ~0.2 s (no more hidden Wikipedia-request wait).

### Docs

- Preview screenshots replaced with manual captures (`assets/preview-zh.jpg` / `assets/preview-en.jpg`, zh & en), showing the v1.2.0 compact two-column today card with the expanded "📜 On this day" section.

### Release

- Patch release completed: code pushed to GitHub + `v1.2.1` published on npm (CI fix + screenshot refresh).

## [1.2.0] - 2026-09-09

### Added

- **"On this day" history**: the today card gains a collapsible section (📜 On this day) showing ~3 events and 4–6 curated notable births for the date, fully usable on the mainland even offline / when Wikipedia is unreachable.
  - The built-in offline snapshot (366 days incl. 2/29) is generated by `tools/gen-history-data.mjs` from Chinese Wikipedia's editor-curated per-day data (CC BY-SA); text is unified to mainland Simplified Chinese at build time and filtered by a notability whitelist (historical figures first, non-person noise removed).
  - Live enhancement: when the Chinese Wikipedia is reachable it pulls that day's latest events (REST onthisday/selected, 12 h localStorage cache, once per date) and silently falls back to the snapshot on any failure — bare-network mainland users always get the snapshot.
  - Births always come from the whitelisted snapshot (the live birth feed is noisy — it leaks country entries such as "China"/"South Africa" — so it is never consumed at runtime).
- **Release & marketplace compliance**: added `screenshots.json` (storefront screenshot declaration pointing at `assets/preview-*.jpg`) and `CHANGELOG.en.md` (the docs set is now bilingual end to end); added a GitHub Actions `test` workflow that runs the 74 unit tests on every push and PR (zero dependencies, no install step).
- **Short-lived weather cache**: `PandaWeather.fetchWeather` keeps the last 10 minutes of results in localStorage (keyed by rounded lat/lon + forecast days), so re-opening the tab or switching cities does not re-hit the network; the view serves the first load from cache, and the manual refresh forces fresh data.
- **Geo lookups follow the UI language**: `searchCity` / `reverseGeocode` / `locateByIp` / `locateCurrentCity` accept `opts.lang` (default zh, unchanged), and the view passes the active UI language — English UIs now get English city/country names from Open-Meteo / BigDataCloud / ip-api instead of hard-coded Chinese.

### Changed

- **Compact "today" card**: the body is now a two-column grid (large date + lunar info on the left; festival/solar-term tags, holiday/makeup note and action buttons on the right), so wide cards no longer waste the right side; narrow screens (≤560px) collapse back to a single column.
- **Bigger calendar type**: day numbers 14→17px, weekday header 11→12px, lunar/festival sub-labels 10→11px and taller cells (58→68px).
- **Clearer weekend/holiday contrast**: statutory off-days and real weekends (Sat/Sun that are not makeup workdays) get a soft red tint with a bolder day number; makeup workdays (e.g. a compensated Saturday) keep the plain workday look (grey 班 mark, no tint) so they are not misleading.
- **Fixed Saturday/solar-term colors**: switched to the theme's `business` palette that actually exists at runtime (the previously used `state-info-*` variables are undefined in the host theme, so the Saturday blue had never rendered — the direct reason weekends were hard to tell apart from workdays).

### Tests

- Added 7 history tests (74 total): pure snapshot lookup (`historyLookup`/`historyOf`, incl. 2/29 and missing-date null-safety), zh-wiki onthisday payload normalization, live-fetch cache hit / expired refetch / silent failure (429, offline, empty body, no fetch host), and the today-card history-section render integration (skipped when no snapshot is bundled).
- Added 3 tests (67 total): `isRestDayCell` semantics (weekends and statutory off-days are rest, makeup workdays are not), the today card's two-column structure, and rest-day classification over the month grid.
- Added 8 weather tests (64 total): `lang` forwarding with zh defaults unchanged, cache hit without network, expired-entry refetch, `force` bypass, write-back after success, and safe operation without storage.

### Release

- Public release completed: code pushed to GitHub + `v1.2.0` published on npm (the "On this day" history release).

## [1.1.0] - 2026-09-03

### Changed

- README.md / README.en.md: plugin preview screenshots added below the title (`assets/preview-zh.jpg`, `assets/preview-en.jpg`; referenced via GitHub raw URLs so they render on both GitHub and the npm page).
- README.md / README.en.md: a prominent 「简体中文 / English」 language switcher at the top; the repository homepage shows the Chinese edition by default, and the full English text in `README.en.md` is one click away.
- `package.json`: added `repository` (https://github.com/runcat-tommy/dsh-panda-calendar).
- GitHub repository details: description and topics filled in (including `dsh-plugin` and other DSH-plugin ecosystem topics).

### Release

- Public release completed: code pushed to GitHub + `v1.1.0` published on npm (0.1.0 was the initial trial run; this release fills in public-repo metadata and previews before the formal release flow).

## [0.1.0] - 2026-09-03

### Added (M0–M5 implementation complete)

- **Plugin skeleton (M0)**
  - ModuleLoader client bundle (`lib/client.js`, no build step) mirroring dsh-chinese-poetry.
  - `conversation.view` registration: id `panda-calendar`, order `30` (对话 0 / 轨迹 10 / 诗词 20 / 熊猫 30), locale-bound label.
  - No-op node host (`lib/index.js`) + `cordis.patch.yml` + `package.json` `dsh.client` wiring.
  - `npm test` stub suite (eval bundle + stubbed react/fetch/locale/slots, zero network).

- **Calendar core (M1)**
  - Offline lunar engine for **1900–2100** with generated data tables (from lunar-javascript/6tail, MIT) packed into `PANDA_LUNAR_PACK` / `PANDA_TERM_PACK`.
  - Solar↔lunar conversion, leap months, ganzhi year (春节 boundary) / month (节气 boundary) / day, zodiac, 24 solar terms, Chinese day names.
  - Validated day-by-day against lunar-javascript for 1900-01-31…2100-12-31 (0 mismatches).
  - Traditional Chinese festivals (春节/元宵/龙抬头/清明/端午/七夕/中元/中秋/重阳/腊八/小年/除夕) + international festivals (元旦/情人节/复活节/母亲节/父亲节/万圣节/感恩节/平安夜/圣诞节/劳动节/国庆节), zh+en.

- **Statutory holidays (M2)**
  - `PandaStatutory`: holiday-cn yearly feed (jsDelivr → GitHub raw → built-in snapshot), 7-day localStorage cache, rule fallback, offline snapshot for 2025/2026, 休/班 (off/make-up) normalization with day numbers and contiguous ranges.

- **Weather (M2/M4)**
  - `PandaWeather`: Open-Meteo forecast (current + 3-day) and geocoding city search (zh, country disambiguation), BigDataCloud reverse geocoding, ip-api.com IP fallback, WMO code → zh/en/icon table, 8 default Chinese cities.
  - Locate chain in the view: browser geolocation → reverse geocode → ip-api → default cities; weather auto-refreshes on city-list/tick changes.

- **View (M3/M5)**
  - Today card (lunar/ganzhi/zodiac/terms/festivals/statutory, Beijing-time note) + 6×7 month grid (休/班 badges, term/festival/lunar subtitles, today outline, focus ring).
  - Click any cell to inspect a day (cross-month jump), Back-to-today, month navigation clamped to 1900–2100.
  - City weather card with city search/add/remove/switch and refresh.
  - **Send to chat**: writes a composed day-summary text via `inputActions.setDraft` and switches to the Chat view (DOM fallback), per design R9 phase one.
  - zh/en dictionaries follow the dsh UI language; module-level VIEW_CACHE keeps per-session state across tab switches.

- **Docs & tooling**
  - `docs/01` feasibility, `02` Q&A, `03` initial design, `04` final design/implementation memo.
  - Reproducible generators: `tools/gen-engine-data.mjs` (engine tables + fixtures), `tools/inject-tables.mjs`, `tools/gen-holiday-snapshot.mjs`.
  - README.md / README.en.md / CHANGELOG.md / CHANGELOG.en.md / LICENSE (MIT).

### Fixed

- **上月/下月 unresponsive on first visit**: `useViewState` now seeds the module-level `VIEW_CACHE` with the initial value during `useState` initialisation, so functional updates (`setView(v => …)`) always have a base value even before the first explicit set.

### Added (0.1.0 enhancements shipped with 0.1.0)

- **Persist user city list + active city (survives plugin update / reinstall)**: `PandaWeather.loadCityState` / `saveCityState` on a single versioned localStorage record `pandaCalendar.cities.v1` = `{ list, active }`; view restores it on boot and persists on locate/add/remove; corrupt data degrades to null.
- **Manual locate button**: `PandaWeather.locateCurrentCity` (geolocation → reverse geocode, ip-api fallback); weather card offers 「📍 定位」 in both branches — locates, puts the city first, activates, persists and refreshes.
- **Plain-language "update holiday data" hint with copy button**: when the built-in snapshot lacks next year, the view shows a short hint with a copy-to-clipboard button for `node tools/gen-holiday-snapshot.mjs` and a "restart dsh web" reminder; driven by the pure predicate `PandaStatutory.snapshotHasYear(year)`.
