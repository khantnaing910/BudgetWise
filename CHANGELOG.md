# Changelog

All notable changes to BudgetWise are documented in this file.

## [3.0.0] - 2026-12-29

### Added
- **Dashboard Month Switcher:** Navigate across any month and year (`<`, `>`, and **Current Month**) to inspect monthly income, expenses, savings rate, and category breakdowns.
- **Month-over-Month Deltas:** Summary cards show percentage comparisons against the previous month (plus income goal progress when no prior month income exists).
- **Quick-Add Transaction Modal:** Open from any tab via the header **Add Transaction** button or pressing `N`.
- **Doughnut Chart Scope Toggle:** Switch the **Expenses by Category** chart between the selected **Month** and **All Time**.
- **Live Budget Overview:** Added a summary banner displaying Total Budgeted, Spent in Budgeted, Remaining, and overall Utilization %. Progress bars now update instantly while typing limits.
- **Savings Goal Deposits & Pace:** Added one-click **+ Deposit** modal with quick preset buttons (`+50`, `+100`, `+250`, `+500`), a summary strip (Total Saved, Combined Target, Completed Goals), and recommended monthly saving pace targets.
- **Enhanced Transactions Filtering:** Added quick-filter chips (`All Transactions`, `Income Only`, `Expenses Only`, `This Month`), a filtered Income/Expense/Net summary strip, and automatic Income/Expense type hints when selecting a category.
- **Annual Reports Year Selector & Totals:** Filter the Monthly Summary table, Trend chart, and Spending Breakdown by year, with a **Total** YTD footer row.
- **6-Month Sample Dataset:** **Load 6-Month Sample Data** now seeds realistic multi-month income, expenses, category budgets, and savings goals (including one completed goal).
- **Mobile Bottom Navigation Bar:** Added a thumb-friendly bottom tab bar for screens `<= 768px`.

### Fixed
- **Duplicate DOM IDs:** Separated Dashboard (`dashInsightsBody`) and Reports (`reportsInsightsBody`) insight containers so Annual Insights renders properly instead of staying blank.
- **Timezone Date Parsing:** Added `parseLocalDate()` to parse `YYYY-MM-DD` strings in local time, preventing off-by-one-day shifts across timezones.
- **Net Balance Label Mismatch:** Aligned the Dashboard **Net Balance** card to calculate true all-time balance while displaying the selected month's cashflow as a sub-pill.
- **Chart Initialization & Empty States:** Populated the year dropdown before rendering the bar chart and added clear empty-state overlays for Bar, Doughnut, and Trend charts.
- **Random Insight Flicker:** Removed `Math.random()` gating from completed-goal insights and header greetings.
- **HTML Escaping & Safety:** Escaped category labels, emojis, notes, and toast messages with `escHtml()`, validated imported JSON payloads, and added UTF-8 BOM plus formula-injection protection to CSV exports.
- **Edit Flow & Dark Mode Sync:** Fixed `editTransaction()` focus ordering and ensured clearing all data resets both the dark mode header icon and settings toggle.

### Changed
- Consolidated the application into a single self-contained `index.html` with inlined CSS, JS, and print styles.
- Updated visual polish with refined light/dark contrast, tabular numerals (`font-variant-numeric: tabular-nums`) on currency amounts, visible focus rings, and semantic `<button>` elements for sidebar navigation.
- Upgraded Chart.js CDN reference from `4.4.0` to `4.4.1`.

## [2.0.0] - 2026-09-30

### Initial Uploaded Baseline
- Multi-file static web app (`index.html`, `styles.css`, `app.js`, `print.css`, `manifest.json`, `sw.js`).
- Core Dashboard, Transactions CRUD, Budget Planner, Savings Goals, Reports, Settings, Dark Mode, CSV/JSON import/export, and `localStorage` persistence.
