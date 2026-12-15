# Sales Coordinator Project: Orders, Quotes, and Reporting

I built a sales operations workflow from 7,991 regional sales orders (May 2018 to December 2020): cleaning order data, looking up order status, building quotes with discount approval, and reporting in Google Sheets and Salesforce.

### Salesforce Dashboard 
<img width="1535" height="886" alt="Salesforce Dashboard" src="https://github.com/user-attachments/assets/fe768e70-1e18-45c0-9451-6ea3d66fc207" />

## Skills Demonstrated
- Order Tracking & Status Lookup: XLOOKUP and VLOOKUP cross-checks, with dropdown order selection (Google Sheets)
- Quoting & Discount Approval: Quote builder with margin flags and a 3 tier approval policy
- Data Cleaning: Fixed mixed date formats and currency text across 7,991 records
- Reporting: Pivot tables, charts and a dashboard on revenue, profit and delivery time
- CRM (Salesforce Developer Edition): loaded Accounts, Products, Price Book Entries, Opportunities and Opportunity Products via dataloader.io
- Salesforce Setup: Custom fields, formula fields, a Flow, reports and a dashboard
- Analysis to Action: Each finding has a recommended next step for sales leadership

### Tools
- Google Sheets
- Salesforce (Developer Edition)
- dataloader.io

## Goals
- Keep order records accurate, organized and verifiable
- Answer "where is my order?" quickly
- Build quotes and flag discounts that need approval
- Report revenue, profit and delivery performance to sales leadership

## Key Findings
- Net Revenue: $73 million
- Profit: $21.2 million (29.1% margin)
- Orders: 7,991
- Average Order to Delivery time: 20.7 days

### 1. Deep Discounts Erode Profits
Margin fell from 34.1% at a 5% discount to -2% at a 40% discount. Orders at 30% and 40% brought in $4.8 million but only $222 thousand profit (4.6% margin). Average quantity stayed about 4.5 units at every discount level, meaning deeper discounts did not result in larger orders.
* Action: Require director approval for discounts of 30% and above, so margin is checked before a quote goes out.

### 2. Some Order Lines Lose Money
366 lines (4.6%) sold below cost, all at discounts of 15% or more. 283 of them were at a 30% or 40% discount rate.
* Action: Block or escalate any quote with a negative margin.

### 3. Nearly Half of Orders Miss a 21-Day Delivery Target
47% of orders took more than 21 days from order to delivery. Order-to-ship averaged 15.2 days against 5.5 days from ship to delivery, and late rates were similar across channels (46% to 49%).
* Action: Consult with management and explore ways to expedite order-to-ship process.

### 4. Revenue Was Flat
From 2019 to 2020, revenue rose 1.2% ($27.8 million to $28.1 million). Comparing June 2018 - December 2018 to June 2020 - December 2020, 2020 was about 5% below 2018. 
(Dashboard & Revenue by Year Report show 50 samples from each year, 2018-2020)
* Action: Review account and channel plans with sales leadership. 

### Additional Findings
In-Store was the largest channel (41% of net revenue), and one warehouse, WARE-NMK1003, handled 32%, which is a concentration risk.

## Data & Cleanup
- Source: [US Regional Sales Dataset on Kaggle](https://www.kaggle.com/datasets/dorothyjoel/us-regional-sales)
- Converted mixed day/month/year date text into real dates
- Converted currency text such as "$1,001.18" into numbers
- Added revenue, cost, profit, margin, cycle-time and discount tier columns
- Built lookups, pivot tables, charts, and dashboards

## [Google Sheets Workbook](https://docs.google.com/spreadsheets/d/1n5f4EPpGfzfXqTPa396G_4XfG7iniZAkxxNMQSkiYvQ/edit?usp=sharing)
#### | Tab | What it does |
| --- | --- |
- | **Raw_Data / Clean_Data** | Original import and the cleaned, calculated version |
- | **Lookups** | Discount approval tiers and product averages |
- | **Order_Lookup** | Order status by order number, XLOOKUP checked against VLOOKUP |
- | **Customer_Lookup** | Orders, revenue, profit and last order for an account |
- | **Quote_Builder** | Quote total, estimated margin and approval level |
- | **Pivots / Dashboard** | Revenue by month, channel, discount, customer and warehouse |
- | **Data Quality** | Checks for duplicates, blanks, dates and revenue totals |

## [Google Sheets Workbook](https://docs.google.com/spreadsheets/d/1n5f4EPpGfzfXqTPa396G_4XfG7iniZAkxxNMQSkiYvQ/edit?usp=sharing)

| Tab | What it does |
|---|---|
| Raw_Data / Clean_Data | Original import and the cleaned, calculated version |
| Lookups | Discount approval tiers and product averages |
| Order_Lookup | Order status by order number, XLOOKUP checked against VLOOKUP |
| Customer_Lookup | Orders, revenue, profit and last order for an account |
| Quote_Builder | Quote total, estimated margin and approval level |
| Pivots / Dashboard | Revenue by month, channel, discount, customer and warehouse |
| Data Quality | Checks for duplicates, blanks, dates and revenue totals |

### Order Lookup Screenshot
<img width="641" height="505" alt="Order Lookup Screenshot" src="https://github.com/user-attachments/assets/d29f5d72-528a-4980-a00a-761ee0db4e74" />

### Quote Builder Screenshot
<img width="540" height="524" alt="Quote Builder Screenshot" src="https://github.com/user-attachments/assets/ae0638e0-cb33-4d41-a9f3-2f300cc7e56c" />

## Salesforce (Developer Org Edition)

I loaded a sample of 150 orders (50 per year, 2018-2020) into Salesforce via dataloader.io, in dependency order:
- Accounts: 48
- Products: 44
- Price Book Entries: 44
- Opportunities: 150
- Opportunity Products: 150

### What I Built in Salesforce:
- Custom Fields: Ship Date, Delivery Date, Warehouse, Order Status, Sales Channel, Sales Team ID
- Formula fields: Cycle Days, Is Late (over 21 days)
- Flow that sets Order Status to Late
- Reports: Orders by Channel & Team, Late Orders, Revenue by Warehouse, Sample Revenue by Year
- Verified: 150 opportunities totaling $1,362,739.97, matching the sheet.

### What it Showed (150 Order Sample):
- 67 orders took more than 21 days from order to delivery
- In-Store had the most revenue about $500k
- WARE-NMK1003 was the largest warehouse, about $425k

### Opportunity Record Screenshot
<img width="1535" height="888" alt="Opportunity Record Screenshot" src="https://github.com/user-attachments/assets/abdb9db7-c416-4383-8ab0-3f244d3aa1a6" />

## Assumptions and Limits
- The approval tiers and the 21-day delivery target are my own assumptions
- The data has IDs only, so names such as "Customer 12" are labels
- There are no leads or open deals, so lead conversion and pipeline stages are not covered
- I set every loaded order to Closed Won (and Delivered)
- Quote prices are historical averages, not a price list
- This is a public practice dataset, not a real company's records

## Next Steps
- Track leads and open opportunities to report on pipeline
- Compare delivery dates with promised dates instead of the assumed target of 21 days
- Break late orders down by warehouse and product

## Connect With Me
- [LinkedIn](https://www.linkedin.com/in/vishal-makwana-7b1804196/)
- Email: Vishalmakwana956@gmail.com
