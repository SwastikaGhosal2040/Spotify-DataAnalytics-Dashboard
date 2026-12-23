# Spotify-DataAnalytics-Dashboard

## Project Overview

This project focuses on analyzing user behavior and engagement patterns on the Spotify platform through an interactive data dashboard built using Google Sheets. The dataset consists of 5000 users and captures key metrics such as age, listening hours, playlist creation, skips per day, inactivity, subscription types, and device preferences.

The objective of this project is to derive actionable insights into user engagement, subscription distribution, and content preferences to support better decision-making. The dashboard includes visualizations such as year-wise user signup trends, subscription type analysis, primary device usage distribution, genre preferences, country-wise playlist activity, and future feature demand.

Through data cleaning, transformation, and visualization, the project enables a comprehensive understanding of user trends, helping identify opportunities for improving user retention, optimizing subscription strategies, and enhancing personalized user experience.

<img width="1536" height="1024" alt="Spotify_vibes" src="https://github.com/user-attachments/assets/9c5870f8-b602-4741-87fa-4652b4568014" />

## File Details

- **File Link:** [Open the dashboard in Google Sheets](https://docs.google.com/spreadsheets/d/1d2uCdgnSsw2nNGiNuPAhx68zaGCy19bZGtwalYNs9D4/edit?usp=sharing)
- **Total Records:** 5000
- **Source of Data:** [Spotify User Behavior And Pattern (Kaggle)](https://www.kaggle.com/datasets/sahilislam007/spotify-user-behavior-and-pattern)
- **Raw Dataset:** [Open the raw dataset in Google Sheets](https://docs.google.com/spreadsheets/d/19Kq1lvygQgjLHZTvZ_ljFd-uCXUfY14OyWm0Z6_QiZg/edit?usp=sharing) (contains 50,000 rows)
- **Cleaned Dataset:** [Open the cleaned dataset in Google Sheets](https://docs.google.com/spreadsheets/d/1urghZMoUbVk8gsyPgKCkzFrn6BS5wq_7pqpkMsFQmrs/edit?usp=sharing) (contains 5,000 rows)

 ## Data Dictionary

| Column Name                          | Description                                                                 | Data Type |
|--------------------------------------|-----------------------------------------------------------------------------|----------|
| user_id                              | Unique identifier assigned to each user.                                   | Integer  |
| country                              | Country where the user is located.                                         | String   |
| age                                  | Age of the user.                                                           | Integer  |
| signup_date                          | Date when the user registered on the platform.                            | Date     |
| Year                                 | Extracted year from signup_date used for trend analysis.                  | Integer  |
| subscription_type                    | Type of subscription plan (Free, Premium, Family, Student).               | String   |
| subscription_status                  | Indicates whether the subscription is active or inactive.                 | String   |
| months_inactive                      | Number of months the user has been inactive.                              | Integer  |
| inactive_3_months_flag               | Binary flag indicating inactivity for 3 months or more (0 = No, 1 = Yes). | Integer  |
| ad_interaction                       | Indicates whether the user interacted with advertisements (Yes/No).       | String   |
| ad_interaction_encoded               | Encoded version of ad interaction (0 = No, 1 = Yes).                      | Integer  |
| ad_conversion_to_subscription        | Indicates if ad interaction led to subscription (Yes/No).                 | String   |
| ad_conversion_to_subscription_encoded| Encoded version of conversion (0 = No, 1 = Yes).                          | Integer  |
| music_suggestion_rating_1_to_5       | User rating (1–5 scale) for music recommendation system.                  | Integer  |
| avg_listening_hours_per_week         | Average weekly listening time in hours.                                   | Float    |
| favorite_genre                       | Most frequently listened music genre.                                     | String   |
| most_liked_feature                   | Feature most liked by the user.                                           | String   |
| desired_future_feature               | Feature the user wants to see added or improved.                          | String   |
| primary_device                       | Main device used (Mobile, Desktop, Tablet, etc.).                         | String   |
| playlists_created                   | Number of playlists created by the user.                                  | Integer  |
| avg_skips_per_day                    | Average number of songs skipped per day.                                  | Integer  |            

## Dataset Features

###  Primary Key
- `user_id` — Unique identifier for each user in the dataset

###  Numerical Features
- age  
- months_inactive  
- music_suggestion_rating_1_to_5  
- avg_listening_hours_per_week  
- playlists_created  
- avg_skips_per_day  

###  Categorical Features
- country  
- subscription_type  
- subscription_status  
- favorite_genre  
- most_liked_feature  
- desired_future_feature  
- primary_device  

###  Binary / Encoded Features
- inactive_3_months_flag  
- ad_interaction_encoded  
- ad_conversion_to_subscription_encoded  

###  Date / Time Features
- signup_date  
- Year (derived from signup_date for trend analysis)

## Key Insights & Statistics

###  Overall User Metrics
- Total Users: 5000  
- Average Age: 37.94 years  
- Average Weekly Listening Hours: 9.97 hrs  
- Average Playlists Created: 8.02  
- Average Skips per Day: 10.06  
- Average Rating (Music Recommendation): 3.68  

---

###  User Growth Trends
- User signups show a generally stable trend from 2018 to 2025.  
- Peak growth observed around 2019–2020.  
- A noticeable drop is seen in recent years, indicating slowing user acquisition.  

---

###  Subscription Insights
- Free subscription users dominate the platform significantly.  
- Premium Individual plans have higher engagement compared to Duo and Family plans.  
- Student plans show comparatively lower user counts.  

---

###  Device Usage Patterns
- Users are almost evenly distributed across devices.  
- Mobile and Smart Speaker users slightly lead usage.  
- Desktop and Tablet usage remains comparatively lower.  

---

###  Genre Preferences
- Electronic and Jazz genres are among the most popular.  
- Indie and Pop genres also show consistent engagement.  
- Minimal variation across genres indicates diverse user preferences.  

---

###  Geographic Insights
- Countries like France, Germany, and India show higher playlist creation activity.  
- Global distribution indicates widespread usage across multiple regions.  

---

###  Feature Demand Insights
- Most demanded features:
  - Concert Alerts  
  - Better AI Recommendations  
  - Lyrics Translation  
- Indicates users prefer personalization and live experience enhancements.  

---

###  Engagement & Behavior Insights
- Average inactivity is relatively low (1.53 months), indicating good user retention.  
- High skip rate (10+ per day) suggests users are actively exploring content.  
- Moderate rating (3.68/5) shows room for improvement in recommendation systems.  

## Future Suggestions

###  Improve Recommendation System
- The average music recommendation rating (3.68/5) indicates scope for improvement.  
- Implement advanced AI/ML-based recommendation models to deliver more personalized content.  

---

###  Optimize Subscription Strategy
- A large portion of users are on the Free plan.  
- Introduce targeted promotions, student discounts, and feature-based upgrades to convert free users into premium subscribers.  

---

###  Implement High-Demand Features
- Based on user preferences, focus on developing:
  - Concert Alerts  
  - Better AI Recommendations  
  - Lyrics Translation  
- These features can significantly enhance user engagement and satisfaction.  

---

###  Reduce Song Skipping Behavior
- High average skips per day (10.06) indicate dissatisfaction with current content recommendations.  
- Improve playlist curation and introduce smarter auto-play algorithms.  

---

###  Enhance Cross-Device Experience
- Users are distributed across multiple devices (mobile, desktop, smart speakers).  
- Ensure seamless synchronization and optimized UI/UX across all platforms.  

---

###  Regional Content Strategy
- Countries like France, Germany, and India show higher engagement levels.  
- Introduce region-specific playlists and localized content to boost retention.  

---

###  Reduce User Inactivity
- Although inactivity is relatively low, further improvements can be made through:
  - Push notifications  
  - Personalized recommendations  
  - Re-engagement campaigns  

---

###  Data-Driven Marketing
- Use user behavior data (genre preference, device usage, listening patterns) to run targeted marketing campaigns and improve ROI.

 ## Focused Outcomes

- Successfully analyzed user behavior data of 5000 Spotify users to identify patterns in engagement, subscription usage, and content preferences.  

- Built an interactive dashboard using Google Sheets to visualize key metrics such as listening hours, playlist creation, skips per day, and user inactivity.  

- Identified that a majority of users are on the Free subscription plan, indicating a strong opportunity for premium conversion strategies.  

- Discovered that user engagement is consistent across different devices, with slight dominance of mobile and smart speaker usage.  

- Analyzed genre preferences and found diverse listening patterns, with genres like Electronic, Jazz, and Pop showing strong user interest.  

- Highlighted high skip rates (10+ per day), indicating the need for improvement in recommendation systems and playlist curation.  

- Observed that user inactivity is relatively low, suggesting good retention but with scope for further engagement strategies.  

- Identified key feature demands such as Concert Alerts, Better AI Recommendations, and Lyrics Translation, providing direction for future product enhancements.  

- Provided data-driven insights that can support business decisions related to user retention, subscription optimization, and personalized user experience.

## Dashboard Image

![Spotify dashboard](./Spotify_dashboard.png)

## Data Cleaning Notes

- Removed duplicate and incomplete records to ensure data accuracy.  
- Standardized categorical fields (country, subscription_type, genre) for consistency.  
- Converted data types for numerical and date columns.  
- Extracted **Year** from signup_date for trend analysis.  
- Created derived columns:
  - inactive_3_months_flag to identify inactive users  
  - Encoded variables for ad interaction and subscription conversion  
- Verified data ranges (age, ratings) and ensured consistency across the dataset.

**Explore the interactive dashboard:** [Open the interactive dashboard in Google Sheets](https://docs.google.com/spreadsheets/d/1J7rQ1BzEMbAvREyL9dkMrHv3BnRRCvVLvwgzTU7eax4/edit?usp=sharing)
