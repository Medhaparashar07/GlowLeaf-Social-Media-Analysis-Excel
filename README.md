# GlowLeaf Skincare: Social Media Performance Analysis (Excel)

An end-to-end Excel project that takes a messy social media export for a **fictional skincare brand, GlowLeaf**, cleans it, and analyses which platforms, content formats, campaigns and posting times drive the best reach and engagement.

> **Note:** GlowLeaf and all data in this project are **fictional and synthetic**, created for portfolio practice.

![Dashboard overview](images/dashboard_overview.png)

## Project Goal

Answer four business questions about the brand's social media (Instagram, Facebook, LinkedIn):

1. Which content format performs best on each platform?
2. Which campaigns drive the most reach and engagement?
3. Does the day of the week matter?
4. Does the time of day matter?

## Dataset

- **720 posts** after cleaning (745 raw rows), April 2025 to March 2026
- **Platforms:** Instagram, Facebook, LinkedIn
- **Content types:** Carousel, Reel, Static Post, Story, Video
- **Fields:** date, time, platform, content type, campaign, message, reach, impressions, likes, comments, shares, saves, link clicks

## Tools Used

Excel, Power Query, formulas (SUM, IF, IFS, DATE), PivotTables, PivotCharts, Slicers

## Repository Structure

```
├── README.md
├── data/
│   ├── raw_data.xlsx          # Messy original data
│   └── cleaned_data.xlsx      # Cleaned with Power Query
├── analysis/
│   └── social_media_analysis.xlsx   # Helper columns, pivots, dashboard
└── images/                    # Dashboard and chart screenshots
```

## Step 1: Data Cleaning (Power Query)

The raw data was deliberately messy. I loaded it into Power Query and kept the raw file untouched.

| Step | Problem | Fix |
|---|---|---|
| 1 | 25 exact duplicate rows | Removed duplicates (745 to 720 rows) |
| 2 | Platform spelled many ways (IG, Insta, FB, LI, extra spaces) | Trimmed, lowercased, mapped to 3 clean values with a conditional column |
| 3 | Content type typos (Carosel, REELS, Image, Stories) | Standardised into 5 values |
| 4 | Campaign and message had mixed capitals and double spaces | Trimmed, replaced double spaces, applied consistent capitalisation |
| 5 | Post dates in 4 different formats | Converted all to one Date type with a custom column |
| 6 | Numbers stored as text ("12,450", "8.2K"), plus "N/A" and "-" | Converted to numbers; unusable values set to null (blank), not zero |
| 7a | Negative like counts | Replaced with blanks |
| 7b | Extreme Reach outliers (over 500,000) | Replaced with blanks |
| 7c | Rows where Reach was larger than Impressions (swapped) | Swapped values back |

Missing values were left blank instead of filled with zeros, so they would not pull averages down.

## Step 2: Helper Columns (Excel formulas)

| Column | Formula idea |
|---|---|
| Engagement | Likes + Comments + Shares + Saves |
| Engagement_Rate | Engagement ÷ Reach |
| Month | First day of the post's month |
| Time_Slot | Morning (before 12), Afternoon (12 to 16:59), Evening (17 to 19:59), Night (20 onward) |

## Step 3: Analysis and Dashboard

Six PivotCharts built from one table, with **Platform, Month and Campaign slicers** that filter all charts together.

## Key Insights

### 1. Content format matters most
**Carousel posts have the highest average engagement rate on all three platforms.**

| Platform | Carousel | Best of the other formats |
|---|---|---|
| Instagram | 8.04% | 5.62% (Reel) |
| LinkedIn | 6.25% | 4.08% (Video) |
| Facebook | 4.35% | 2.80% (Static Post, Story) |

![Engagement by content type](images/1_engagement_by_content_type.png)

Instagram is the strongest platform overall (6.19% average), followed by LinkedIn (4.68%) and Facebook (3.09%). The overall average is 5.04%.

### 2. Campaigns: Festive Radiance reaches more, Winter Repair engages best
- **Festive Radiance** has the highest average reach (16,056 per post), about 19% above the overall average of 13,516. Its engagement rate (4.93%) is slightly below average.
- **Winter Repair** has the highest engagement rate (5.16%). **Summer Glow** has the lowest (4.85%).

![Engagement by campaign](images/2_engagement_by_campaign.png)
![Reach by campaign](images/3_reach_by_campaign.png)

### 3. Day of the week makes little difference
Saturday is best (5.28%) and Tuesday is lowest (4.86%), a gap of only about 0.4 percentage points.

![Engagement by day](images/4_engagement_by_day.png)

### 4. Time of day also matters little
| Time slot | Avg engagement rate | Posts |
|---|---|---|
| Morning | 5.06% | 135 |
| Afternoon | 5.19% | 138 |
| Evening | 5.10% | 242 |
| Night | 4.85% | 205 |

Afternoon performs slightly best, and Night slightly worst. Most posts (62%) went out in the evening and at night, but those slots did not outperform the afternoon.

![Engagement by time slot](images/5_engagement_by_time_slot.png)
![Posts by time slot](images/6_posts_by_time_slot.png)

## Recommendations

1. **Post more carousels**, especially on Instagram and LinkedIn, since they lead on every platform.
2. **Prioritise Instagram** for engagement-led goals.
3. **Use Festive Radiance-style campaigns for awareness** (reach) and Winter Repair-style content for engagement.
4. **Do not over-optimise posting day or time.** Differences are small. Test afternoon posts, since they are under-used but perform best.

## Limitations

- The data is synthetic, so real-world patterns may differ.
- Differences between campaigns, days and time slots are small and were not tested for statistical significance.
- The `Message` field was cleaned but not analysed in this version. This would be a good next step.

## What I Learned

Cleaning messy data with Power Query, building calculated columns, using PivotTables and PivotCharts, connecting slicers across multiple pivots, and presenting findings with clear charts.

## Possible Next Steps

- Analyse which post messages drive the most engagement
- Recreate the pivots in SQL and the dashboard in Power BI or Tableau
