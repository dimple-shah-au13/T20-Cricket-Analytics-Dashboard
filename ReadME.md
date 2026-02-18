## 🏏 T20 Cricket Analytics Dashboard | Power BI Project

## 📌 Project Overview

This project focuses on analyzing T20 Cricket player performance using data-driven metrics and role-based classification.
The goal is to identify the best players for each role in a T20 squad by evaluating:

- Batting consistency
- Strike rate impact
- Boundary contribution
- Bowling efficiency
- Dot ball pressure

An interactive Power BI Dashboard was created to visualize insights and support team selection decisions.

## 🎯 Objective

The objective of this project is to build an end-to-end analytics solution that helps:

* Classify players into roles (Openers, Anchors, All-Rounders, Bowlers)
* Select top-performing players based on statistical criteria
* Provide an interactive Power BI dashboard for decision-making
* Automate data cleaning and processing using Python

## 🛠 Tools & Technologies Used

* **Power BI Desktop** (Dashboard + DAX Measures)
* Python (Pandas, NumPy) for data cleaning & transformation
* **Jupyter Notebook** for preprocessing pipeline
* **Web Scraping** (Player match statistics extraction)
* **Power Query** (ETL in Power BI)

## 📂 Dataset Information -->>>>

* **Dataset Name** : t20_json-files
* **File Used** : t20_csv_files
* **web_scraping_codes** : Scripts used to extract raw cricket data
* **Dashboard Tool** : Power BI
* **Notebook Cleaning File** : Data-Processing.ipynb

🔗 <a href="https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard/blob/main/dim_match_summary.csv">Dataset</a>

🔗 <a href="https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard/blob/main/dim_players.csv">Dataset</a>

🔗 <a href="https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard/blob/main/fact_bating_summary.csv">Dataset</a>

🔗 <a href="https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard/blob/main/fact_bowling_summary.csv">Dataset</a>


## 📊 Player Role Classification Criteria

- Players were categorized into different roles based on performance thresholds:

## 🟢 OPENERS
-------------

| Parameter        | Description          | Criteria |
| ---------------- | -------------------- | -------- |
| Batting Average  | Avg runs per innings | > 30     |
| Strike Rate      | Runs per 100 balls   | > 140    |
| Innings Batted   | Total innings played | > 3      |
| Boundary %       | Runs from boundaries | > 50%    |
| Batting Position | Order played         | < 4      |


## 🔵 ANCHORS / MIDDLE ORDERS
-----------------------

| Parameter        | Description           | Criteria |
| ---------------- | --------------------- | -------- |
| Batting Average  | Avg runs per innings  | > 40     |
| Strike Rate      | Runs per 100 balls    | > 125    |
| Innings Batted   | Total innings played  | > 3      |
| Avg Balls Faced  | Avg balls per innings | > 20     |
| Batting Position | Order played          | < 2      |


## 🟠 ALL-ROUNDERS / LOWER ORDERS
--------------------------

| Parameter           | Description          | Criteria |
| ------------------- | -------------------- | -------- |
| Batting Average     | Avg runs per innings | > 15     |
| Strike Rate         | Runs per 100 balls   | > 140    |
| Innings Batted      | Total innings played | > 2      |
| Batting Position    | Order played         | > 4      |
| Innings Bowled      | Total innings bowled | > 2      |
| Bowling Economy     | Runs per over        | < 7      |
| Bowling Strike Rate | Balls per wicket     | < 20     |


## 🔴 SPECIALIST FAST BOWLERS
-----------------------

| Parameter           | Description          | Criteria |
| ------------------- | -------------------- | -------- |
| Innings Bowled      | Total innings bowled | > 4      |
| Bowling Economy     | Runs per over        | < 7      |
| Bowling Strike Rate | Balls per wicket     | < 16     |
| Bowling Style       | Must be Fast Bowler  | = %Fast% |
| Bowling Average     | Runs per wicket      | < 20     |
| Dot Ball %          | Dot balls bowled     | > 40%    |


## 📈 Dashboard Visuals & Insights

The Power BI report enables:

* Top Openers selection by SR + Boundary %
* Middle-order anchors based on stability metrics
* Best All-Rounders combining batting + bowling impact
* Fast bowler shortlist using economy + dot ball pressure
* Interactive filters by player, team, match phase


## 📓 Jupyter Notebook -->>>>

You can view the full data cleaning and analysis notebook here:

🔗 **[View Notebook](https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard/blob/main/Data-Processing.ipynb)**



## 📷 Dashboard Interaction -->>>>

🔗 **[View T20 Cricket Dashboard](https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard/blob/main/T20_Cricket.pbix)**

⚠️ Note: This dashboard file must be opened using **Microsoft Power BI Desktop** by clicking on View raw.



## 🧹 Data Processing Workflow

1. Data collected through web scraping
2. Cleaned and transformed using Python notebook
3. Feature engineering performed:
   * Batting Avg
   * Strike Rate
   * Boundary %
   * Dot Ball %
4. Final dataset loaded into Power BI
5. Role-based filters applied using criteria rules


## 📷 Dashboard Preview

Here’s a preview of the interactive dashboard:

![Dashboard Screenshot](Images/Cricket-Dashboard-1.png)
![Dashboard Screenshot](Images/Cricket-Dashboard-2.png)
![Dashboard Screenshot](Images/Cricket-Dashboard-3.png)
![Dashboard Screenshot](Images/Cricket-Dashboard-4.png)
![Dashboard Screenshot](Images/Cricket-Dashboard-5.png)
![Dashboard Screenshot](Images/Cricket-Dashboard-6.png)
![Dashboard Screenshot](Images/Cricket-Dashboard-7.png)
![Dashboard Screenshot](Images/Cricket-Dashboard-8.png)


## 🚀 How to Run This Project
* Step 1: Clone Repository
- git clone https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard.git

* Step 2: Open Power BI Dashboard
- Launch Power BI Desktop
- Open: T20_Cricket.pbix

* Step 3: Run Data Processing Notebook (Optional)
- jupyter notebook Data-Processing.ipynb

## 📌 Future Enhancements

* Add live IPL/T20 API integration
* Build automated player recommendation system
* Include fielding metrics and match impact score
* Deploy dashboard online using Power BI Service


## 👩‍💻 Author

**Dimple Shah**
- Data Analyst | Excel | Power BI | Tableau | SQL | Python | Business Intelligence Enthusiast


## GITHUB -->>>>

🔗 <a href ="https://github.com/dimple-shah-au13/T20-Cricket-Analytics-Dashboard/tree/main">GITHUB</a>

## ⭐ Support

If you like this project, don’t forget to ⭐ star the repository on GitHub!
