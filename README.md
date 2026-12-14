# MedCover Estimator

**Estimate insurance reimbursement and patient out-of-pocket medical costs in seconds—right in your browser, with zero dependencies.**

MedCover Estimator is a lightweight, self-contained single-page web app built for **SyntaxHacks 2026**. Enter a medical bill, choose an insurance plan and hospital tier, and immediately see how much insurance covers, how much you pay out of pocket, and why.

## Features

- **Live Out-of-Pocket & Reimbursement Calculation**: Updates immediately on every keystroke or selection change.
- **Insurance Type & Hospital Tier Presets**: Selecting an insurance plan (`Employee Basic Medical Insurance`, `Resident Basic Medical Insurance`, `Commercial Supplementary Insurance`, or `No Insurance`) and hospital tier (`Tier 3`, `Tier 2`, or `Community / Tier 1`) automatically fills sensible policy presets.
- **Editable Advanced Policy Parameters**: Customize the annual deductible, reimbursement rate (%), and annual reimbursement cap at any time—and reset back to presets with one click.
- **Step-by-Step Breakdown & Cost Split Visualization**: Displays eligible amount, deductible applied, remainder above deductible, capped reimbursement, effective reimbursement ratio, an out-of-pocket reconciliation line, and a horizontal stacked bar chart.
- **One-Click Example Scenarios**: Try realistic presets for an **Outpatient Visit**, **Surgery at a Tier 3 Hospital**, and **Chronic Disease Medication**.
- **Edge-Case Handling**: Gracefully handles zero totals, negative numbers, out-of-range rates, non-covered amounts exceeding the total bill, and annual reimbursement cap limits with clear alerts.
- **Plain-Language Explainer & Disclaimer**: Explains deductibles, reimbursement rates, and annual caps in simple terms.
- **Zero-Build, Privacy-First**: Single self-contained `index.html` file with inline CSS and JavaScript—no external CDNs, no servers, and no data leaves your browser.

## Tech Stack

- **HTML5** (semantic, accessible markup with ARIA live regions)
- **CSS3** (responsive grid layout, CSS custom properties, tabular numerals)
- **Vanilla JavaScript (ES6)** (zero external libraries or build tools)

## Setup & Usage

1. **Clone or download** this repository:
   ```bash
   git clone <repository-url>
   cd medcover-estimator
   ```
2. **Open directly in your browser**:
   - Double-click `index.html`, or open it via `File -> Open` in any modern browser.
3. **Or run a local static server** (optional):
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.
4. **Deploy to GitHub Pages**:
   - Push the repository and enable GitHub Pages from the repository root (`index.html` works out of the box).

## How the Estimate Is Calculated

The calculator follows a four-step deductible-first reimbursement model:

1. **Eligible Amount**
   `Eligible Amount = max(0, Total Medical Expense - Non-Covered Items)`
   *(If non-covered items exceed the total expense, non-covered is capped at the total expense so eligible amount is `¥0.00`.)*
2. **Annual Deductible Applied First**
   `Below Deductible = min(Eligible Amount, Annual Deductible)`
   `Above Deductible = max(0, Eligible Amount - Annual Deductible)`
3. **Reimbursement Rate Applied & Capped**
   `Raw Reimbursement = Above Deductible × (Reimbursement Rate / 100)`
   `Insurance Reimburses = min(Raw Reimbursement, Annual Reimbursement Cap)`
4. **Patient Out-of-Pocket & Effective Ratio**
   `Patient Out-of-Pocket = Total Medical Expense - Insurance Reimburses`
   *(Equivalently: Non-Covered + Below Deductible + Coinsurance + Amount Above Cap)*
   `Effective Reimbursement Ratio = (Insurance Reimburses / Total Medical Expense) × 100%`

### Built-in Policy Presets (CNY)

| Insurance Type | Hospital Tier | Deductible | Reimbursement Rate | Annual Cap |
| :--- | :--- | ---: | ---: | ---: |
| Employee Basic Medical Insurance | Tier 3 | ¥1,500 | 80% | ¥300,000 |
| Employee Basic Medical Insurance | Tier 2 | ¥1,000 | 85% | ¥300,000 |
| Employee Basic Medical Insurance | Community / Tier 1 | ¥500 | 90% | ¥300,000 |
| Resident Basic Medical Insurance | Tier 3 | ¥1,200 | 65% | ¥150,000 |
| Resident Basic Medical Insurance | Tier 2 | ¥800 | 75% | ¥150,000 |
| Resident Basic Medical Insurance | Community / Tier 1 | ¥400 | 85% | ¥150,000 |
| Commercial Supplementary Insurance | Tier 3 | ¥10,000 | 90% | ¥1,000,000 |
| Commercial Supplementary Insurance | Tier 2 | ¥10,000 | 95% | ¥1,000,000 |
| Commercial Supplementary Insurance | Community / Tier 1 | ¥5,000 | 95% | ¥1,000,000 |
| No Insurance | Any Tier | ¥0 | 0% | ¥0 |

## Disclaimer

MedCover Estimator is provided strictly for **educational and illustrative budgeting purposes**. It is **not** an official insurance settlement, medical billing quote, or formal reimbursement decision. Actual insurance payouts vary by city/province, inpatient vs. outpatient pooling limits, Class A/B formulary co-pay rules, supplementary catastrophic plans, and individual policy terms. Always verify official coverage details with your hospital billing office or insurance provider.

## AI-Use Disclosure

This project was built during **SyntaxHacks 2026** with AI assistance (**Antigravity / Gemini**), directed, verified, and reviewed by the author. All calculation logic, edge-case handling, UI layout, and documentation were reviewed before submission.

## License

MIT — see [LICENSE](./LICENSE).
