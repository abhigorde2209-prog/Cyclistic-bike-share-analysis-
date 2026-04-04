# 🚴 Cyclistic Bike-Share Case Study

## 📌 Project Overview
This project analyzes Cyclistic bike-share data to understand **how annual members and casual riders use bikes differently**.  
The goal is to uncover **actionable insights** that help Cyclistic’s marketing team convert casual riders into **annual members**, increasing long-term profitability.

---

## 🎯 Business Task
Analyze differences in riding behavior between **casual riders** and **annual members** to support marketing strategies aimed at increasing annual memberships.

---

## 🗂️ Dataset Description
- **Source:** Cyclistic bike-share trip data (12 months)
- **Key Fields Used:**
  - `member_casual`
  - `rideable_type`
  - `started_at`, `ended_at`
  - `ride_length`
  - `day_of_week`
  - `month`

---

## 🧹 Phase 1–2: Data Cleaning & Preparation
Steps performed in R:
- Removed invalid or negative ride durations
- Converted timestamps to proper date-time formats
- Created new variables:
  - `ride_length` (minutes)
  - `day_of_week`
  - `month`
- Standardized categorical variables
- Filtered out incomplete or inconsistent records

**Tools Used:**  
`R`, `tidyverse`, `lubridate`, `dplyr`

---

## 🔍 Phase 3–4: Exploratory Data Analysis (EDA)

### 👥 User Type Distribution
- Members: **~64% of total rides**
- Casual riders: **~36% of total rides**

### 🚲 Bike Type Usage
- Electric bikes dominate overall usage
- Casual riders show a strong preference for electric bikes
- Members use both bike types more evenly

### ⏳ Ride Duration Analysis
- Casual riders:
  - Longer average ride duration
  - Higher median ride time
- Members:
  - Shorter, more consistent rides

### 📅 Day of Week Patterns
- Casual riders:
  - Peak usage on **weekends (Saturday & Sunday)**
- Members:
  - Peak usage on **weekdays**
  - Strong commuting behavior

### 🌞 Monthly / Seasonal Trends
- Casual riders:
  - Peak activity from **May to August**
- Members:
  - Consistent usage throughout the year
- Winter months show reduced activity for both groups

---

## 📊 Phase 5: Data Visualizations
Visualizations created using **ggplot2**:
- Bar charts: user type & bike type distribution
- Boxplots: ride duration by user type
- Scatterplots: ride duration vs bike type
- Line charts: monthly ride trends
- Stacked bars: weekday vs weekend usage

These visuals reinforced behavioral differences between casual riders and members.

---

## ✅ Final Business Insights

- Casual riders take **longer, leisure-oriented rides**, mainly on weekends and during summer.
- Members take **shorter, frequent rides**, indicating commuting behavior.
- Electric bikes are **highly popular among casual riders**.
- Casual riders show **strong seasonal and weekend engagement**.
- Casual riders represent a **high-value conversion opportunity**.

---

## 🎯 Strategic Marketing Recommendations

- **Weekend Membership Promotions**  
  Target casual riders active on Saturdays and Sundays.

- **Seasonal Conversion Campaigns (May–August)**  
  Launch promotions during peak casual usage periods.

- **Personalized Digital Messaging**  
  Use ride history to highlight cost savings:
  > “You rode 12 times last month — switch to membership and save!”

- **Electric Bike–Focused Marketing**  
  Position electric bikes as a premium yet cost-effective membership benefit.

---

## 🧠 Final Conclusion
Casual riders are not low-value users — they are **highly engaged, frequent riders** who would benefit financially from annual memberships.  
By targeting **timing (weekends & summer)**, **bike preference (electric bikes)**, and **personalized usage insights**, Cyclistic can effectively convert casual riders into long-term members.

---

## 🛠️ Tools & Technologies
- **R**
- **tidyverse**
- **ggplot2**
- **lubridate**
- **R Markdown**
- **R Programming**

---
