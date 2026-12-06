# Getting Started with STAXAM - Rankora

> **Authoritative Sources:** [Rankora Product Page](https://staxam.com/products/rankora/) · [STAXAM Support](https://staxam.com/support/#g-rankora-setup) · [النسخة العربية](getting-started.ar.md)

**STAXAM - Rankora** (`1.0.0.1`) brings racing bars and historical line context into one completely free Power BI custom visual. It is a standalone visual and is not part of the 13-component STAXAM BI Components suite.

---

## 1. Install Rankora in Power BI Desktop

Rankora is distributed **exclusively via Microsoft AppSource** (with no paid tier, trial, license check, or activation).

1. In Power BI Desktop, open the **Visualizations** pane menu (`...`) and choose **Get more visuals**.
2. Search for **STAXAM - Rankora** and select **Add**.
   - Direct listing link: [STAXAM - Rankora on Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/uicomponents.staxam-rankora?tab=Overview)
   - *Note:* If your organization restricts custom visuals, ask your Power BI administrator.
3. Select the **Rankora** icon to add it to a blank report page.

### Official Microsoft-Hosted Sample Report (`1.0.0.1`)

Microsoft Marketplace provides an official sample report packaged with **Rankora `1.0.0.1`** (`rankoraBCE7F18D12B24BCAB6515AF33C5F292B`):

- **Download:** [Official Sample PBIX (`1.0.0.1`)](https://customvisualspackages.powerbi.com/publishedpackages/rankoraBCE7F18D12B24BCAB6515AF33C5F292B.1.0.0.1.pbix)
- **Verified File Size:** `308,802` bytes
- **Verified SHA-256:** `A70A58F12E7729F9510239CD2C743DBA1A09167DD9A780FA6F1EA193010459DA`
- **Included Pages:** `Light Rankora`, `Dark Rankora`, and `Hints & How to Use` (demonstrating multi-period indicator series in both light and dark configurations).

---

## 2. Bind the Required Fields

Bind three core fields (and one optional field) to build a comparison over time — for example, `Country`, `Year`, and a `GDP` measure:

| Field Well | Role & Behavior |
| --- | --- |
| **Category** | What you compare: one grouping field (such as country, product, or team). Data model keeps the top `300` categories. |
| **Period (Time)** | When you compare: one grouping field **without summarization**. Numbers, dates, and all-numeric text sort by value. Other text (such as month names) keeps the order Power BI supplies — configure Power BI **Sort by column** when needed. Periods load in windows of `100` (with up to `24` further requests). |
| **Values** | One numeric measure to rank across periods. New `1.0.0.1` instances use the model format string unless an explicit format choice is selected. (See [Release Notes](release-notes.md) for `1.0.0.0` vs `1.0.0.1` formatting rules.) |
| **Theme Mode** *(optional)* | A measure that switches Rankora between light and dark appearance while **Follow header theme** is turned on. Text matching **Dark mode value** (default: `Dark`) selects dark; any other text selects light. **It does not read the Power BI report theme automatically.** |

---

## 3. Build Your First Ranking with the Practice Dataset

Use the official 6-row practice dataset included in this repository ([`assets/rankora-practice-v1.csv`](../assets/rankora-practice-v1.csv) or [download from staxam.com](https://staxam.com/assets/rankora-practice-v1.csv)):

```csv
Category,Period,Value
North,2024,10
South,2024,8
West,2024,6
North,2025,0
South,2025,-5
West,2025,
```

### Walkthrough Steps

1. In Power BI Desktop, choose **Get data → Text/CSV** and import `rankora-practice-v1.csv`.
2. Ensure **Category** is `Text`, **Period** and **Value** are `Whole Number`, and **keep the empty cell in `West,2025,` blank**.
3. Bind:
   - `Category` → **Category**
   - `Period` → **Period (Time)** *(ensure it is set to **Don't summarize**)*
   - `Sum of Value` → **Values**
4. Select period **2024**: **North** leads with `10`, followed by `South` (`8`) and `West` (`6`).
5. Move to period **2025** and compare **North (`0`)**, **South (`−5`)**, and **West (`No data`)**:
   - **Display & Tooltip:** A genuine zero displays as `0` with its rank badge and period share. A blank observation displays **`No data`** (or an em dash `—` with a `"No data"` tooltip when bar space is narrow), omits the rank badge and share, adds nothing to the period total, and leaves a **gap** in the historical line (no area fill under the gap; isolated observations render as a single dot).
   - **Ranking Rule:** Internally, a blank observation still has a **ranking value of `0`** — so `West (No data)` ranks ahead of `South (−5)` among negative values. Inspect source blanks before applying filters.

---

## 4. Presentation & Playback Controls

- **View Layout:** Show **racing bars**, **line history**, or **both** (side by side or stacked), with **horizontal or vertical** bars. Note that the historical line plots **measure values over time**, not ordinal rank positions.
- **Track a Leader:** Highlight the **highest value overall**, **final leader**, **current leader**, or a **specific category name** using **Glow**, **Spotlight**, or **Outline**. Adjust **Dim the rest** if unselected series become too faint.
- **Playback Controls:** Play, pause, scrub the timeline, enable **Autoplay** or looping, and adjust pace from **`0.1` to `20` seconds per period**. The period counter supports **plain** or **pill** styles with rolling digits or static numbers.
- **Top N & Styling:** Bars and lines each support **Top N from `1` to `50`**. Includes **6 style presets**, **5 bar styles**, per-entity colors, line smoothing, optional area fill, current-period markers, visual-specific legend, period axis, and font/label/title formatting.
- **Language & Direction:** English and Arabic strings are implemented. Layout direction can follow the report locale or be set explicitly to **LTR** or **RTL** *(native Power BI Desktop RTL acceptance testing remains pending; verify in your target report)*.

---

## Next Steps

- Review [FAQs & Troubleshooting](faq-and-troubleshooting.md) for common data, formatting, and playback behaviors.
- Review [Confirmed Behavior, Limitations & Unverified Scope](known-issues.md) before designing reports for Power BI Service, mobile, or exports.
- Ask setup questions in [Discussions → Q&A](https://github.com/staxam-bi/rankora-support/discussions/new?category=q-a).
