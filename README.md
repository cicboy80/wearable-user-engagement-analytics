# Wearable User Engagement Analysis

## Overview

This project analyses behavioural usage data from Fitbit/Fitabase wearable fitness devices (33 participants, March–May 2016) to identify key engagement drivers and inform data-driven marketing and retention strategies for Bellabeat.

The objective was to investigate how activity patterns, sleep behaviour, and usage consistency relate to user engagement levels, and to translate analytical findings into actionable business recommendations.

---

## Business Problem

Wearable technology companies rely on sustained user engagement to drive long-term customer value. Understanding which behavioural patterns correlate with higher engagement can support:

- Targeted marketing campaigns
- Retention strategy design
- Feature development prioritisation
- User segmentation initiatives

This analysis aims to uncover measurable behavioural signals that differentiate high-engagement users from lower-engagement cohorts.

---

## Dataset

The dataset is a public Fitbit/Fitabase dataset (CC0 licence) collected via Amazon Mechanical Turk, containing:

- Daily activity levels (steps, distance, calories, active minutes)
- Hourly and minute-level intensity measurements
- Sleep duration and minute-level sleep data
- Heart rate (5-second intervals, 14 participants)
- Weight log entries (small subset of participants)
- Sleep day summaries (Month 2 only)

Data spans two time periods across 11 and 18 CSV files respectively. All data was cleaned, validated, filtered for non-wear days, and structured prior to analysis.

---

## Methodology

The analytical workflow followed a structured, reproducible approach:

### 1. Data Cleaning & Preprocessing
- Loaded all datasets using `readr::read_csv()` for automatic type parsing
- Standardised date formats using `lubridate`
- Verified participant alignment across time periods and data streams
- Filtered non-wear days (0 steps or < 600 minutes tracked)
- Flagged outliers using IQR-based detection (not removed, optionally excludable)
- Quantified and visualised missingness across all datasets

### 2. Feature Engineering
- Computed daily and weekly activity averages and percentages
- Derived usage consistency metrics (CV of steps, recording gaps, consecutive-day streaks)
- Calculated sleep efficiency (minutes asleep / time in bed)
- Aggregated heart rate to daily summaries (mean, resting proxy, max)
- Defined a composite **engagement score** (0–100) from usage frequency, active minutes, and feature breadth

### 3. Exploratory Data Analysis (EDA)
- Visualised activity and sleep distributions with confidence bands and error bars
- Identified hourly and daily step patterns
- Examined participant coverage across data streams
- Tracked weekly active user counts for dropout analysis

### 4. Statistical Analysis
- Conducted correlation analysis using `cor.test()` with p-values and 95% confidence intervals
- Applied Shapiro-Wilk normality tests and Q-Q plots; switched to Spearman rank correlation where assumptions were violated
- Used Bonferroni correction for multiple comparisons
- Applied **multiple linear regression** predicting calories from activity predictors, with diagnostic plots, confidence intervals, and nested model comparison via ANOVA
- Performed **power analysis** (`pwr::pwr.r.test`) to contextualise detectable effect sizes at n=33 and n=14
- Used **Wilcoxon rank-sum test** to compare engagement scores of weight loggers vs non-loggers

### 5. Segmentation Analysis
- Computed K-means clustering on engagement features (usage frequency, active minutes, feature breadth, step variability)
- Used elbow plot to select optimal cluster count
- Identified distinct behavioural cohorts and summarised cluster characteristics
- Visualised segments in feature space

---

## Key Findings

- **Distance and calories** show a strong positive association (large effect), plateauing at high distances
- **Very active minutes** are the strongest correlate of calories burned; the association is weaker for moderate and light activity
- **Sleep and activity intensity** show a weak linear association, consistent with the limited statistical power at this sample size
- **Engagement scores** vary widely; usage consistency (max streak) positively correlates with engagement
- **K-means clustering** reveals 3 distinct user segments with differing activity levels, usage patterns, and feature adoption
- **Weight loggers** tend to have higher engagement scores than non-loggers
- **Weekly active user counts** decline over the study period, indicating participant dropout
- **Peak step activity** occurs at 12 PM and 6–7 PM; Sunday is the least active day

---

## Business Recommendations

1. **Schedule notifications at 11:30 AM and 5:30 PM** — aligning with observed peak activity windows at 12 PM and 6–7 PM
2. **Target Sunday re-engagement campaigns** — Sunday has the lowest average step count; use "Start your week strong" challenges
3. **Segment users for personalised messaging** — tailor campaigns to high, moderate, and low engagement clusters
4. **Promote sleep tracking and weight logging** — users who adopt these features show higher engagement scores
5. **Implement structured onboarding (first 2–3 weeks)** — address early dropout with progressive challenges and milestone rewards

---

## Tools & Technologies

- R (IRkernel)
- dplyr, tidyr, readr, lubridate, ggplot2
- pwr (power analysis)
- Base R: stats::kmeans, stats::cor.test, stats::lm, stats::shapiro.test, stats::wilcox.test
- Jupyter Notebook

---

## Reproducibility

The notebook includes:

- Clear preprocessing steps with logged row counts before/after filtering
- Statistical assumption checking before each correlation analysis
- Power analysis to contextualise interpretability of results
- Effect size interpretation alongside all correlation values
- Documented assumptions and limitations

All analysis can be reproduced by running the notebook sequentially with a fresh R kernel.

---

## Project Structure

```
wearable-user-engagement-analytics/
│
├── README.md
├── CLAUDE.md
├── wearable_user_engagement_analysis.ipynb
├── data/
│   ├── Fitabase Data 3.12.16-4.11.16/   (11 CSV files)
│   └── Fitabase Data 4.12.16-5.12.16/   (18 CSV files)
├── outputs/
│   └── visualisations (optional exported charts)
└── requirements.txt
```

## Author

Clyde Cossey
Applied Data Scientist & Machine Learning Engineer
