# Marketing Campaign Performance Dashboard (Power BI)

A personal portfolio project. A 5-page Power BI dashboard that shows where a UK clothing store's ad budget earns the most, and what happens if budget is moved.

**Dataset:** Onyx Data DataDNA Challenge, June 2024 (public). 

## Business problem
The store ran Facebook, Instagram and Pinterest ads in London, Birmingham and Manchester. It did not know where the next £1 earns the most.

## Goal
Find where spend earns less, move it to where it earns more, and keep the total budget the same.

## Key findings
- Facebook gets 44% of spend but 24% of revenue (ROAS 5.8x).
- Pinterest gets 17% of spend but 37% of revenue (ROAS 22.5x).
- London gets 41% of spend and has the lowest ROAS (8.0x). Birmingham has the best (13.9x).
- Fall takes 49% of spend with the lowest season ROAS (9.4x). Summer is best (14.1x).
- Collection ads get more clicks but fewer purchases than Discount ads (18% vs 28% purchase rate).
- What-if: moving 10% of Facebook spend to Pinterest, with Pinterest's return cut by half, adds about £39K revenue. This is an estimate.

Details: [docs/insights.md](docs/insights.md)

## Dashboard pages
| Page | What it shows |
|---|---|
| Summary | Problem, 5 KPI cards, spend share vs revenue share, spend and ROAS by month |
| Channel & Ad | ROAS by channel and ad type, CTR and purchase rate by ad, cost table |
| City | ROAS and spend share by city, city x channel matrix |
| Season & Device | ROAS and cost per purchase by season, mobile vs desktop |
| Recommendations | What-if sliders, result cards, action plan, risks |

All pages share filters for date, season, city and device. Each page has a dynamic banner written in DAX.

![Summary](asset/Summary.png)
![Channel and Ad](asset/Channel%20%26%20Ad.png)
![City](asset/City.png)
![Season and Device](asset/Season%20%20Device.png)
![Recommendations](asset/Recommendations.png)

## How it was built
1. **Power Query:** trimmed text, renamed columns, set data types, removed duplicates, added Season No. 
2. **Data model:** FactData, a calendar table (CalenderTb), two what-if tables, an action table.
3. **DAX:** ROAS, cost per purchase, CTR, cost per click, purchase rate, shares, what-if and banner measures.  Ratios are always computed from totals, never averaged per row.
4. **Report:** 5 pages at 1920 x 1080 with synced slicers.

## How to open
1. Download the dataset (see data/SOURCE.md).
2. Open `dashboard/Marketing_Campaign_Analysis.pbix` in Power BI Desktop.
3. Home > Transform data > set the `FilePath` parameter to your local file > Close & Apply.

## Limitations
- ROAS above 10x and purchase rates of 17-33% look high, so the data may be synthetic.
- Attribution method is unknown. One year of data only.
- The what-if assumes returns drop when spend rises. The 50% cut is my assumption.
- High ROAS does not prove the ad caused the sale.

## Tools
Power BI Desktop, Power Query, DAX

## Author
Vinit | www.linkedin.com/in/vinitaaeer
