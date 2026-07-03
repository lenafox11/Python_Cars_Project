## About this Dataset
I have meticulously compiled a comprehensive dataset on cars companies, models, engines, CC/battery capacities, horsepower, top speed, 0-100 km/h performance, prices (in US dollars), fuel types, seating capacity, and torque. This dataset is designed to serve car enthusiasts, automotive analysts, and students, enabling them to stay informed, conduct research, and work on impactful projects. Committed to supporting the global automotive community, I aim to continually enhance and expand this resource to empower innovation and informed decision making

Car Company Names: The manufacturer or brand of the car. Car Models: The specific name or series of the car. Engine Types: Information on engine specifications . CC/Battery Capacity: Engine displacement in cubic centimeters or battery capacity for electric cars. Horsepower (HP): The power output of the car's engine or motor. Top Speed: The maximum speed the car can achieve. 0-100 km/h Performance: The time it takes for the car to accelerate from 0 to 100 km/h. Price (in USD): The car's price listed in United States dollars. Fuel Type: Specifies whether the car uses petrol, diesel, electricity, or hybrid fuel systems. Seating Capacity: The number of passengers the car can accommodate. Torque: The rotational force the engine generates.

------------------------------
## Comprehensive Analysis of the Global Automotive Market (2025)
## Overview
Welcome to my analysis of the global car market, focusing on premium and high-performance vehicle brands. This project was created out of a desire to navigate and understand the automotive market trends, pricing strategies, and engineering capabilities more effectively. It delves into the top-performing, most powerful, and highest-priced vehicle metrics to help identify market standards and engineering milestones across world-renowned manufacturers.

The data is sourced from the Cars Datasets 2025 configuration, which provides a comprehensive foundation for my analysis, containing detailed information on company names, model names, engine types, battery capacities, horsepower metrics, maximum speeds, acceleration dynamics, prices, fuel types, and seating capacities. Through a series of Python scripts, I explore key questions such as brand market share by model count, dominant fuel distributions, performance leaders, and the complex relationship between vehicle pricing and absolute power output.
## The Questions
Below are the questions I want to answer in my project:

   1. What are the top 10 automotive companies by the total number of models available in the dataset?
   2. What are the dominant fuel types across the dataset, and how does the distribution look when comparing Petrol against alternative engine configurations?
   3. Which car brands and specific models establish the absolute limits of performance in terms of maximum speed and horsepower rankings?
   4. What is the overall price distribution spectrum (minimum, median, and maximum value brackets) across elite automotive brands?

## Tools I Used
For my deep dive into the automotive performance and pricing market, I harnessed the power of several key tools:

* Python: The backbone of my analysis, allowing me to clean the dataset, handle missing variables, and extract critical statistical insights. I also used the following Python libraries:

* Pandas Library: This was used to manipulate data structures, group attributes, and perform math normalization tasks.

* Matplotlib Library: I visualized custom advanced structures, including segmented power gauges and connected lollipop markers.

* Seaborn Library: Helped me create refined, multi-variable statistical visuals and categorical distribution charts.

* Jupyter Notebooks: The interactive interface used to develop, test, and run my execution fragments while preserving rich markdown document layouts.

* Visual Studio Code: My absolute go-to environment for writing scripts, diagnosing runtime operations, and executing global project components.

* Git & GitHub: Essential workflows for version control tracking, code safety preservation, and collaborating across development branches.

## Data Preparation and Cleanup
This section outlines the steps taken to prepare the data for analysis, ensuring absolute accuracy, numeric consistency, and usability across visualization models.
## Import & Clean Up Data
The process started by loading the structured dataset containing 1,218 rows and 11 columns. Initial structural analysis highlighted that almost all fields were parsed as generic text objects (Dtype: str), and several columns contained white spaces, mixed cases, and metric symbols (such as "cc", "hp", "km/h", "sec", and "$").

To solve this, column formatting was fully automated :

   1. Header Standardization: Converted all column names to lowercase and replaced whitespaces with clean underscores .
   2. Text Normalization: Column categorical values (e.g., company_names, engines) were stripped of leading/trailing spaces and forced to uppercase, while cars_names were modified using title case formatting.
   3. Advanced Numeric Regular Expressions: A specialized clean_number() Python function was created to isolate mathematical numbers from complex descriptive text structures:

```python
def clean_number(text):
    if pd.isna(text):
        return None
    text = str(text).replace(",", "").replace("$", "").strip()
    nums = [float(x) for x in re.findall(r"\d+\.?\d*", text)]
    if not nums:
        return None
    return sum(nums) / len(nums)
```

This loop extracted variables from structural data fields, handling entry notations such as ranges (e.g., "70-85 hp") by computing their mathematical average.
## Smart Missing Value Imputation
Running df.isna().sum() revealed a few gaps within the columns battery_capacity (5 missing), performance (6 missing), seats (12 missing), and cars_prices (1 missing). Instead of dropping rows, a Smart Imputation strategy was deployed :

```python
for col in cols_with_nan:
    # Fill in with the median of a specific model
    df[col] = df[col].fillna(df.groupby('cars_names')[col].transform('median'))
    # Fill remaining with overall column median
    df[col] = df[col].fillna(df[col].median())
```
This preserves the local statistical properties of specific car models before falling back to global column medians. The resulting clean dataset contains exactly 1,214 valid entries with no null attributes left.

## Analysis & Data Visualization
Once the dataset was perfectly standardized, a focused exploratory workflow was implemented.
### 1. Top 10 Companies By Number of Models
To evaluate brand diversity within our marketplace, the dataset was aggregated by tracking model concentration count per vehicle manufacturer.
## Visualize Data
```python
# Aggregating data for top 10 brandstop_10_companies = df['company_names'].value_counts().reset_index().head(10)
top_10_companies.columns = ['company_names', 'count']
# Generating the Seaborn vertical bar chart
sns.barplot(data=top_10_companies, x='company_names', y='count', hue='company_names', palette='viridis', legend=False)
```

![Top 10 Companies By Number of Models/Trending Top Skills foe Data Analyst in the US](/images/сharts/top_10_companies.png)
## Insights

* Market Volume Leader: NISSAN dominates the dataset composition with an incredible depth of 159 unique models, followed by VOLKSWAGEN with 107 models.
* Premium Scale: High-tier luxury and track-ready performance giants such as PORSCHE hold a highly competitive catalog of 96 specialized variants, outclassing volume manufacturers like KIA and FORD within this statistical sample.

------------------------------
## 2. Fuel Infrastructure: Petrol vs. Alternative Configuration Details
This chart evaluates the adoption rate of modern electric, hybrid, and alternative motorizations against long-standing combustion standards.
## Visualize Data
A combined compound graphic layout was built containing a left-hand side percentage Pie chart mapped directly to a right-hand side detail stacked Bar chart using geometric ConnectionPatch line borders.

![Petrol vs. Alternative Fuel Types](/images/сharts/petrol_vs_altrenative.png)
## Insights

* The Dominance of Petrol: Standard Petrol power setups continue to command the highest market presence, accounting for 73.6% of all vehicles cataloged.
* Alternative Breakdown: Within the 26.4% sector reserved for alternative powertrains, standard Diesel vehicles lead with 34% internal share, closely supported by purely Electric vehicles (EVs) at 31% and flexible Hybrids at 25%.

------------------------------
## 3. Absolute Limits of Engineering: Speed & Horsepower Leaderboards
To determine which automotive groups dominate extreme speed and performance scales, custom metrics were compiled.
## Visualize Data
A horizontal Seaborn distribution bar plot was designed to extract absolute peak velocities, paired with custom Segmented Gauge (Speedometer) Scales to map exact brand averages against extreme capacity windows.
![Fastest Model By Brand](/images/сharts/fastest_model.png)



| № | Company | Hp|
| :--- | :--- | :--- |
| 1 | NISSAN | 2 488,00 |
| 2 | BUGATTI | 1 850,00 |
| 3 | TESLA | 1 288,00 |
| 4 | ASTON MARTIN | 1 160,00 |
| 5 | GMC | 1 000,00 |
| 6 | FERRARI | 963,00 |
| 7 | LAMBORGHINI | 819,00 |
| 8 | FORD | 760,00 |
| 9 | MERCEDES | 751,00 |
| 10 | PORSCHE | 750,00 |


![Horsepower Performance](/images/сharts/horsepower_performance.png)

## Insights

* Velocity Supreme: BUGATTI sets the ultimate performance standard, recording a maximum vehicle top speed of 500 km/h. TESLA and ASTON MARTIN share a matching second place limit at 402 km/h.
* Power Output Discrepancy: While NISSAN tracks the maximum potential horsepower rating within its extreme custom configurations (2,488 HP), the custom segmented gauges demonstrate that PORSCHE maintains a significantly higher operational mean baseline (463 HP average) across its consumer options compared to volume makers like JEEP (319 HP average).

------------------------------
## 4. Market Pricing Spectra Across Elite Automotive Brands
To find out how elite vehicle manufacturers price their fleets, this chart analyzes premium vehicle cost structures.
## Visualize Data
A stylized Dumbbell / Lollipop Chart was constructed. It uses light-gray horizontal span bars (plt.hlines) capped with vibrant, multi-layered data points to display minimum, median, and peak maximum pricing tiers across selected performance manufacturers.

## Rendering horizontal dumbbell connection spans
```python
plt.hlines(y=df_range['company_names'], xmin=df_range['min'], xmax=df_range['max'], color='#E0E0E0', linewidth=4)# Scatter layers for statistics
plt.scatter(df_range['min'], df_range['company_names'], color='#1f77b4', s=120, label='Min Price')
plt.scatter(df_range['median'], df_range['company_names'], color='#9467bd', s=120, label='Median Price')
plt.scatter(df_range['max'], df_range['company_names'], color='#ff7f0e', s=120, label='Max Price')
```
![Price_Ranges](/images/сharts/price_ranges.png)
## Insights

* Premium Pricing Variance: PORSCHE showcases an incredibly broad pricing structure, starting from consumer luxury models at $58K and climbing all the way to extreme performance vehicles priced at $750K, holding a solid mid-point median of $138K.
* Elite Consistency: While brands like MERCEDES and AUDI have entry models starting under $50K ($46K and $35K respectively), their tight positioning around a $64K to $70K median bracket highlights a highly consistent and focused core pricing strategy aimed squarely at executive buyers.

------------------------------
## What I Learned
Throughout this project, I deepened my understanding of the automotive job market and enhanced my technical skills in Python, especially in data manipulation and visualization. Here are a few specific things I learned:

* Advanced Python Usage: Utilizing libraries such as Pandas for data manipulation, Seaborn and Matplotlib for data visualization, and other advanced custom scripting components helped me execute multi-layered plotting designs efficiently.
* Data Cleaning Importance: I learned that thorough text parsing and regular expression filtering are critical before any visualization can be constructed, ensuring numbers aren't compromised by descriptive string suffix components.
* Strategic Architectural Analysis: Developing functional automated scripts (like our gauge clusters) highlighted the efficiency of building reusable functions to compile statistics across independent categorical variables dynamically.

## Insights
This project provided several general insights into the current automotive manufacturing landscape:

* Performance and Value Correlation: There is a clear relationship between the engineering limits of a vehicle and its price spectrum. Extreme performance benchmarks require massive premium price brackets.
* Evolution of Powertrains: While alternative power solutions (EVs and Hybrids) are capturing significant market share, the classic Petrol infrastructure remains the primary backbone of global scale production.

## Challenges I Faced
This project was not without its challenges, but it provided good learning opportunities:

* Data Inconsistencies: Handling numerical fields captured as text containing a mix of text flags, hyphens, and currency symbols required building flexible cleaning functions.
* Complex Data Visualization: Designing the compound connection patch lines for the pie-to-bar chart and managing the coordinate transformations for custom gauge needles required detailed layout configurations.

## Conclusion

This exploration into the automotive market database has been incredibly informative, highlighting the critical metrics and engineering trends that shape this evolving field. The insights gained enhance my global understanding of vehicle market positions and provide actionable data guidance. This project serves as a solid analytical foundation for future machine learning pricing models and underscores the value of structured data storytelling.





