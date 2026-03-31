# 📊 Social Media Campaign Performance Analysis (Power BI Project)

## 📌 Project Overview

This project focuses on analyzing **global social media advertising performance** using **Power BI**.  
We worked with four datasets:

- `users.csv`
- `ads.csv`
- `ad_events_sample.csv`
- `campaigns.csv`

The goal is to build an **interactive dashboard** to evaluate campaign performance, user behavior, and ad effectiveness.

---

## 🧠 Business Objective

- Understand user engagement patterns
- Measure ad performance across platforms
- Identify high-performing audience segments
- Optimize campaigns using data-driven insights

---

## 📂 Dataset Description

| Dataset | Description |
|--------|------------|
| Users | User demographics (age, gender, country) |
| Ads | Ad details (platform, type, campaign) |
| Ad Events | User interactions (impressions, clicks, conversions) |
| Campaigns | Campaign-level information |

---

## 🧩 Data Model Design

Relationships created:

- `ad_events[user_id]` → `users[user_id]`
- `ad_events[ad_id]` → `ads[ad_id]`
- `ads[campaign_id]` → `campaigns[campaign_id]`

📌 Ensures a **star schema model** for efficient analysis.

---

## 📊 Data Visualization

### 📅 Users by Day of Week (Bar Chart)
- Shows distribution of users across weekdays

### ⏰ Users by Time of Day (Pie Chart)
- Categories:
  - Morning
  - Afternoon
  - Evening
  - Night

---

## ⚙️ Event Classification (DAX)

```DAX
Event Type Category = 
SWITCH(
    TRUE(),
    'ad_events'[eventtype] = "impression", "Impression",
    'ad_events'[eventtype] = "click", "Click",
    'ad_events'[eventtype] = "engagement", "Engagement",
    'ad_events'[eventtype] = "purchase", "Conversion",
    "Other"
)
```
## 📈 Core Metrics (DAX Measures)

```DAX
Total Impressions = 
CALCULATE(COUNTROWS('ad_events'), 'ad_events'[eventtype] = "impression")

Total Clicks = 
CALCULATE(COUNTROWS('ad_events'), 'ad_events'[eventtype] = "click")

CTR = 
DIVIDE([Total Clicks], [Total Impressions], 0)

Total Engagements = 
CALCULATE(COUNTROWS('ad_events'), 'ad_events'[eventtype] = "engagement")

Total Conversions = 
CALCULATE(COUNTROWS('ad_events'), 'ad_events'[eventtype] = "purchase")
```
## ⏱️ Time-Based Analysis

### 📊 DAX for Time Buckets

```DAX
Time of Day = 
SWITCH(
    TRUE(),
    HOUR('ad_events'[timestamp]) >= 6 && HOUR('ad_events'[timestamp]) < 12, "Morning",
    HOUR('ad_events'[timestamp]) >= 12 && HOUR('ad_events'[timestamp]) < 17, "Afternoon",
    HOUR('ad_events'[timestamp]) >= 17 && HOUR('ad_events'[timestamp]) < 21, "Evening",
    "Night"
)
```
## 📌 Insights to Answer

- Which **day of the week** has highest CTR?  
- Which **time-of-day** performs best for conversions?  

👉 Use:

- Line/Bar Chart → CTR by Day  
- Column Chart → Conversions by Time Bucket  

---

## 👥 Audience Segmentation

### 🎯 Segments Created

- Gender  
- Age Group  
- Country  

---

### 📊 Matrix Visualization

| Segment | Impressions | Clicks | CTR | Conversions |
|--------|------------|--------|-----|-------------|

---

### 📌 Advanced Metrics

```DAX
Conversion Rate = 
DIVIDE([Total Conversions], [Total Clicks], 0)
```
## 🔍 Key Insights

- Top 3 segments by CTR  
- Top 3 segments by Conversion Rate  

---

## 📱 Ad Performance Analysis

### 📊 Dimensions

- Platform → Facebook, Instagram  
- Ad Type → Video, Image, Carousel, Stories  

---

### 📈 Additional Metrics

```DAX
Engagement Rate = 
DIVIDE([Total Engagements], [Total Impressions], 0)
```
📌 Analysis Goals
Best performing platform–adtype combinations
Worst performing combinations
📊 Dashboard Design
🎯 KPI Cards (4)
Total Impressions
Total Clicks
CTR
Total Conversions
📈 Charts (2)
CTR by Day of Week
Conversions by Time of Day
🎛️ Dynamic Filters (1)

Slicer:

Platform
Campaign
Country
🚀 Key Learnings
Data Modeling (Star Schema)
DAX Calculations & Measures
KPI Design & Dashboarding
Audience Segmentation
Performance Optimization
🛠️ Tools Used
Power BI
DAX
Data Modeling
Data Visualization
📌 Conclusion

This dashboard helps marketing teams:

✔ Track campaign performance
✔ Identify high-value audiences
✔ Optimize ad strategies
✔ Improve ROI

## 📌 Analysis Goals

- Best performing platform–adtype combinations  
- Worst performing combinations  

---

## 📊 Dashboard Design

### 🎯 KPI Cards (4)

- Total Impressions  
- Total Clicks  
- CTR  
- Total Conversions  

---

### 📈 Charts (2)

1. CTR by Day of Week  
2. Conversions by Time of Day  

---

### 🎛️ Dynamic Filters (1)

**Slicer:**

- Platform  
- Campaign  
- Country  

---

## 🚀 Key Learnings

- Data Modeling (Star Schema)  
- DAX Calculations & Measures  
- KPI Design & Dashboarding  
- Audience Segmentation  
- Performance Optimization  

---

## 🛠️ Tools Used

- Power BI  
- DAX  
- Data Modeling  
- Data Visualization  

---

## 📌 Conclusion

This dashboard helps marketing teams:

✔ Track campaign performance  
✔ Identify high-value audiences  
✔ Optimize ad strategies  
✔ Improve ROI  

