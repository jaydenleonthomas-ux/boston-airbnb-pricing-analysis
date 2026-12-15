## Boston Airbnb Pricing & Superhost Analysis

An exploratory data analysis (EDA) of 3,444 Boston Airbnb listings using Python to uncover how location, room type, property capacity, and Superhost status impact nightly pricing.

## Key Findings

• Top Neighborhoods: North End ($366), Downtown ($361), and Bay Village ($331) command the highest median nightly rates (filtered to neighborhoods with 30+ listings).
• Room Type Breakdown: Entire homes/apartments dominate Boston inventory at a median of $297/night, while Hotel rooms average highest at $463 and Private rooms offer the most budget-friendly option at $113.
• The Superhost Premium: Overall, Superhosts charge a 26% higher median rate ($287 vs. $228), hold higher average ratings (4.86 vs. 4.66), and earn more than double the average reviews.
• Status vs. Property Size: Grouping listings by guest capacity (accommodates 1–8) confirms that Superhosts charge more across almost every property size (e.g., $387 vs. $278 for 5-guest properties), proving the premium is driven by Superhost status rather than larger homes.

## Tools & Methodology

• Tools: Python, Pandas, Matplotlib, Seaborn, Google Colab
• Data Cleaning: Removed currency formatting, handled missing values, excluded extreme price outliers (keeping listings between $1 and $2,000), and filtered out low-sample neighborhoods (<30 listings).

## Data Source

Dataset sourced from Inside Airbnb (Boston, MA listings).
