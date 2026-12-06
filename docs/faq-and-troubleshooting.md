# FAQs & Troubleshooting — STAXAM - Rankora

> **Authoritative Sources:** [Rankora FAQ](https://staxam.com/products/rankora/#rankora-faq) · [Rankora Support](https://staxam.com/support/#support-rankora) · [النسخة العربية](faq-and-troubleshooting.ar.md)

---

## Frequently Asked Questions

### 1. Is Rankora completely free?
**Yes.** Rankora is a separate, completely free Power BI visual with **no paid tier, trial, license check, or activation**. It is available exclusively on [Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview) and is separate from STAXAM BI Components.

### 2. Does Rankora follow the Power BI report theme automatically?
**No.** The optional **Theme Mode** measure switches Rankora between a light and dark appearance while **Follow header theme** is enabled. Text matching **Dark mode value** (default: `Dark`) selects the dark appearance; any other text selects light. It does not read the Power BI report theme automatically.

### 3. Can I export the animation or resume playback position?
- **Video / GIF export:** Unavailable.
- **PDF and PowerPoint exports:** Capture a still image; which frame is captured is unverified.
- **Reloads & Bookmarks:** Playback position is **not** remembered after a reload or bookmark.

### 4. Can I sort ascending (bottom-N) or use multiple ranking measures?
**No.** Ascending order, bottom-N ranking, and multiple ranking measures are not supported.

### 5. Where can I get Rankora and the sample report?
- **Visual Listing:** Free via [Microsoft AppSource / Marketplace](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview) (requires a work or school account in Microsoft Marketplace; not distributed outside AppSource).
- **Official Sample Report (`1.0.0.1`):** [Download Sample PBIX](https://customvisualspackages.powerbi.com/publishedpackages/rankoraBCE7F18D12B24BCAB6515AF33C5F292B.1.0.0.1.pbix) (`308,802` bytes · SHA-256 `A70A58F12E7729F9510239CD2C743DBA1A09167DD9A780FA6F1EA193010459DA`).
- **Practice CSV:** [`assets/rankora-practice-v1.csv`](../assets/rankora-practice-v1.csv).

### 6. Why does the historical line plot measure values instead of ordinal rank positions (1st, 2nd, 3rd)?
Rankora is designed to combine **racing ranked bars** (showing per-period order) with a **historical line chart** that plots the underlying **measure values over time** rather than ordinal rank positions.

### 7. Is Rankora Microsoft Power BI certified?
**No — certification is pending.** Per [staxam.com/support/](https://staxam.com/support/) and [staxam.com/resources/publishing/](https://staxam.com/resources/publishing/), Rankora's Power BI certification request is pending.

### 8. Should I use Rankora or BI Components?
- Choose **Rankora** when showing how a ranking changes over time with historical measure context beside it (free, AppSource only).
- Choose **BI Components** (in development; availability and certification unverified) when comparing a measure against references, targets, or bands in supported Line, Column, and Combo charts.

---

## Troubleshooting Guide

### Periods appear in the wrong order
- **Cause:** Numbers, dates, and all-numeric text sort by value, while non-numeric text periods (such as month names `"Jan"`, `"Feb"`) follow the order delivered by Power BI.
- **Fix:** In Power BI, configure **Sort by column** on your period field (for example, sorting month names by a numeric month-number column) and ensure **Period (Time)** is not summarized.

### A blank (`No data`) category becomes the leader or outranks negatives
- **Cause:** A blank observation is labelled **`No data`** (or an em dash `—` with `"No data"` tooltip when bar space is tight), omits the rank badge and period share, and leaves a gap in the historical line, **but internally its ranking value is treated as `0`**. Among negative values, a `0` rank places the blank ahead of negative numbers and can also be selected by `Current leader` tracking if no entity exceeds `0`. Genuine zero values display as `0` with a rank badge and share.
- **Fix:** Inspect source values for missing/blank rows before filtering or ranking, or filter out blank observations in Power BI if you only want entities with reported values ranked.

### Only part of the data appears
- **Limits:**
  - **Top N** controls (`1`–`50`) apply to bars and lines.
  - The data model keeps only the **top `300` categories** (category reduction displays **no** Rankora notice).
  - Periods load in **windows of `100`**, with up to **`24` further requests**. A partial-data notice appears only if period loading stops early.
- **Fix:** Apply Power BI slicers or filters on the timeline or categories to focus the report within these boundaries.

### Playback does not start
- **Cause & Checks:**
  - Press **Play** or check **Autoplay** in the formatting pane.
  - When a **`prefers-reduced-motion`** preference is received by the visual, **Autoplay does not start** and playback steps cleanly between periods *(note: native Power BI pass-through of the reduced-motion preference has not been verified)*.
  - Playback position is not saved after reloads or bookmarks.

### Numbers or exports look different (including `1.0.0.0` vs `1.0.0.1`)
- **Formatting differences:**
  - New `1.0.0.1` instances use the Power BI **model format string** by default; an explicit format choice in the formatting pane takes priority.
  - Previously formatted `1.0.0.0` visuals retain **Compact (K/M/B/T)**. An untouched older `1.0.0.0` instance may adopt the model format.
  - **Axis display units** are configured separately.
- **Exports:** Video and GIF export are unavailable; PDF/PowerPoint export captures an unverified still frame.

### `Theme Mode` does not select the expected light/dark look
- **Fix:**
  1. Ensure **Follow header theme** is enabled.
  2. Bind one measure to **Theme Mode** whose text matches **Dark mode value** (default: `Dark`) for the dark appearance; any other text selects light.
  3. Remember that `Theme Mode` does **not** automatically detect your Power BI report theme.

### Other categories look faint when tracking a leader
- **Cause & Fix:** When **Track a Leader** is active, **Dim the rest** reduces emphasis on non-tracked categories.
  - Reduce **Dim the rest** in formatting settings.
  - In **Minimal**, shared grey lines use distinct dash patterns and longer legend samples (`1.0.0.1`).
  - Always check label contrast at your final report canvas size.

### Arabic / Right-to-Left (RTL) layout checks
- English and Arabic strings are implemented, and layout direction can follow the report locale or be set explicitly to **LTR** or **RTL**.
- Because native Power BI Desktop RTL acceptance, keyboard flow, reduced-motion behavior, and native Arabic review remain pending, verify your exact layout, labels, and contrast in Power BI Desktop before publishing.

---

## Still Need Help?

- **Public Question or Troubleshooting:** Start a thread in [Discussions → Q&A](https://github.com/staxam-bi/rankora-support/discussions/new?category=q-a) or [Discussions → Troubleshooting & Workarounds](https://github.com/staxam-bi/rankora-support/discussions/new?category=troubleshooting-workarounds) using **synthetic/invented data only**.
- **Reproducible Bug:** Open a [Bug Report](https://github.com/staxam-bi/rankora-support/issues/new?template=bug-report.yml).
- **Private / Confidential Support:** Email **`support@staxam.com`** with the product, version, host (`Desktop` or `Service`), host version, bound field names/types, formatting settings, and anonymized reproduction steps.
