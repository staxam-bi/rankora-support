# Confirmed Behavior, Limitations & Unverified Scope — STAXAM - Rankora

> **Authoritative Sources:** [Rankora Limitations](https://staxam.com/products/rankora/#rankora-limitations) · [Support Portal](https://staxam.com/support/#support-rankora) · [Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) · Rankora `1.0.0.1` packaged capabilities ([Sample PBIX](https://customvisualspackages.powerbi.com/publishedpackages/rankoraBCE7F18D12B24BCAB6515AF33C5F292B.1.0.0.1.pbix)) · [النسخة العربية](known-issues.ar.md)

This page distinguishes **confirmed Rankora `1.0.0.1` behavior**, **documented limitations**, and **unverified platform acceptance** based on STAXAM documentation and the published `1.0.0.1` package metadata.

---

## 1. Confirmed Product Behavior (`1.0.0.1`)

Verified from published STAXAM documentation and the packaged `1.0.0.1` visual capabilities (`rankoraBCE7F18D12B24BCAB6515AF33C5F292B`):

| Area | Confirmed Behavior |
| --- | --- |
| **Field Roles (`dataRoles`)** | Single-field wells (`max: 1` each): `Category` (grouping), `Period (Time)` (grouping), `Values` (numeric measure), and optional `Theme Mode` (measure). |
| **Data Ceilings (`dataViewMappings`)** | Data model retains the **top `300` categories** (category truncation shows no Rankora notice). Periods load in **windows of `100`**, with up to **`24` further requests** (a partial-data notice appears if period loading stops early). Bars and lines each expose **Top N `1–50`**. |
| **Missing Values (`No data`) vs Zero (`0`)** | Genuine `0` displays as `0` with a rank badge and period share. A blank observation displays **`No data`** (or an em dash `—` with `"No data"` tooltip when bar space is tight), omits the rank badge and share, adds nothing to the period total, and leaves a **gap** in the historical line (no area fill under gaps; isolated points render as a small dot; line end labels sit on the last observed point). **Ranking semantics:** a blank still ranks as **`0`** internally, so it ranks ahead of negative values and can affect `Current leader` tracking when no entity exceeds `0`. |
| **Line History Axis** | Ranked bars show per-period ordering, while the historical line plots **measure values over time** (not ordinal `1st, 2nd, 3rd` rank trajectories). |
| **Period Sorting & Ties** | Numbers, dates, and all-numeric text sort by value. Other text keeps Power BI's order (use **Sort by column**). Equal values keep the order Power BI supplies. |
| **Tooltips & Focus Capabilities** | Package `capabilities` declare **standard and report-page (`canvas`) tooltips**, **`supportsKeyboardFocus: true`**, **`supportsLandingPage: true`**, and **`supportsHighlight: false`** (cross-highlighting is not declared). |
| **Privileges & Network Boundary** | Package `capabilities` declare **`privileges: []`** (empty — no special web access, local storage, or file export privileges). `1.0.0.1` strips scripts/event handlers/external refs from optional SVG icons, removes the background-image upload control, draws only embedded `data:` / `blob:` images, and ignores web URLs in background-image and colour settings. |

---

## 2. Documented Limitations & Caveats

- **Unsupported Features (documented on `staxam.com`):**
  - Ascending ranking or **Bottom-N** ranking
  - Multiple ranking measures simultaneously
  - **Video or GIF export** *(PDF and PowerPoint capture a still frame; which frame is captured is unverified)*
  - **Playback position persistence** after a reload or **Bookmark**
  - Automatic **Power BI report theme detection** *(only the optional `Theme Mode` measure + `Follow header theme` toggle light/dark)*
  - Cross-highlighting (`supportsHighlight: false`)
- **Leader Tracking Contrast (`Dim the rest`):** When **Track a Leader** is active, high **Dim the rest** values can make non-tracked categories look faint. Reduce **Dim the rest**, use **Minimal** (`1.0.0.1` adds distinct dash patterns and longer legend samples), and verify label contrast at final report size.
- **Smooth Motion vs Observations:** Animated transitions interpolate between loaded periods visually and do not create intermediate data points.
- **Microsoft Marketplace Capability Label Note:** The [Microsoft Marketplace Overview](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview) displays `"Can access external services or resources"`, whereas Rankora `1.0.0.1` declares an empty `privileges: []` array, contains no telemetry or network endpoints, and ignores web URLs (in `1.0.0.0`, only an author-entered web URL in background image triggered browser image requests). Organizations with strict tenant governance should review the [Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) and validate `1.0.0.1` in their own environment.

---

## 3. Unverified Platform Acceptance & Pending Scope

| Area | Current Verified Status |
| --- | --- |
| **Power BI Desktop `2.157.879.0`** | **Verified baseline** for `1.0.0.1` import, filtering, formatting, and save/reopen. |
| **Power BI Service, Mobile, Touch & Export** | Acceptance testing **unverified**. Test in your target deployment host before rollout. |
| **High-Contrast Mode & Keyboard Flow** | `supportsKeyboardFocus: true` is declared, but **high-contrast acceptance, keyboard navigation flow, and Power BI pass-through of `prefers-reduced-motion` remain unverified**. |
| **Arabic & RTL Acceptance** | English and Arabic strings are implemented with automated layout and string checks documented; **native Power BI Desktop RTL acceptance and native Arabic editorial review remain pending**. |
| **Microsoft Power BI Certification** | **Pending** (certification request submitted; currently uncertified). |
