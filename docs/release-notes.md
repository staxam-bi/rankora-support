# Release Notes — STAXAM - Rankora

> **Visual ID:** `rankoraBCE7F18D12B24BCAB6515AF33C5F292B`  
> **Distribution:** Exclusively via [Microsoft AppSource / Marketplace](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview)  
> **Official Sources:** [Support Release Notes](https://staxam.com/support/#knowledge) · [Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) · [النسخة العربية](release-notes.ar.md)

---

## Version `1.0.0.1` *(Current Published Release)*

- **Microsoft Marketplace Updated Date:** `2026-11-25`
- **Privacy Policy Last Updated:** `2026-11-19`
- **Verified Host Baseline:** Power BI Desktop `2.157.879.0` (import, filtering, formatting, and save/reopen)
- **Certification Status:** [Power BI Certified](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview)
- **Validated Official Sample Report (`1.0.0.1`):**
  - Download: [`rankoraBCE7F18D12B24BCAB6515AF33C5F292B.1.0.0.1.pbix`](https://customvisualspackages.powerbi.com/publishedpackages/rankoraBCE7F18D12B24BCAB6515AF33C5F292B.1.0.0.1.pbix)
  - Size: `308,802` bytes · SHA-256: `A70A58F12E7729F9510239CD2C743DBA1A09167DD9A780FA6F1EA193010459DA`
  - Embedded visual & resource identity inside PBIX:
    - `guid` / `visualType` / `resourcePackage`: `rankoraBCE7F18D12B24BCAB6515AF33C5F292B` (`type: CustomVisual`)
    - Resource paths: `Report/CustomVisuals/rankoraBCE7F18D12B24BCAB6515AF33C5F292B/package.json` & `resources/rankoraBCE7F18D12B24BCAB6515AF33C5F292B.pbiviz.json`
    - Embedded package identity: `name: rankora`, `displayName: Rankora`, `version: 1.0.0.1`, `author: STAXAM (support@staxam.com)`, `privileges: []`, `dataRoles: [category, period, measure, themeState]`
    - Report pages (`Report/definition/pages/pages.json`): `Light Rankora` & `Dark Rankora` (using `rankoraBCE7F18D12B24BCAB6515AF33C5F292B`), plus `Hints & How to Use`

### Verified Changes in `1.0.0.1`

- **Model Number Formats:** New visual instances follow the Power BI model format string by default. An explicit format choice takes priority. Previously formatted `1.0.0.0` instances retain `Compact (K/M/B/T)`, while an untouched older `1.0.0.0` instance may adopt the model format. Axis display units remain separate.
- **Minimal Style Improvements:** `Minimal` adds distinct dash patterns for shared grey lines and longer legend samples.
- **Background Image & URL Hardening:** The background image upload control was removed from the formatting pane. `1.0.0.1` draws only images embedded inside the report (`data:` or `blob:`) and ignores web addresses in both background-image and colour settings *(verified by code review and a local Power BI Desktop listener test; Service browser network testing has not been run)*.
- **Technical Formatting Marker:** New reports store a technical formatting-profile marker (`formatProfile`) inside Power BI's report formatting state so the visual knows which number-format defaults apply.

### Unverified Acceptance Scope (`1.0.0.1`)

- Power BI Service, mobile, touch, PDF/PowerPoint export frame capture, high-contrast acceptance, native Power BI Desktop RTL acceptance, keyboard navigation flow, OS/host reduced-motion pass-through, and native Arabic editorial review remain unverified.

---

## Version `1.0.0.0` *(Initial AppSource Submission)*

- **Overview:** Initial release submitted to Microsoft for the AppSource listing of **STAXAM - Rankora**.
- **Number Formatting:** Defaulted formatted values to `Compact (K/M/B/T)`.
- **Background Image Setting (`1.0.0.0` behavior):** Accepted either an uploaded image or a web address; if a report author entered a web address, the user's browser requested that image when displaying the report. Updating to `1.0.0.1` removes this behavior.
- **Shared Core Guarantees:** No accounts, sign-in, license checks, telemetry, cookies, browser storage, or data transmission to STAXAM; SVG icons have scripts, event handlers, and external references stripped before rendering; empty `privileges: []`.
