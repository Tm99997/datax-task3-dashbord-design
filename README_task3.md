# Task 3 — Dashboard Design
**DataX Labs Data Analyst Internship**

## Overview
This repository contains all deliverables for Task 3: designing an interactive dashboard for business stakeholders.

**Dataset:** Superstore Sales (2022–2024) — 2,000 orders across Region, Category, Segment, Ship Mode  
**Tool:** Interactive HTML Dashboard (Chart.js) + PowerPoint Summary  
*Note: Built as a free alternative to Power BI/Tableau — opens in any browser, no software required.*

---

## Files
| File | Description |
|------|-------------|
| `dashboard.html` | **Main deliverable** — fully interactive browser dashboard |
| `Task3_Dashboard_Summary.pptx` | **PPT summary** — 5-slide executive presentation |
| `superstore_sales.csv` | Dataset used |
| `README.md` | This file |

---

## How to Open the Dashboard
1. Download `dashboard.html`
2. Double-click to open in any browser (Chrome, Edge, Firefox)
3. No internet or software required — works offline

---

## Dashboard Features

### Navigation (4 pages)
| Page | Content |
|------|---------|
| **Overview** | KPI cards + Sales by Category, Region, Segment charts |
| **Profitability** | Category/sub-category profit, discount impact analysis |
| **Trends** | Monthly trend line, Year-over-Year comparison, Ship mode breakdown |
| **Detail Table** | Filterable order-level data with profit/loss badges |

### Dashboard Design Elements (per brief)
- **KPI Cards** — Total Sales, Profit, Margin, Loss Orders (dynamic)
- **Slicers/Filters** — Year, Region, Category, Segment dropdowns that update all charts
- **Time-Series Analysis** — Monthly Sales & Profit trend (2022–2024)
- **Consistent Color Theme** — Navy/Blue palette, red for losses, green for gains
- **Navigation Menu** — Sticky top nav bar switching between 4 dashboard pages
- **4 chart types** — Bar, Donut/Pie, Line, Grouped Bar

---

## PowerPoint Summary (5 Slides)
1. Title slide
2. Executive Summary — KPIs + 6 key takeaways
3. Profitability — category table, sub-category spotlight, discount analysis
4. Trends — YoY quarterly comparison table + seasonal observations
5. Business Recommendations — 5 actionable recommendations

---

## Key Business Insights
- Technology generates $121K profit (11.1% margin) — the clear winner
- Furniture loses $44K despite $674K in sales — driven by Tables in every region
- Discounts above 20% flip orders from profit to loss
- East region leads in sales volume; monthly swings require seasonal planning
- Consumer segment = 50% of revenue; Home Office is underserved at 20%
