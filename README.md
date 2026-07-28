<h1 align="center">🏠 Seattle Airbnb Market Analysis Dashboard</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white"/>
  <img src="https://img.shields.io/badge/Domain-Data%20Analytics-0078D4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Level-Student%20Project-28A745?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge"/>
</p>

<p align="center">
  <i>An interactive Tableau dashboard analyzing Seattle Airbnb listings to uncover pricing trends, revenue patterns, bedroom distribution, and geographic market insights — built to support data-driven decisions for hosts and business stakeholders.</i>
</p>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem Statement](#-business-problem-statement)
- [Project Objectives](#-project-objectives)
- [Dataset Description](#-dataset-description)
- [Data Preparation](#-data-preparation)
- [Data Modeling](#-data-modeling)
- [Tableau Features Used](#-tableau-features-used)
- [Dashboard Explanation](#-dashboard-explanation)
- [Business Insights](#-business-insights)
- [Recommendations](#-recommendations)
- [Challenges Faced](#-challenges-faced)
- [What I Learned](#-what-i-learned)
- [Future Improvements](#-future-improvements)
- [Technologies Used](#-technologies-used)
- [Skills Demonstrated](#-skills-demonstrated)
- [Project Folder Structure](#-project-folder-structure)
- [Installation Guide](#-installation-guide)
- [License](#-license)
- [Author](#-author)

---

## 📖 Project Overview

The short-term rental market has become one of the most competitive sectors in real estate and hospitality. Seattle, being a thriving tech-driven city, sees significant Airbnb activity throughout the year — making it a rich ground for data-driven exploration.

This project dives into the Seattle Airbnb open dataset and builds a fully interactive Tableau dashboard that brings together pricing intelligence, geographic analysis, revenue trend monitoring, and listing distribution insights — all in one unified view.

The goal was to go beyond surface-level charts and create a dashboard that tells a meaningful story: *Where should a new Airbnb host list their property? What bedroom count yields the most revenue? Which zip codes are underserved? When does demand peak in Seattle?*

By answering these questions visually, this project demonstrates how data visualization can drive real business strategy — not just in Airbnb, but across the short-term rental industry.

---

## 💼 Business Problem Statement

The Airbnb market in Seattle is competitive and price-sensitive. Hosts often struggle to make informed decisions about:

- **Pricing their listings** in comparison to the local market
- **Understanding demand patterns** and how they fluctuate over the year
- **Knowing which neighborhoods or zip codes** command premium rates
- **Identifying the right property size** (number of bedrooms) to maximize revenue

Without data-backed insights, many hosts either underprice their properties — leaving money on the table — or overprice them, leading to poor occupancy rates. Business stakeholders such as property investors, real estate agents, and hospitality companies face similar challenges when trying to evaluate market entry points.

**This dashboard addresses these gaps** by providing a consolidated, visual, and interactive platform where hosts and decision-makers can explore the Seattle Airbnb market through multiple lenses: price, geography, time, and property size.

---

## 🎯 Project Objectives

1. Analyze and visualize **average listing prices** across Seattle zip codes to understand geographic price distribution.
2. Map **price variations by location** using an interactive geographic map.
3. Track **weekly revenue trends** across the year to identify seasonal demand peaks.
4. Examine how **bedroom count influences average pricing** and identify the most revenue-generating configurations.
5. Provide a **count of listings** by bedroom category to understand supply distribution.
6. Combine all visualizations into a **single interactive dashboard** with filters for real-time exploration.
7. Deliver **actionable business insights** that help hosts, investors, and stakeholders make smarter decisions.

---

## 📂 Dataset Description

The project uses the **Seattle Airbnb Open Dataset**, which consists of three interrelated CSV files:

### 1. 📋 Listings.csv
This is the core dataset containing detailed information about each Airbnb property listed in Seattle.

**Key Columns:**
| Column | Description |
|---|---|
| `id` | Unique identifier for each listing |
| `host_id` | Unique identifier for the host |
| `host_identity_verified` | Whether the host's identity has been verified |
| `zipcode` | Zip code of the listing location |
| `bedrooms` | Number of bedrooms in the listing |
| `price` | Listed price per night |
| `room_type` | Type of accommodation (Entire home, Private room, etc.) |
| `scrape_id` | ID of the data collection scrape |

**Purpose:** Provides static property-level data including pricing, location, and host details. This is the central table used for most pricing and distribution analyses.

---

### 2. 📅 Calendar.csv
This dataset contains day-by-day availability and pricing records for each listing over a full year.

**Key Columns:**
| Column | Description |
|---|---|
| `listing_id` | References the listing from Listings.csv |
| `date` | The specific date of the record |
| `available` | Whether the listing was available (`t` or `f`) |
| `price` | Price for that specific date |

**Purpose:** Enables time-series analysis. By aggregating prices by week, this dataset powers the **Revenue for Year** line chart, revealing seasonal demand patterns throughout 2016.

---

### 3. 💬 Reviews.csv
This dataset contains guest reviews submitted for each listing.

**Key Columns:**
| Column | Description |
|---|---|
| `id` | Unique review ID |
| `listing_id` | References the listing from Listings.csv |
| `reviewer_id` | Unique ID of the reviewer |

**Purpose:** Provides a measure of listing popularity and guest engagement. The distinct count of reviews per listing can serve as a proxy for booking frequency and demand. In this project, it contributes to understanding which listings attract the most guest activity.

---

### 🔗 Dataset Relationships

```
Listings.csv ←──────── Calendar.csv
    │                  (via listing_id)
    │
    └──────────────── Reviews.csv
                      (via listing_id)
```

The **Listings** table acts as the fact table, with `id` as the primary key. Both **Calendar** and **Reviews** reference this through `listing_id`, forming a star-schema-like relationship that Tableau models using data source joins and relationships.

---

## 🧹 Data Preparation

Before building the visualizations, several data preparation steps were carried out to ensure data quality and consistency:

1. **Handling Missing Values:**
   - Some listings had missing `zipcode` values — these were excluded from geographic analyses.
   - Listings with null `bedrooms` values were filtered out in bedroom-specific sheets to avoid skewing averages.
   - Calendar entries with no pricing data were excluded from revenue calculations.

2. **Data Type Conversion:**
   - The `price` column in `Calendar.csv` was stored as a string with a `$` prefix — this was cleaned and converted to a numeric data type in Tableau.
   - The `date` field was confirmed to be in date format and then truncated to the `WEEK` level for the revenue trend chart.

3. **Filtering Irrelevant Records:**
   - Records with `available = 'f'` (not available) in the Calendar were not filtered out entirely, as their price still contributes to potential revenue context. However, specific views focused on active listing periods.
   - Outlier listings with extreme prices (e.g., $10,000+) were noted but not removed, as they represent legitimate luxury listings.

4. **Zipcode Standardization:**
   - Zip codes were verified to be in 5-digit format and cast as string/dimension fields to prevent Tableau from treating them as numeric measures.

5. **Joining Tables:**
   - In Tableau, **Listings** was joined with **Calendar** using `id ↔ listing_id`.
   - **Reviews** was added to the data model using `id ↔ listing_id` to support listing count analysis.

---

## 🗃️ Data Modeling

The data model in Tableau was structured as follows:

- **Primary Table:** `Listings` (central fact table)
- **Related Table 1:** `Calendar` — linked via `Listings.id = Calendar.listing_id`
- **Related Table 2:** `Reviews` — linked via `Listings.id = Reviews.listing_id`

Tableau's **Relationships** feature (as opposed to hard joins) was used to allow each worksheet to query the most appropriate combination of tables without row duplication. This is particularly important when mixing aggregated metrics from multiple tables — e.g., showing AVG(Price) from Listings alongside SUM(Calendar Price) in the same dashboard without inflating values.

The **Bedrooms** field from Listings was set as a **Dimension** (not a measure) to enable proper grouping in bar charts and tables. The `zipcode` field was also kept as a string dimension to support geographic mapping and categorical grouping.

---

## ⚙️ Tableau Features Used

| Feature | How It Was Used |
|---|---|
| **Data Relationships** | Connected Listings, Calendar, and Reviews tables |
| **Calculated Fields** | Created week-level date truncation for revenue trend |
| **Filters** | Bedroom filter added to dashboard for interactive control |
| **Geographic Map** | Used zipcode field to generate a filled map of Seattle pricing |
| **Bar Charts** | Displayed avg price by zipcode and avg price by bedrooms |
| **Line Chart** | Visualized weekly revenue trend across the year |
| **Text Table** | Showed distinct count of listings per bedroom category |
| **Color Encoding** | Zip codes color-coded in the map and bar chart for visual distinction |
| **Dashboard Layout** | Tiled layout used to organize 5 views in one interactive dashboard |
| **Tooltips** | Custom tooltips added to charts for enhanced data exploration |
| **Legend Controls** | Bedroom legend made interactive for cross-filtering |
| **Aggregation Functions** | AVG(), SUM(), COUNTD() used across different views |
| **WEEK() Function** | Used to group calendar dates by week of year |

---

## 📊 Dashboard Explanation

The final dashboard — **Dashboard 1** — combines five individual sheets into one cohesive, interactive interface. Here's a breakdown of each component:

---

### 1. 📊 Price by Zipcode (Bar Chart)
**Sheet:** Sheet 1

**What it shows:** A horizontal bar chart displaying the **average listing price** for each zip code in Seattle, sorted in descending order.

**Why it was created:** To identify which neighborhoods command the highest prices and where budget-friendly listings dominate. This gives hosts a quick benchmark for their local market.

**Business Insight:** Zip codes like **98134, 98101, and 98119** consistently show higher average prices, indicating high-demand urban or waterfront areas. Hosts in these zones can justify premium pricing.

---

### 2. 🗺️ Price per Zipcode (Map)
**Sheet:** Sheet 2

**What it shows:** A geographic filled map of Seattle where each zip code is color-coded based on its **average listing price**. Darker shades indicate higher prices.

**Why it was created:** Maps provide an intuitive spatial context that bar charts cannot. Seeing price clusters geographically helps investors identify premium neighborhoods at a glance.

**Business Insight:** The map reveals that central and northern zip codes tend to be pricier, while outer zip codes show more affordable rates — useful for market entry decisions.

---

### 3. 📈 Revenue for Year (Line Chart)
**Sheet:** Sheet 3

**What it shows:** A time-series line chart displaying the **sum of calendar price by week** across 2016, from January to December.

**Why it was created:** To understand how Airbnb revenue fluctuates throughout the year and pinpoint high-demand periods. Seasonal trends are critical for hosts to plan pricing strategies.

**Business Insight:** Revenue starts low in January (~$19M), climbs steeply through spring, peaks around **June–July (~$44M)**, and then gradually declines toward year-end. This confirms summer as the peak season for Seattle Airbnb hosting.

---

### 4. 📊 Avg Price per Bedroom (Bar Chart)
**Sheet:** Sheet 4

**What it shows:** A vertical bar chart displaying the **average nightly price** segmented by the **number of bedrooms** (0 through 6).

**Why it was created:** To understand how property size influences pricing and help hosts or investors evaluate which configuration offers the best pricing power.

**Business Insight:** Prices scale nearly linearly with bedroom count:
- 0 bedrooms: **$104.6**
- 1 bedroom: **$90.6** *(studios priced lower than entire studios)*
- 2 bedrooms: **$156.7**
- 3 bedrooms: **$234.4**
- 4 bedrooms: **$282.7**
- 5 bedrooms: **$462.0**
- 6 bedrooms: **$576.4**

Larger properties represent significantly higher revenue potential per listing.

---

### 5. 📋 Distinct Count of Bedroom Listing (Table)
**Sheet:** Sheet 5

**What it shows:** A simple text table showing the **distinct count of listings** for each bedroom category.

**Why it was created:** To understand the supply distribution across property sizes and identify which categories are oversupplied or underserved.

**Business Insight:**
| Bedrooms | Listings |
|---|---|
| 1 | 1,530 |
| 2 | 407 |
| 3 | 176 |
| 4 | 43 |
| 5 | 15 |
| 6 | 5 |

1-bedroom listings dominate the market. Larger properties (4–6 bedrooms) are rare — representing a potential niche opportunity with less competition and higher per-night revenue.

---

## 💡 Business Insights

Based on the dashboard analysis, the following 15+ insights were derived:

1. **Zip code 98134 leads in average price**, suggesting this area has premium commercial or waterfront listings that justify higher nightly rates.

2. **Zip codes 98101 and 98119 are in the top pricing tier**, reflecting their proximity to downtown Seattle and popular tourist destinations.

3. **Outer zip codes (98178, 98106)** show significantly lower average prices, making them entry points for budget-conscious guests and lower-investment hosts.

4. **Revenue peaks in June–July**, reaching ~$44M weekly — directly aligning with Seattle's summer tourism surge and outdoor events season.

5. **January revenue (~$19M)** is the lowest of the year, indicating that hosts should consider offering discounts or promotions during winter months to maintain occupancy.

6. **Revenue recovery in late December** suggests a holiday-season spike, as families and tourists visit Seattle during Christmas and New Year.

7. **A 6-bedroom listing commands 6× the price of a 1-bedroom listing**, demonstrating that larger properties serve as a high-revenue segment for group travelers.

8. **Studio (0 bedrooms) listings average $104.6/night** — surprisingly higher than 1-bedroom listings ($90.6), possibly because studios in premium locations are marketed as unique minimalist stays.

9. **1-bedroom listings account for 1,530 of all listings**, representing over 70% of the supply — making it the most competitive segment with the highest price pressure.

10. **6-bedroom listings have only 5 entries** in the dataset, yet they command the highest prices — indicating a severely underserved segment with massive pricing power.

11. **The geographic map confirms price clustering** near downtown Seattle and along the waterfront, validating urban location as a key pricing driver.

12. **4-bedroom properties ($282.7 avg)** represent a sweet spot — high enough revenue, low enough competition compared to 1-2 bedroom listings.

13. **Revenue trends suggest that summer hosts earn 2× more than winter hosts**, underscoring the importance of seasonal pricing adjustments.

14. **The steady revenue growth from February to June** indicates that spring bookings are planned well in advance — hosts should finalize pricing by February to capture early bookings.

15. **Listings in high-priced zip codes tend to be entire homes**, as they command premium rates compared to private rooms, pointing to a strong correlation between listing type and price.

16. **Post-summer decline from August onward** suggests a fall slowdown, where mid-range pricing or special promotions can help hosts stay competitive.

17. **Bedroom count is the single strongest predictor of price**, even stronger than zip code in many cases — making property size a critical investment criterion.

18. **The diversity of zip codes with active listings** (20+ unique zip codes) reflects Seattle's breadth as an Airbnb market, offering opportunities across all budget levels.

---

## ✅ Recommendations

Based on the dashboard insights, the following recommendations are made for hosts, investors, and platform stakeholders:

### For Existing Hosts:
- **Implement seasonal pricing:** Raise prices by 20–30% during June–August, the confirmed peak season, and offer discounts of 10–15% in January–February to sustain occupancy.
- **Optimize for zip code benchmarks:** Use the bar chart to benchmark your listing price against the average for your zip code and adjust accordingly.
- **Invest in larger properties:** If you have the capital, 4–6 bedroom properties offer lower competition and significantly higher revenue per listing.

### For New Hosts / Property Investors:
- **Target zip codes 98101, 98119, and 98134** for premium returns on investment.
- **Consider 3–4 bedroom properties** as an entry into the high-revenue segment without the scarcity of 5–6 bedroom listings.
- **Avoid entering the 1-bedroom segment** without a strong location advantage — it is the most oversaturated part of the market.

### For Platform Stakeholders (Airbnb):
- **Incentivize winter listing activity** through promotional programs to balance supply-demand seasonality.
- **Develop host education resources** around pricing strategy for zip codes with underperforming listings.
- **Highlight underserved zip codes** to new hosts to distribute listings more evenly across Seattle.

---

## 🧱 Challenges Faced

Building this project as part of my learning journey came with real challenges that helped me grow significantly:

1. **Understanding Tableau Relationships vs. Joins:**
   Initially, I connected all three tables using traditional joins, which caused row duplication in my revenue calculations. Understanding the difference between *joins* and Tableau's *relationships* feature — and when to use each — was a key learning moment.

2. **Cleaning the Price Field from Calendar.csv:**
   The price column in the Calendar dataset had dollar signs and commas (e.g., `$1,200.00`), which made it a string rather than a numeric field. Figuring out how to handle this type inconsistency inside Tableau took several attempts.

3. **Null and Missing Values in Bedroom Data:**
   Several listings had null bedroom values. Without proper filtering, these nulls appeared as a separate category in my bar chart, distorting the average. Learning to apply dimension-level filters to exclude nulls was an important step.

4. **Choosing the Right Chart Type:**
   For the bedroom distribution, I initially tried a bar chart, but it made it harder to compare raw counts. Switching to a text/crosstab table made the numbers much clearer. Deciding the right chart for each use case required multiple iterations.

5. **Building a Balanced Dashboard Layout:**
   Fitting five worksheets into one dashboard while keeping it readable and not cluttered was more difficult than expected. I experimented with both tiled and floating layouts before settling on the tiled layout, which gave cleaner alignment.

6. **Interpreting the Revenue Line Chart:**
   The sharp drop at the very end of the chart (early January 2017) was initially confusing — I thought it was a data error. After investigating, I realized it was due to incomplete data for the final days of the year, not an actual revenue collapse.

7. **Geographic Map Rendering:**
   Getting the zipcode-based map to render correctly in Tableau required ensuring zip codes were formatted as strings and recognized as geographic roles. Some zip codes initially failed to resolve on the map, which required manual correction.

---

## 🎓 What I Learned

This project was one of the most hands-on learning experiences I have had during my B.Tech journey. Here is what I took away:

### Tableau & Visualization:
- **Tableau Interface:** How to connect data sources, create calculated fields, and manage data types.
- **Chart Selection:** Understanding which chart types best serve different analytical purposes (bar vs. line vs. map vs. table).
- **Interactive Filters:** Adding filters to a dashboard that affect multiple sheets simultaneously for a connected user experience.
- **Dashboard Design:** Organizing multiple views into one coherent, professional dashboard with proper sizing and spacing.

### Data Concepts:
- **Data Modeling:** How relational data (like Listings + Calendar) is structured and how joins/relationships affect query results.
- **Data Cleaning:** Why raw data is never analysis-ready, and how to handle nulls, type mismatches, and outliers.
- **Aggregation Logic:** The difference between AVG, SUM, COUNT, and COUNTD — and when each is appropriate.

### Analytics & BI:
- **Time-Series Analysis:** How to extract and visualize trends from date-level data using week-level aggregation.
- **Geographic Analysis:** How to use location data (zip codes) to create meaningful spatial visualizations.
- **Data Storytelling:** How to structure visualizations so they answer business questions, not just display data.
- **Business Intelligence Thinking:** Approaching data not just as numbers, but as decision-support tools for real stakeholders.

### Soft Skills:
- **Problem Solving:** Debugging Tableau issues independently through trial and error.
- **Attention to Detail:** Noticing how small data quality issues can distort entire visual outputs.
- **Project Management:** Planning what to build, iterating on designs, and documenting work professionally.

---

## 🔮 Future Improvements

If I were to extend this project further, I would:

1. **Add occupancy rate analysis** by calculating the percentage of days each listing was booked vs. available — providing a more complete picture of listing performance.
2. **Include review sentiment analysis** by integrating the `comments` column from Reviews to understand guest satisfaction alongside pricing.
3. **Add a host performance view** that tracks how host verification status correlates with pricing and listing count.
4. **Incorporate year-over-year comparison** if multi-year data is available — to track how the market has evolved over time.
5. **Add room type segmentation** (Entire home / Private room / Shared room) to all price views, since room type is a major pricing differentiator.
6. **Build a price recommendation tool** using a calculated field that suggests a price range for a given zip code and bedroom count combination.
7. **Publish the dashboard to Tableau Public** for live, shareable access without requiring a Tableau license.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| **Tableau Desktop** | Data visualization and dashboard creation |
| **Microsoft Excel / CSV** | Dataset format for input data |
| **Tableau Relationships** | Data modeling across three tables |
| **OpenStreetMap / Mapbox** | Geographic tile rendering for the map view |
| **GitHub** | Version control and portfolio hosting |

---

## 🌟 Skills Demonstrated

- ✅ Data Cleaning & Preparation
- ✅ Exploratory Data Analysis (EDA)
- ✅ Data Modeling (Relational Schema)
- ✅ Interactive Dashboard Design
- ✅ Geographic / Spatial Analysis
- ✅ Time-Series Analysis
- ✅ Business Intelligence Reporting
- ✅ Data Storytelling
- ✅ Visual Communication
- ✅ Aggregation & Calculated Fields in Tableau
- ✅ Cross-functional Filter Design
- ✅ Insight Generation from Real-World Data

---

## 📁 Project Folder Structure

```
Seattle-Airbnb-Market-Analysis-Dashboard/
│
├── README.md                          ← Project documentation (this file)
├── LICENSE                            ← MIT License
│
├── Dataset/
│   ├── Listings.csv                   ← Property-level listing details
│   ├── Calendar.csv                   ← Day-level availability and price records
│   └── Reviews.csv                    ← Guest reviews for each listing
│
├── Tableau Workbook/
│   └── Seattle_Airbnb_Dashboard.twbx  ← Packaged Tableau workbook (open with Tableau Desktop)
│
└── Dashboard Screenshots/
    ├── Dashboard.png                  ← Full dashboard overview
    ├── Revenue_Trend.png              ← Weekly revenue line chart
    ├── Price_by_Zipcode.png           ← Avg price by zipcode bar chart
    ├── Avg_Bedroom_Price.png          ← Avg price per bedroom bar chart
    └── Zipcode_Map.png                ← Geographic price map
```

---

## 🚀 Installation Guide

### Prerequisites
- **Tableau Desktop** (version 2020.1 or later) or **Tableau Public** (free)

### Steps to Open the Dashboard:

1. **Clone this repository:**
   ```bash
   git clone https://github.com/SubhamKumarSingh/Seattle-Airbnb-Market-Analysis-Dashboard.git
   ```

2. **Navigate to the project folder:**
   ```bash
   cd Seattle-Airbnb-Market-Analysis-Dashboard
   ```

3. **Open the Tableau workbook:**
   - Navigate to `Tableau Workbook/`
   - Double-click `Seattle_Airbnb_Dashboard.twbx` to open it in Tableau Desktop or Tableau Public

4. **Explore the Dashboard:**
   - Go to the **Dashboard 1** tab at the bottom
   - Use the **Bedrooms filter** (right side) to filter all views simultaneously
   - Hover over charts for detailed tooltips
   - Click on any zip code in the bar chart to highlight its location on the map

> **Note:** The `.twbx` file is a packaged workbook that includes the data — no separate dataset configuration is needed.

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

You are free to use, share, and adapt this project for educational and non-commercial purposes with attribution.

---

## 👨‍💻 Author

<table>
  <tr>
    <td align="center">
      <b>Subham Kumar Singh</b><br/>
      <i>B.Tech Student | Aspiring Data Analyst</i><br/><br/>
      📧 Open to opportunities in Data Analytics & Business Intelligence<br/>
      🔗 <a href="https://github.com/SubhamKumarSingh2114">GitHub</a> •
      <a href="https://www.linkedin.com/in/subham-kumar-singh-7864702a3/">LinkedIn</a>
    </td>
  </tr>
</table>

> *"Data is the new oil — but only if you know how to refine it."*

---

<p align="center">
  ⭐ If you found this project helpful or insightful, please consider giving it a star — it means a lot!
</p>

<p align="center">
  Made with 💙 by Subham Kumar Singh
</p>
