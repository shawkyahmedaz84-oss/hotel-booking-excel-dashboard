# 🏨 Hotel Booking Performance Dashboard (Excel)

An end-to-end hotel analytics project built in **Microsoft Excel**, focused on cancellations, customer segments and revenue. It features formula-based columns, PivotTables and an interactive dashboard with slicers.

## Dashboard Preview
![Dashboard Overview](dashboard_overview.png)

## Dataset & Pipeline
- **Source:** Hotel booking dataset (**119,390** bookings), provided as a course project.
- **Data Cleaning:** Handled missing values, standardized categories, checked duplicate booking IDs and removed personal data.
- **Feature Engineering:** Added `Total_Stay_Nights`, `Guest_Type`, `Arrival_Date`, `Payment_Risk`, `Revenue_per_Booking`, `Lead_Time_Category` and more.
- **Analysis:** PivotTables answering 8 business questions.

## Key KPIs
| KPI | Value |
|---|---|
| Total Bookings | 119,390 |
| Revenue (not cancelled) | 25,996,324 |
| Cancellation Rate | 37.0% |
| Average Daily Rate | 101.83 |

## Visuals & Controls
- Cancellation rate by hotel, lead time, deposit type and market segment
- Revenue by arrival month and market segment
- Average daily rate by guest type, and bookings by customer type
- **Slicers:** Hotel Type, Year, Customer Type

## Key Insights
- City Hotel cancels more than Resort Hotel (**41.7%** vs **27.8%**).
- "Non Refund" bookings show a **99.4%** cancellation rate, so how they are recorded should be investigated.

## Sample Formula
```excel
=GETPIVOTDATA("Cancel Rate", Pivots!$A$4)
```
This pulls the cancellation rate from the PivotTable, so the KPI card updates with the slicers.

## Files
- `Hotel_Booking_Final_Project_v2_1.xlsx`: data, PivotTables, insights and dashboard
- `dashboard_overview.png`: dashboard screenshot
