# UI Taxonomy

A naming map for the prototype so changes can be requested by name instead of by description.

**How to use it:** say the **Name** (e.g. "the KYB evidence row", "the entity strip", "the triage banner") or the **ID** (e.g. `KYB-EV-ROW`). Each entry lists the CSS hook and the JS render function — those are the durable anchors. Line numbers are as of commit `eafdd43` and will drift; the class/function names won't.

Everything lives in `index.html` unless noted. `business-name.html` is a standalone spin-off of one module (see §7).

---

## 1. Chrome — the app frame

Persistent shell around every module. Rarely changes.

| ID | Name | CSS hook | Where |
|---|---|---|---|
| `CHROME-TOPBAR` | Top bar | `.topbar` | markup ~1413, CSS ~82 |
| `CHROME-TOPBAR-TABS` | Overview / Timeline / All Modules tabs | `.topbar-tabs` `.topbar-tab` | ~1418 |
| `CHROME-PAGER` | "3/20 Applications" pager | `.pager` | ~1425 |
| `CHROME-LEFTNAV` | Left nav panel | `.left-panel` `.nav-item` `.module-nav` | ~1437, CSS ~152 |
| `CHROME-NAV-SUB` | Nested nav item ("CLEAR - Related Parties") | `.nav-item.nav-sub` `[data-nav-label]` | label + visibility synced by `syncPartyNav()` |
| `CHROME-RIGHTPANEL` | Right metadata panel (assignee, status, comments) | `.right-panel` `.assignee-row` `.status-row` `.comment-box` | ~1609 |
| `CHROME-LAYOUT` | 3-panel grid | `.layout` `.main-col` | CSS ~152 |

---

## 2. Module card — the repeating container

All three modules use the same shell. **A change here hits all three** unless scoped to a module id.

| ID | Name | CSS hook | Notes |
|---|---|---|---|
| `CARD` | Module card | `.main-card.hv-card` | ids: `#moduleWebPresence`, `#moduleClear`, `#moduleKyb` |
| `CARD-HEADER` | Module header (icon + title) | `.module-header` `.module-icon` `.module-title` | |
| `CARD-ATTEMPT-TABS` | Attempt tabs ("1st attempt") | `.attempt-tabs` `.attempt-tab` | |
| `CARD-ATTEMPT-META` | Attempt metadata line | `.attempt-meta` | CLEAR version rendered by `renderAttemptMeta()` |
| `CARD-BODY` | Two-column Inputs \| Outputs body | `.module-body` `.io-col` | |
| `CARD-COLHEAD` | Column heading + deep-dive link | `.col-head` `.hv-overline` `.ext-link` | |

### Shared primitives (used inside any card)

| ID | Name | CSS hook |
|---|---|---|
| `P-KV` | Key/value table | `.kv-table` `.kv-row` `.k` `.v` (`.kyb-kv` = KYB spacing variant) |
| `P-RESULT` | Result pill | `.result` + `.result-pass` / `.result-review` / `.result-fail` / `.result-muted` |
| `P-BADGE` | Badge / chip | `.badge` + `.badge-pass` / `.badge-review` / `.badge-fail` / `.badge-processed` |
| `P-FILES` | File upload chips | `.file-uploads` `.file-chip` `.file-type-tag` |
| `P-TABLE` | Detail table | `.detail-table` inside `.detail-table-wrap`; colours from Figma node `14629:2955` via `--color-border-table` / `--color-surface-table-row-alt` |
| `P-SHOWALL` | Show-all expander | `.show-all` `.sa-label`, rows marked `.extra` |
| `P-OVERLINE` | Section label | `.hv-overline` |

---

## 3. CLEAR Analysis module (`#moduleClear`)

The variation-heavy module. Nav mode is `state.mode`; scenario is `state.scenario`.

### 3.1 Business navigation (the thing with 6 variations)

| ID | Name | CSS hook | Render fn |
|---|---|---|---|
| `CLR-NAV` | Entity strip (container) | `.entity-strip` `#entityStrip` | `renderEntityStrip()` ~2151 |
| `CLR-NAV-TAB` | Entity tab | `.entity-tab` `.close-tab` | |
| `CLR-NAV-MENU` | Grouped menu (Variation 1) | `.assoc-btn` `.assoc-count` `.overflow-menu` `.overflow-item` `.menu-header` | `menuItem()` ~2296, `groupHead()` ~2289 |
| `CLR-NAV-APPLICANT` | Applicant pill | `.applicant-chip` `.assoc-divider` | CSS ~792 |
| `CLR-NAV-CRUMB` | Breadcrumb bar (Variation B) | `.breadcrumb-bar` `.crumb-link` `.crumb-sep` `.crumb-current` | |
| `CLR-NAV-COLLAPSE` | Collapse-all control | `.collapse-all` | CSS ~735 |
| `CLR-NAV-BIZNAME` | Business name + owner subtext | `.biz-name` `.biz-relation` `.flag-dot` | `ownerLine()` ~2147 |

Toggles that affect all variations: `.hide-subtext` (owner subtext off), `.hide-flag-dot` (flag dot off) on `<body>`.

### 3.2 Triage banner (Variation 2 / C / D / E)

| ID | Name | CSS hook | Render fn |
|---|---|---|---|
| `CLR-TRIAGE` | Triage banner | `.triage-wrap` `#triageWrap` `.triage-banner` | `renderTriage()` ~2449 |
| `CLR-TRIAGE-HEAD` | Banner header + summary | `.triage-banner-header` `.banner-title` `.banner-summary` `.banner-icon` `.banner-caret` | |
| `CLR-TRIAGE-ROW` | Business row in banner list | `.triage-row` `.triage-list` `.triage-group-label` | `row()` ~2469 |
| `CLR-TRIAGE-CHIP` | Business chip strip | `.triage-chip` `.banner-chips` `.more-chip` `.banner-current` | `chip()` ~2488 |

### 3.3 Inputs / Outputs

| ID | Name | CSS hook | Render fn |
|---|---|---|---|
| `CLR-INPUT-TABS` | Input source tabs | `.input-tabs` `.input-tab` `#inputTabs` | `renderInputs()` ~2391 |
| `CLR-INPUT-KV` | Input key/values | `#inputKv` + `P-KV` | |
| `CLR-OUT-LIST` | Output section list (18 CLEAR sections) | `.output-list` `#outputList` | `renderOutputs()` ~2415 |
| `CLR-OUT-ROW` | Output row | `.output-row` `.row-main` `.row-title` `.row-sub` `.row-end` `.row-chevron` | CSS ~1049 |

### 3.4 CLEAR deep dive drawer

| ID | Name | CSS hook | Render fn |
|---|---|---|---|
| `CLR-DRAWER` | Deep dive drawer | `.drawer` `#drawer` `.drawer-scrim` | `renderDrawer()` ~2558, `openDrawer()` / `closeDrawer()` |
| `CLR-DRAWER-HEAD` | Drawer header | `.drawer-header` `.drawer-title` `.biz-scope` `.drawer-close` | |
| `CLR-DRAWER-TABS` | Section tabs | `.drawer-tabs` `.drawer-tab` `#drawerTabs` | |
| `CLR-DRAWER-RAIL` | Left summary panel | `.summary-panel` `.summary-section` `.summary-check` `#summaryPanel` | `setActive()` ~2603 |
| `CLR-DRAWER-SECTION` | Record section | `.detail-section` `.detail-section-header` `.detail-section-body` `.no-records` | |

### 3.5 Related parties card (`#moduleParties`, `#modulePeople`)

The associated-entities list as its own card, below the CLEAR card. Replaces the
in-card drill-in: both cards are on screen at once. Variation is
`state.partyMode`; `state.legacyNav` parks this card and restores §3.1–3.2.

| ID | Name | CSS hook | Render fn |
|---|---|---|---|
| `PARTY-CARD` | Related parties card | `.party-card` `#moduleParties` (`#modulePeople` = P2's second card) | `renderPartyCards()` |
| `PARTY-ATTEMPT` | Attempt tab strip (shares `CARD-ATTEMPT-TABS`) | `.attempt-tabs` `.attempt-tab` | static markup |
| `PARTY-TYPETABS` | Entity-type tab band on the card (P3) | `.party-type-tabs` `.party-type-tab` `.type-count` `[data-party-type-tabs]` | `typeTabsHtml(parties, false)` |
| `PARTY-SELECTFLAG` | Flagged count on the closed dropdown, spanning every party the card covers | `.select-flag` + `.badge-review` / `.badge-fail` | `renderPartyCard()` |
| `PARTY-TYPEFLAG` | Per-type flagged count on a tab | `.type-flag` + `.badge-review` / `.badge-fail` | `typeTabsHtml()` |
| `PARTY-MENUTABS` | The same strip inside the dropdown (P4) | `.menu-type-tabs` `.party-type-tab.in-menu` | `typeTabsHtml(parties, true)` |
| `PARTY-SELECT` | Party selector button (shows the selection, not the label) | `.party-select` `.party-select-name` `.party-caret` `[data-party-trigger]` | `renderPartyCard()` |
| `PARTY-COUNTS` | Total only, e.g. "17 parties" | `.party-select-counts` | Never carries a flagged count — that lives on the control itself, `PARTY-SELECTFLAG` |
| `PARTY-MENU` | Party dropdown | `.overflow-menu.party-menu` `[data-party-menu]` | `menuByFlag()` / `menuByType()` |
| `PARTY-ROW` | One party row | `.overflow-item .party-row` | `partyMenuRow()` |
| `PARTY-ROW-ICON` | Type glyph (`storefront` / `person`) | `.party-type-icon` | `typeIcon()` |
| `PARTY-META` | Attempted-at + relationship + status line (shares `CARD-ATTEMPT-META`) | `.attempt-meta.party-meta` `.party-relation` | `renderPartyCard()` |
| `PARTY-BODY` | Inputs \| Outputs body | `[data-party-input-tabs]` `[data-party-input-kv]` `[data-party-output]` | `renderPartyBody()` |

Variations (`state.partyMode`, proto panel group `#groupPartyMode`):

| Value | Name | Shape |
|---|---|---|
| `typed` | P1 · Typed rows | One card, menu grouped by flag, type icon per row. Default. |
| `split` | P2 · Split cards | Two cards — businesses and people — each with its own selector and counts. |
| `sectioned` | P3 · Type tabs | One card, type promoted to a tab level (`state.partyType`); the menu lists only the active type and groups it by flag. A tab shows a `.type-flag` count pill, in the worst-status tag colour, when its type holds flagged parties. The strip is a full-width band with its own bottom rule, and marks its active tab by colour alone — the attempt strip above already uses an underline, and repeating it would flatten the two levels into one. |
| `menutabs` | **P4 · Tabs in menu — the default.** | Identical filtering and dots to P3, with the strip moved inside the dropdown (sticky at its top). `state.partyMenuOpen` keeps the menu open across the re-render a tab switch triggers. |

Row shapes: business + owners (subtext = owner names) · business with no
resolved owner (subtext and an inputs-column empty state both read
`NO_OWNERS_TEXT`, hook `.owner-empty` / `.input-empty`) · person (no subtext —
a person has no owners to fail to detect — one input group, and 12 output
sections instead of 18). See `BUSINESS_ONLY_SECTIONS`.

Card order is the same as every other module card, with the selector inserted:
header → attempt tabs → (P3: type tabs) → selector → attempt meta → body. The
meta sits *below* the selector because two of its three values are party-scoped.

`docs/RELATED-PARTIES-VARIATIONS` is published as a side-by-side comparison
built from these same render functions.

---

## 4. KYB Verification module (`#moduleKyb`)

Scenario is `kybScenario`: `review` (default) / `pass` / `processing` / `failed`.

| ID | Name | CSS hook | Render fn |
|---|---|---|---|
| `KYB-STRIP` | Summary strip (state / routing / failed checks) | `.summary-strip` `.sv-line` `.sv-label` `.sv-text` `.strip-divider` `.next-action` | `renderSummaryStrip()` ~3021, CSS ~1006 |
| `KYB-ERROR` | Verification-failed error banner | `.error-banner` `#kybOutputBanner` | CSS ~1035 |
| `KYB-INPUT-KV` | Inputs | `#kybInputKv` + `P-KV` | `renderInputs()` ~3046 |
| `KYB-OUT-LIST` | Check results list | `.output-list` `#kybOutputList` | `renderOutputs()` ~3073 |
| `KYB-OUT-ROW` | Check row (two-line + chevron) | `.output-row` `.row-sub` `.check-count` | `whyLine()` ~2979 |

### 4.1 KYB deep dive drawer

| ID | Name | CSS hook | Render fn |
|---|---|---|---|
| `KYB-DRAWER` | KYB drawer | `.drawer.kyb-drawer` `#kybDrawer` | `openKybDrawer()` ~3451, CSS ~1062 |
| `KYB-RAIL` | Left rail of checks | `.check-rail` `.rail-item` `.rail-status` `#kybCheckRail` | `renderRail()` ~3149 |
| `KYB-CHECK-SECTION` | One check's section | `.kyb-check-section` `.section-header` `.score-meter` `.pct` | `checkSectionHtml()` ~3314 |
| `KYB-SRC-GROUP` | Source group (per data source) | `.source-group` `.source-group-header` `.src-name` | |
| `KYB-EV-TABLE` | Evidence table | `.ev-cols` (split columns) / `.ev-stacked` (stacked cell) | `evidenceTableHtml()` ~3221 |
| `KYB-EV-ROW` | Evidence row | `.evidence-row` `.evidence-main` `.evidence-values` `.evidence-source` `.evidence-ref` `.evidence-caret` | |
| `KYB-EV-VALUE` | Compared/Matched value pair | `.val-wrap` `.val-plain` `.val-diff` `.cmp-diff` `.val-cell` `.val-label` `.stacked-val` | `diffHtml()` ~3175 |
| `KYB-EV-MATCH` | Match badge | `.match-badge` + `.exact` / `.fuzzy` / `.miss` / `.same` | |
| `KYB-EV-HOVER` | Row hover-focus behaviour | `.focus-armed`, `.kyb-focus-row` (full row) vs pair variant; `.kyb-uniform` (shared column grid) | CSS ~1317 / ~1328; arming logic ~3362 |
| `KYB-OWNER` | Owner blocks | `.owner-section` `.owner-title` `.owner-order` | `ownerBlocksHtml()` ~3303 |
| `KYB-MAP` | Address map embed | `.map-embed` `.map-caption` | `mapEmbedHtml()` ~3289 |
| `KYB-DECISION` | Decision table | `.decision-table` `.decision-row` | |
| `KYB-PROVENANCE` | Data-source annotations (prototype overlay) | `.kyb-annotate` on body; `.src-tag` `.src-key` `.src-legend` `.req` `.res` `.ui` | `srcTag()` ~3301, CSS ~1371 |

---

## 5. Web Presence module (`#moduleWebPresence`)

Static markup — no render function.

| ID | Name | CSS hook | Where |
|---|---|---|---|
| `WP-IO` | Inputs / Results columns | `.io-col` + `P-KV` | ~1475 |
| `WP-MEDIA` | Media summary table | `.wp-media-section` `.media-table` `.media-title` | ~1506, CSS ~1230 |
| `WP-SHOWALL` | Show-all toggle | `#wpShowAll` + `P-SHOWALL` | logic ~3497 |

---

## 6. Prototype control panel

Not part of the product UI — the variation switcher.

| ID | Name | CSS hook | Where |
|---|---|---|---|
| `PROTO-PANEL` | Control panel | `.proto-panel` `#protoPanel` `.corner-hotspot` `.panel-btn` | ~1671, CSS ~833 |
| `PROTO-GROUP` | Option group | `.proto-group` `.opts` `.proto-hint` `.proto-section` `.proto-more` | wired by `wireGroup()` ~2670 |
| `PROTO-SWITCH` | Toggle switch | `.proto-switch` `.track` | `wireSwitch()` ~2697 |

Groups: `#groupMode` (nav variation), `#groupScenario` (CLEAR scenario), `#groupKybScenario`, `#groupKybEvidence` (layout / uniform columns / hover focus / hover delay), `#groupKybAnnotate`, plus the Display section (owner subtext, flag dot).

---

## 7. `business-name.html`

Standalone page isolating the KYB evidence-table treatment: reuses `KYB-EV-TABLE`, `KYB-EV-ROW`, `KYB-EV-VALUE`, `KYB-EV-MATCH`, `KYB-EV-HOVER` (`.focus-armed`, flat 600ms arm) and `.card` / `.section-header`. Changes to evidence-row styling usually need applying in **both** files.

---

## Cross-cutting

- **Design tokens / base** — `hv-*` classes (`.hv-card`, `.hv-overline`) are the HVOne design-system layer. Don't override them locally; change the token.
- **Body-level state classes** — `.hide-subtext`, `.hide-flag-dot`, `.kyb-annotate`, `.kyb-uniform`, `.kyb-focus-row`. These are how prototype toggles work; add new toggles the same way.
- **Icons** — Material Symbols Rounded via `.material-symbols-rounded`.
- **Data** — `BUSINESSES` (built by `buildBusinesses()` ~2088) drives CLEAR; `KYB_SCENARIOS` (~2784+) drives KYB.
