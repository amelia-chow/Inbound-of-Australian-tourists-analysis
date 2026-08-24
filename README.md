# Inbound-of-Australian-tourists-analysis
An analysis on the behaviours, trends and profile of australian tourists

# Project Overview
An exploratory data analysis and segmentation study on inbound Australian visitors to Singapore, evaluating tourist demographics, travel patterns, expenditure behavior, and activity engagement.

This project was developed as part of an assessment test for the Singapore Tourism Board (STB) to generate actionable data-driven insights and strategic tourism recommendations.

Full analysis notebook: STB_Assessment_Amelia_Chow.ipynb

# Project Objectives
- Understand Australian Visitor Demographics: Analyze traveler profile distributions including age brackets, gender splits, and travel frequencies.
- Deconstruct Travel & Booking Behaviors: Examine modes of arrival and departure, carrier choices (LCC vs. FSC), length of stay, and purpose of visit (POV).
- Evaluate Expenditure Patterns: Quantify per capita expenditure (PCE) across key categories including accommodation, food & beverage, shopping, transport, and sightseeing/attractions.
- Identify Activity & Attraction Preferences: Map key activities and touchpoints engaged by Australian tourists to guide targeted marketing strategies.

# Dataset
Source: STB Inbound Tourism Survey Dataset (A&I Assessment - Dataset.xlsx)
Sample Size: 1,883 respondents across 57 survey attributes (demographics, itinerary routes, transit stops, multi-category expenditure, and activity flags).

🛠️ Tools & Libraries Used
- Python (Data cleaning, transformation, and statistical analysis)
- Pandas & NumPy (Survey data manipulation and aggregation)
- Matplotlib & Seaborn (Visualizations, distributions, and demographic profiles)
- Jupyter Notebook (Interactive EDA environment)
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📁 Project Workflow
1. 🧹 Data Cleaning & Preparation
- Handled missing values across routing fields (Q85a_LastCountry, Q115a_NextCountry) and survey item flags (e.g., C8b_1_7).
- Formatted and mapped categorical variables including age ranges, accommodation types, carrier classes, and purpose of visit (POV).
- Validated expenditure components (PCEshop, PCEacc, PCEfnb, PCEtran, PCESightAttrEnt, PCEothr) against total spend (sum) and survey weights (total_weight).

2. 📈 Exploratory Data Analysis (EDA)
- Visitor Segmentation: Segmented travelers across leisure, business, transit, and visiting friends & relatives (VFR).
- Spending Distribution Analysis: Breakdown of weighted spending across accommodation, F&B, shopping, and attraction admissions.
- Cross-Border Travel Routes: Evaluated multi-city transit behaviors identifying origin and next-destination corridors for Australian travelers.

3. 📊 Visualizations & Key Takeaways
- Expenditure Breakdown: Identified high-yield spending categories (accommodation and F&B driving the largest share of wallet).
- Demographic vs. Purpose Mapping: Highlighted key age demographics dominating leisure travel vs. business corridors.
- Activity Engagement Matrix: Uncovered high-affinity attractions, dining experiences, and cultural touchpoints among Australian visitors.

4. 💡 Strategic Recommendations
- Targeted Marketing Campaigns: Tailor promotional packages to high-spending Australian visitor segments.
- Transit-to-Stay Conversions: Formulate stopover packages targeting multi-destination transit travelers.
- Experience Optimization: Expand dining and attraction offerings tailored to distinct family and solo-traveler profiles.
