# Shopper Insights: Consumer Shopping Behaviour Dashboard (Power BI)

An interactive 3-page Power BI dashboard that analyses the shopping behaviour of 11,789 consumers: whether they prefer online or in-store shopping, how age, income, gender and city tier shape their habits, and how they score on tech-savviness, brand loyalty, discount sensitivity and impulse buying. Built with a dark premium theme and a star schema.

<img width="1770" height="729" alt="page1" src="https://github.com/user-attachments/assets/45cb2b25-9978-4a9a-b9de-5e4a45626bb6" />


---

## Business questions this dashboard answers

- How many customers are there, and how do they prefer to shop (online, in store, or hybrid)?
- How do online and in-store spending, orders and store visits compare?
- Which age groups, income bands, genders and city tiers make up the customer base?
- Do shopping preferences change with age or gender?
- How do tech-savviness, brand loyalty, discount sensitivity and impulse buying differ between customer groups?
- How do delivery time and return frequency vary by age group?

---

## Dataset

| Item | Detail |
|---|---|
| Source file | `Consumer_Shopping_Trends_2026 (Behaviour Analysis).csv` |
| Size | 11,789 customers and 25 original columns |
| Customer profile | Age (18 to 79), monthly income (15,005 to 249,989), gender, city tier |
| Habits | Monthly online orders, monthly store visits, average online spend, average store spend, shopping preference |
| Behaviour scores (1 to 10) | Tech-savvy, discount sensitivity, brand loyalty, impulse buying, need to touch and feel, free-return importance, delivery-fee sensitivity and more |
| Data quality | No missing values and no duplicate customers |

---

## Data preparation (Power Query)

- Loaded the CSV and promoted the first row to headers.
- Set the correct data type for every column (whole numbers, decimals and text).
- Added a **Customer Id** index column, so each customer has a unique key.
- Created an **Age Group** column: 18-29, 30-44, 45-59 and 60+.
- Created an **Income Band** column: 15-50k, 50-100k, 100-150k, 150-200k and 200-250k.
- Added sort columns (**Age Sort**, **Income Sort**) so the groups appear in a logical order instead of alphabetical.
- Built the dimension tables as Power Query references of the fact table, using **Remove Other Columns** and **Remove Duplicates**.

---

## Data model

A **star schema** with one fact table and five dimension tables. Every relationship is many-to-one with single-direction filtering.

| Table | Type | Contents |
|---|---|---|
| `Fact_Customers` | Fact | 11,789 customers with all numeric scores and spend values |
| `Dim_AgeGroup` | Dimension | Age Group, Age Sort |
| `Dim_IncomeBand` | Dimension | Income Band, Income Sort |
| `Dim_Preference` | Dimension | Online, Store, Hybrid |
| `Dim_Gender` | Dimension | Male, Female, Other |
| `Dim_CityTier` | Dimension | Tier 1, Tier 2, Tier 3 |
| `Measure_Table` | Measures | 14 DAX measures |

---

## Dashboard pages

### Page 1: Overview
The big picture of the customer base and how they shop.

<img width="1770" height="729" alt="page1" src="https://github.com/user-attachments/assets/2bd489db-aee0-4f30-ae91-89022d8af27c" />


- KPI cards: **Total Customers**, **Avg Income**, **Avg Online Spend**, **Avg Store Spend** and **Avg Store Visits**
- A dynamic **Key Insight banner** written with DAX
- Donut chart of customers by **shopping preference**
- Column chart of **average online vs store spend** by preference
- Column chart of **customers by age group**
- Column chart of **average online orders vs store visits** by preference
- Donut chart of **customers by city tier**
- Column chart of **customers by income band**

### Page 2: Customer Segment
Who the customers are and how segments differ.

<img width="1762" height="728" alt="page2" src="https://github.com/user-attachments/assets/872b006a-18eb-4bda-ab4d-5d50cbbc64be" />


- Cards: **Total Customers**, **Avg Income** and **Avg Age**
- Matrix of **age group by shopping preference**
- 100% stacked column chart of **gender by shopping preference**
- Column chart of **average income by age group**
- Column chart of **online orders vs store visits** by age group
- Column chart of **online vs store spend** by city tier

### Page 3: Shopping Behaviour
The psychology behind the purchases.

<img width="1785" height="730" alt="Page3" src="https://github.com/user-attachments/assets/6bfd2da4-8e86-4faa-b972-2a5ea0449c6f" />


- Cards: **tech-savvy**, **discount sensitivity**, **brand loyalty**, **impulse buying**, **average delivery days** and **return frequency**
- **Brand loyalty and tech-savviness** by shopping preference
- **Discount sensitivity and impulse buying** by shopping preference
- **Brand loyalty** by age group
- **Impulse buying** by income band
- **Delivery days and return frequency** by age group

---

## Key insights

- **11,789 customers** are in the dataset, with an average age of 48.7 and an average monthly income of about 131,700.
- **86.9% of customers prefer shopping in store** (10,244). Only 10.0% prefer online (1,176) and 3.1% are hybrid (369).
- **Online-first shoppers are the most digital:** they place **28.3 online orders a month** (against 24.2 for store shoppers) and score **6.58 on tech-savviness** (against 5.40).
- **Store shoppers spend far more in store:** an average of about 85,100 per customer, against about 11,200 for online-first shoppers.
- **Overall, store spend (about 75,700) is slightly higher than online spend (about 74,600).**
- **The 60+ group is the largest age group (3,855 customers, 32.7%)**, followed by 30-44 (2,909), 45-59 (2,823) and 18-29 (2,202).
- **Customers are spread evenly across city tiers** (Tier 1 33.8%, Tier 3 33.5%, Tier 2 32.7%) and across genders (Male 3,966, Female 3,931, Other 3,892).
- **The 100-150k income band is the largest (2,568 customers).**
- **Behaviour scores sit close to the middle of the 1 to 10 scale** (tech-savvy 5.53, brand loyalty 5.53, discount sensitivity 5.50, impulse buying 5.49). Differences between age groups and income bands are small.
- Customers wait an average of **4.0 days for delivery** and have an average **return frequency of 4.47**.

---

## Design

| Element | Choice |
|---|---|
| Theme | Dark premium dashboard |
| Backgrounds | Custom dark page backgrounds, one for each page |
| Layout | Header and navigation, KPI cards, a Key Insight banner, then a grid of charts |
| Page size | 1920 x 1080 |

---

## Repository contents

```
.
├── README.md
├── report/        Power BI file (.pbix)
├── data/          Source CSV
└── screenshots/   Dashboard page images
```

To open the report, download the `.pbix` file from the `report` folder and open it in **Power BI Desktop**.

---

## Tools used

- **Power BI Desktop**: modelling, DAX measures and report design
- **Power Query**: data cleaning, grouping columns and dimension tables
- **DAX**: measures and the dynamic insight text

---

## Author

**Uday Marathe**
Vadodara, Gujarat

- LinkedIn: [linkedin.com/in/uday-marathe](https://linkedin.com/in/uday-marathe)
- Email: udaymarathe00@gmail.com
- GitHub: [udaymarathe00](https://github.com/udaymarathe00)
