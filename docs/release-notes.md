# Release Notes — STAXAM - Rankora

> **Visual ID:** `rankoraBCE7F18D12B24BCAB6515AF33C5F292B`  
> **Distribution:** Exclusively via [Microsoft AppSource / Marketplace](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview)  
> **Official Sources:** [Support Release Notes](https://staxam.com/support/#knowledge) · [Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) · [النسخة العربية](release-notes.ar.md)

---

## Version `1.0.0.1` *(Current Published Release)*

- **Microsoft Marketplace Updated Date:** `2026-11-25`
- **Privacy Policy Last Updated:** `2026-11-19`
- **Tested Environment:** Power BI Desktop `2.157.879.0` (import, filtering, formatting, and save/reopen)
- **Certification Status:** Power BI certification request is pending (not yet certified)
- **Official Sample Report:** [`rankoraBCE7F18D12B24BCAB6515AF33C5F292B.1.0.0.1.pbix`](https://customvisualspackages.powerbi.com/publishedpackages/rankoraBCE7F18D12B24BCAB6515AF33C5F292B.1.0.0.1.pbix)

### Changes in `1.0.0.1`

- **Model Number Formats:** New visual instances follow the Power BI model format string by default. An explicit format choice takes priority. Previously formatted `1.0.0.0` instances retain `Compact (K/M/B/T)`, while an untouched older `1.0.0.0` instance may adopt the model format. Axis display units remain separate.
- **Minimal Style Improvements:** `Minimal` adds distinct dash patterns for shared grey lines and longer legend samples.
- **Background Image & URL Hardening:** The background image upload control was removed from the formatting pane. `1.0.0.1` draws only images embedded inside the report (`data:` or `blob:`) and ignores web addresses in both background-image and colour settings. *(Verified in code review and a local Power BI Desktop listener test; Service browser network testing has not been run.)*
- **Technical Persistence Marker:** New reports store a small internal formatting-profile marker (`formatProfile`) inside Power BI's report formatting state so the visual knows which number-format defaults apply.

### Scope & Unverified Boundaries

- Service, mobile, touch, PDF/PowerPoint export framing, high-contrast acceptance, native Desktop RTL acceptance, keyboard flow, reduced-motion OS/host pass-through, and native Arabic editorial review remain unverified.

---

## Version `1.0.0.0` *(Initial AppSource Submission)*

- **Overview:** Initial release submitted to Microsoft for the AppSource listing of **STAXAM - Rankora**.
- **Number Formatting:** Defaulted formatted values to `Compact (K/M/B/T)`.
- **Background Image Setting (`1.0.0.0` behavior):** Accepted either an uploaded image or a web address; if a report author entered a web address, the user's browser requested that image from that address when displaying the report. Updating to `1.0.0.1` removes that behavior.
- **Shared Core Guarantees:** No accounts, sign-in, license checks, telemetry, cookies, browser storage, or data transmission to STAXAM; SVG icons have scripts, event handlers, and external references stripped before rendering.
