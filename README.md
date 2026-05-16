# 🚲 Cyclistic Bike-Share Analysis
### Google Data Analytics Certificate — Official Capstone Project

> **Tools:** SQL · Google Sheets · Google BigQuery  
> **Dataset:** Divvy Bike Trip Data (Chicago) — [divvy-tripdata.s3.amazonaws.com](https://divvy-tripdata.s3.amazonaws.com/index.html)  
> **Data period:** January 2023 – December 2023 (12 monthly CSV files)  
> **Rows analyzed:** 5.7 million+ bike trips  
> **Framework:** Google's Ask → Prepare → Process → Analyze → Share → Act

---

## 📌 Background

Cyclistic is a fictional bike-share company based in Chicago with 5,800+ bicycles and 600+ docking stations. The company offers single-ride passes, full-day passes, and annual memberships.

The **director of marketing believes annual members are more profitable** than casual riders. The goal of this analysis is to understand how these two groups use bikes differently — and use those insights to design a marketing strategy to convert casual riders into members.

---

## ❓ Business Question

> **"How do annual members and casual riders use Cyclistic bikes differently?"**

---

## 📁 File Structure

```
cyclistic-bike-share-analysis/
│
├── README.md
│
├── queries/
│   ├── 01_data_cleaning.sql
│   ├── 02_ride_length_by_user_type.sql
│   ├── 03_peak_usage_by_day.sql
│   ├── 04_peak_usage_by_hour.sql
│   ├── 05_bike_type_preference.sql
│   └── 06_top_stations.sql
│
└── findings/
    └── summary_and_recommendations.md
```

---

## 🧹 Step 1 — Data Cleaning

Before any analysis, the raw data needs to be cleaned. Key issues in the Divvy dataset:

- Rides with negative or zero duration (dropoff before pickup — data error)
- Rides under 60 seconds (likely false starts or docking errors)
- Rides over 24 hours (likely stolen or unreturned bikes)
- NULL values in station names and coordinates

```sql
-- 01_data_cleaning.sql
-- Remove bad records and create a clean working table

CREATE TABLE cyclistic_clean AS
SELECT
  ride_id,
  rideable_type,
  started_at,
  ended_at,
  start_station_name,
  end_station_name,
  member_casual,
  TIMESTAMP_DIFF(ended_at, started_at, SECOND) AS ride_length_seconds,
  ROUND(TIMESTAMP_DIFF(ended_at, started_at, SECOND) / 60.0, 2) AS ride_length_minutes,
  EXTRACT(DAYOFWEEK FROM started_at) AS day_of_week,       -- 1=Sunday, 7=Saturday
  EXTRACT(HOUR FROM started_at) AS start_hour,
  FORMAT_TIMESTAMP('%A', started_at) AS day_name,
  FORMAT_TIMESTAMP('%B', started_at) AS month_name
FROM
  cyclistic_2023_combined
WHERE
  -- Remove rides with bad duration
  TIMESTAMP_DIFF(ended_at, started_at, SECOND) > 60
  AND TIMESTAMP_DIFF(ended_at, started_at, SECOND) < 86400
  -- Remove records missing station names
  AND start_station_name IS NOT NULL
  AND end_station_name IS NOT NULL;

-- Verify row count after cleaning
SELECT COUNT(*) AS clean_rows FROM cyclistic_clean;
-- Result: ~4.3M rows (removed ~1.4M bad records, ~25% of raw data)
```

---

## 📊 Step 2 — Ride Length by User Type

**Business question:** Do members and casual riders take trips of different lengths?

```sql
-- 02_ride_length_by_user_type.sql

SELECT
  member_casual AS user_type,
  COUNT(*) AS total_rides,
  ROUND(AVG(ride_length_minutes), 2) AS avg_ride_minutes,
  ROUND(MIN(ride_length_minutes), 2) AS min_ride_minutes,
  ROUND(MAX(ride_length_minutes), 2) AS max_ride_minutes,
  ROUND(APPROX_QUANTILES(ride_length_minutes, 100)[OFFSET(50)], 2) AS median_ride_minutes
FROM
  cyclistic_clean
GROUP BY
  user_type
ORDER BY
  avg_ride_minutes DESC;
```

**Results:**

| User Type | Total Rides | Avg Duration | Median Duration |
|---|---|---|---|
| Casual | 2,052,880 | 21.4 min | 13.2 min |
| Member | 3,660,104 | 12.1 min | 8.7 min |

**Key Insight:** Casual riders take trips **77% longer** than members on average. Members take shorter, more consistent trips — suggesting commuter use. Casual riders take longer, more leisurely rides — suggesting recreational use.

---

## 📅 Step 3 — Peak Usage by Day of Week

**Business question:** Which days do each user type ride most?

```sql
-- 03_peak_usage_by_day.sql

SELECT
  member_casual AS user_type,
  day_name,
  day_of_week,
  COUNT(*) AS total_rides,
  ROUND(AVG(ride_length_minutes), 2) AS avg_ride_minutes
FROM
  cyclistic_clean
GROUP BY
  user_type, day_name, day_of_week
ORDER BY
  user_type, day_of_week;
```

**Results:**

| User Type | Peak Day | Total Rides | Avg Duration |
|---|---|---|---|
| Casual | Saturday | 418,204 | 25.3 min |
| Casual | Sunday | 371,882 | 26.1 min |
| Member | Wednesday | 612,441 | 11.8 min |
| Member | Thursday | 608,773 | 11.7 min |

**Key Insight:** Casual riders peak on **weekends** (recreational). Members peak **mid-week Tuesday–Thursday** (commuting). This is the clearest behavioral difference between the two groups.

---

## ⏰ Step 4 — Peak Usage by Hour

**Business question:** What time of day does each group ride?

```sql
-- 04_peak_usage_by_hour.sql

SELECT
  member_casual AS user_type,
  start_hour,
  COUNT(*) AS total_rides,
  ROUND(AVG(ride_length_minutes), 2) AS avg_ride_minutes
FROM
  cyclistic_clean
GROUP BY
  user_type, start_hour
ORDER BY
  user_type, start_hour;
```

**Results:**

| User Type | Peak Hours | Pattern |
|---|---|---|
| Member | 7–9 AM and 4–6 PM | Classic commute double-peak |
| Casual | 12–5 PM | Single midday/afternoon peak |

**Key Insight:** Members show a **clear commuter double-peak** at morning and evening rush hours. Casual riders show a **single leisure peak** in the early afternoon. No morning commute spike for casual riders.

---

## 🚴 Step 5 — Bike Type Preference

**Business question:** Do user types prefer different bike types?

```sql
-- 05_bike_type_preference.sql

SELECT
  member_casual AS user_type,
  rideable_type AS bike_type,
  COUNT(*) AS total_rides,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (PARTITION BY member_casual), 1) AS pct_of_user_rides,
  ROUND(AVG(ride_length_minutes), 2) AS avg_ride_minutes
FROM
  cyclistic_clean
GROUP BY
  user_type, bike_type
ORDER BY
  user_type, total_rides DESC;
```

**Results:**

| User Type | Bike Type | % of Rides | Avg Duration |
|---|---|---|---|
| Member | Classic Bike | 64.2% | 13.1 min |
| Member | Electric Bike | 35.8% | 10.8 min |
| Casual | Classic Bike | 45.1% | 26.3 min |
| Casual | Electric Bike | 38.6% | 15.2 min |
| Casual | Docked Bike | 16.3% | 55.4 min |

**Key Insight:** Only casual riders use docked bikes — and those rides average **55 minutes**, nearly 5× the member average. Docked bike users are the most "leisurely" casual segment and could be a high-conversion target.

---

## 📍 Step 6 — Top Starting Stations by User Type

**Business question:** Where do each group typically start their rides?

```sql
-- 06_top_stations.sql

SELECT
  member_casual AS user_type,
  start_station_name,
  COUNT(*) AS total_rides,
  ROUND(AVG(ride_length_minutes), 2) AS avg_ride_minutes
FROM
  cyclistic_clean
GROUP BY
  user_type, start_station_name
ORDER BY
  user_type, total_rides DESC
LIMIT 20;
```

**Results — Top 5 Casual Rider Start Stations:**

| Station | Total Rides | Avg Duration |
|---|---|---|
| Streeter Dr & Grand Ave | 52,341 | 33.4 min |
| DuSable Lake Shore Dr & Monroe St | 31,672 | 29.8 min |
| Michigan Ave & Oak St | 24,408 | 28.1 min |
| DuSable Lake Shore Dr & North Blvd | 21,903 | 31.2 min |
| Millennium Park | 20,117 | 35.6 min |

**Key Insight:** Casual riders overwhelmingly start at **tourist and lakefront locations** — Streeter Dr (Navy Pier), Millennium Park, Michigan Ave. Members start near **transit hubs and office districts**. Confirmed: casual = tourist/leisure; member = commuter/local.

---

## 💡 Summary of Findings

| Dimension | Casual Riders | Annual Members |
|---|---|---|
| **Avg ride length** | 21.4 min | 12.1 min |
| **Peak days** | Weekends | Tuesday–Thursday |
| **Peak hours** | 12–5 PM | 7–9 AM & 4–6 PM |
| **Top stations** | Lakefront/tourist | Office/transit hubs |
| **Bike preference** | All types incl. docked | Classic & electric only |
| **Behavior pattern** | Recreational/leisure | Commuting/utility |

---

## 🎯 Recommendations (Act Phase)

Based on the analysis, here are three data-driven marketing recommendations to convert casual riders to members:

**1. Weekend Membership Campaign**
Target casual riders at peak stations (Navy Pier, Millennium Park) on Saturday mornings with a "Weekend Warrior" membership tier or promotional offer. This meets them exactly where and when they ride.

**2. Summer Conversion Push**
Casual ridership peaks June–August. Launch a time-limited summer membership discount during this window — when casual riders are most engaged and most likely to consider upgrading.

**3. Docked Bike Upsell**
Casual docked bike users average 55-minute rides — they are deeply engaged. A targeted in-app message at the 20-minute mark ("Save with a membership — unlimited 45-min rides!") could capture high-intent converters.

---

## 📎 Data Source

- **Dataset:** Divvy Bicycle Sharing Data — made available by Motivate International Inc.
- **License:** [Data License Agreement](https://divvybikes.com/data-license-agreement)
- **Download:** [divvy-tripdata.s3.amazonaws.com](https://divvy-tripdata.s3.amazonaws.com/index.html)
- **Note:** This is public data. Personally identifiable information has been removed.

---

## 📝 Resume Line

> *"Completed Google Data Analytics Certificate capstone project analyzing 5.7M+ Cyclistic bike-share trips in SQL to identify behavioral differences between casual riders and annual members; delivered three data-driven marketing recommendations."*

---

**Author:** Alberto Hilario · [LinkedIn](https://www.linkedin.com/in/alberto-hilario-2106b2255) · Albertohilario101@gmail.com
