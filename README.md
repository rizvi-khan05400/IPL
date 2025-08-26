# 📊 IPL Data Analysis Project

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Indian Premier League (IPL) dataset (`matches.csv`). The goal is to clean, preprocess, and analyze match data to extract meaningful insights such as most successful teams, popular venues, toss decisions, and more.

---

## ⚙️ Technologies Used

* **Python**
* **Pandas** – data manipulation & preprocessing
* **NumPy** – numerical computations
* **Matplotlib** – data visualization
* **Seaborn** – statistical plots

---

## 📂 Dataset

The dataset used: `matches.csv`

* Contains details of IPL matches across multiple seasons.
* Columns include `id`, `season`, `city`, `date`, `team1`, `team2`, `toss_winner`, `winner`, `venue`, `umpires`, etc.

---

## 🔑 Key Steps

### 1. Data Loading

* Loaded IPL dataset using Pandas.
* Explored dataset using `.head()`, `.columns`, and `.info()`.

### 2. Data Preprocessing

* Checked and handled missing values.

  * Filled missing values in **city** and **umpires** with `"Unknown"`.
  * Dropped unnecessary column `umpire3`.
* Converted `date` column into proper datetime format.

### 3. Data Analysis & Visualizations

* **Matches per Season:** Identified seasons with the most matches.
* **Top Venues:** Found top 10 venues with the highest number of matches.
* **Team Wins:** Counted matches won by each team.
* **Toss Decisions:** Analyzed toss choices (bat/field) and their impact.
* **Player of the Match:** Identified top performers.
* **Duckworth–Lewis Method:** Checked matches affected by D/L method.

---

## 📊 Visualizations

* Bar charts for matches per season.
* Bar charts for top venues.
* Bar charts for team wins.
* Graphs for toss decisions and win percentages.

---

## 📈 Insights

* Certain seasons had significantly more matches than others.
* Some venues (like Eden Gardens, Wankhede, etc.) hosted the most matches.
* Specific teams consistently dominated across seasons.
* Toss decisions influenced match outcomes but not always significantly.
* A few players frequently won the "Player of the Match" award.

---

## 🚀 Skills Applied

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Statistical Insights Extraction
* Data Visualization with Matplotlib & Seaborn
* Python Programming & Pandas operations

---

## 📌 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/ipl-analysis.git
   cd ipl-analysis
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook:

   ```bash
   jupyter notebook ipl.ipynb
   ```

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

✨ **Contributions are welcome!** If you’d like to enhance this project, feel free to fork and submit a pull request.
