# Ontario Rental Market Dashboard

An interactive Power BI dashboard comparing two-bedroom apartment rents,
vacancy rates, and rental supply across five Ontario metro areas.

![Ontario Rental Market Dashboard preview](dashboard-preview.png)

[Download the Power BI report](Ontario_Rental_Market_Dashboard.pbix)

## What I built

- Automated the cleanup of eight annual CMHC workbooks in Power Query.
- Connected quarterly Statistics Canada rents and annual CMHC housing data
  through a shared market dimension.
- Built a city slicer for the KPI cards and trend charts while keeping the
  five-market comparison visible.
- Used DAX to calculate the asking-to-paid rent gap where both estimates
  are available.

## Key finding

Among the five markets, Toronto had the highest average asking rent
($2,680 in Q3 2026) and the lowest two-bedroom vacancy rate
(3.2% in October 2026).

## Data sources

- [Statistics Canada, Table 46-10-0092-01](https://doi.org/10.25318/4610009201-eng)
- [CMHC Ontario Rental Market Survey workbooks](https://www.cmhc-schl.gc.ca/chic/Listing?item_ID=%7B4CBAACC1-9A47-4253-B389-B28E5B2F8344%7D)

## Opening and refreshing

Open the PBIX in Power BI Desktop. To refresh the report, update the
Statistics Canada CSV path and the CMHC workbook folder path in Power Query.
