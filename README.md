# Tourism Data Visualization & Interactive Dashboard Blueprint

Week 3 Data Visualization and Dashboard Design project built on the cleaned **Hotel Booking Demand** dataset (`87,221` unique bookings, `35` columns), featuring side-by-side visual comparisons, statistical checks, and a single-screen executive dashboard blueprint in Python.

<img width="3200" height="2000" alt="w3_dashboard_blueprint" src="https://github.com/user-attachments/assets/7f89f820-219f-4028-9031-eea4a1776cc4" />


## Headline KPIs
- **Total Unique Bookings:** 87,221
- **Overall Cancellation Rate:** 27.53%
- **Average Daily Rate (ADR):** 106.46
- **Realized Revenue:** 22.97M | **Lost Revenue (Canceled):** 11.48M

## Key Visual Insights & Statistical Checks
- **Seasonality & Price Crossover:** City Hotel leads monthly volume (peaking at `6,576` bookings in August vs. `2,724` in January), while Resort Hotel ADR jumps nearly 4x from `48.88–49.18` (Nov–Jan) to `187.57` in August.
- **City vs. Resort Risk:** City Hotels cancel at `30.10%` vs. `23.49%` for Resort Hotels (`Chi-square χ² = 454.01, p < 0.001`), with a higher median ADR (`105.30` vs. `79.50`, `Mann-Whitney U p < 0.001`).
- **Channel Volatility:** Online TA drives `59.1%` of bookings (`51,550`) at `35.39%` cancellation, whereas Direct bookings (`11,780`) achieve nearly identical ADR (`116.78` vs. `118.29`) at `14.75%` cancellation (`χ² = 4270.46, p < 0.001`).
- **Lead Time Risk Curve:** Cancellation climbs from `8.42%` (`0–7 Days`) to `32.04%` (`31–90 Days`) and `39.74%` (`180+ Days`) (`Spearman ρ = 0.2261, p < 0.001`).
- **Source Markets:** `PRT` (`35.76%`), `BRA` (`36.48%`), and `ITA` (`35.12%`) show the highest cancellation rates among top markets, while `NLD` (`18.32%`), `GBR` (`19.04%`), and `DEU` (`19.55%`) are the most reliable.

## Files Included
- `Week3_Visualization_Dashboard.ipynb` — Python notebook (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`)
- `Week3_Visualization_Dashboard_Report.docx` — Full Week 3 report covering chart rationale, code, findings, and dashboard architecture
- `w3_chart1_*.png` to `w3_chart6_*.png` & `w3_dashboard_blueprint.png` — Saved comparison charts and executive dashboard layout
