# Known Issues, Limitations & Verification Boundaries — STAXAM - Rankora

> **Sources:** [Rankora Limitations](https://staxam.com/products/rankora/#rankora-limitations) · [Support Portal](https://staxam.com/support/#support-rankora) · [Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) · [OKVIZ Assessment](https://okviz.com/review/staxamrankora/) · [النسخة العربية](known-issues.ar.md)

This page documents **verified limitations, behavioral nuances, and unverified platform areas** for STAXAM - Rankora (`1.0.0.1`).

---

## 1. Data & Ranking Behavior

| Behavior | Documented Detail |
| --- | --- |
| **Blank (`No data`) values rank as `0`** | A blank observation displays as `No data` and leaves a gap in the historical line, **but its ranking value is treated as zero (`0`)**. When negative values exist, a blank can rank ahead of negative numbers. Inspect source values before applying filters. |
| **Line chart shows values, not ordinal ranks** | Ranked bars order categories by value per period, while the line chart plots the **measure values** over time (not `1st, 2nd, 3rd` ordinal rank trajectories). |
| **Non-numeric text period sorting** | Numbers, dates, and all-numeric text sort by value. Other text (such as month names) keeps Power BI's supply order. Use **Sort by column** in Power BI. |
| **Ties (equal values)** | Equal values keep the order Power BI supplies. |
| **Loaded data ceilings** | Bars and lines each support **Top N `1–50`**. The data model keeps the **top `300` categories** (category truncation displays **no** notice). Periods load in **windows of `100`** with up to **`24` further requests** (a partial-data notice appears only if period loading stops early). |

---

## 2. Unsupported Capabilities

The following features are **not supported** in Rankora `1.0.0.1` (confirmed across STAXAM documentation and OKVIZ technical metadata):

- Ascending order ranking or **Bottom-N** ranking
- Multiple ranking measures simultaneously
- **Video or GIF export** *(PDF/PowerPoint exports capture a still frame; which frame is captured is unverified)*
- **Playback position persistence** across report reloads or **Bookmarks**
- Automatic **Power BI report theme detection** *(only the optional `Theme Mode` measure + `Follow header theme` toggle light/dark)*
- **Power BI Conditional Formatting**, **Drill Down**, **Cross-highlighting**, **Multiple data-point selection**, **Sync Slicers / Is Slicer**, and **Standard Power BI Legend** capability *(uses visual-specific line legend option)*

---

## 3. Visual Contrast & Layout Notes

- **Faint unselected items & dark mode contrast:** When **Track a Leader** is active, **Dim the rest** can make unselected series and labels very faint. On dark backgrounds or compact tiles, grey axis text and dimmed labels can lose contrast (also noted in the independent [OKVIZ Review](https://okviz.com/review/staxamrankora/)). **Mitigation:** Reduce **Dim the rest**, test label contrast at your final report size, or use **Minimal** (`1.0.0.1` distinct dash patterns).
- **Smooth transitions vs underlying observations:** Animated period interpolation smooths visual motion between loaded periods rather than inventing intermediate data points.

---

## 4. Platform, Accessibility & Certification Status

| Area | Current Verified Status |
| --- | --- |
| **Power BI Desktop `2.157.879.0`** | Tested for import, filtering, formatting, and save/reopen (`1.0.0.1`). |
| **Power BI Service, Mobile, Touch & Export** | Acceptance testing **unverified**. Test in your target environment before enterprise rollout. |
| **High-Contrast Mode & Accessibility** | High-contrast capability is declared in metadata and the visual can receive keyboard focus, **but high-contrast acceptance, keyboard flow, and reduced-motion Power BI pass-through remain unverified**. |
| **Arabic & RTL Layout** | English and Arabic strings are implemented with automated layout/string checks documented; **native Power BI Desktop RTL acceptance and native Arabic editorial review remain pending**. |
| **Microsoft Power BI Certification** | **Pending** (not yet certified; OKVIZ Index shows `Certifications: None`). |

---

## 5. Marketplace Capability Label vs Privacy Policy Note

- The [Microsoft Marketplace Overview](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview) lists `"Can access external services or resources"` under visual capabilities.
- Per the [STAXAM - Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) (updated `19 November 2026`) and the [OKVIZ Privacy Tab](https://okviz.com/index/staxamrankora/), Rankora declares an **empty privileges list** (no web access, local storage, or file export), contains no telemetry/network/cookie/storage code, and in `1.0.0.1` ignores web URLs in background-image and colour settings (whereas `1.0.0.0` allowed a report author to enter a web URL as a background image).
- Any organization requiring strict tenant governance should review the official [Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) and test `1.0.0.1` in Power BI Desktop/Service per tenant policy.
