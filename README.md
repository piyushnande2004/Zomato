# 🍽️ Zomato Data Analysis Project

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on Zomato restaurant data using Python. The goal is to discover insights about restaurant types, customer preferences, ratings, votes, online ordering trends, and average spending patterns through data visualization and statistical analysis.

## 🎯 Objectives

* Analyze different types of restaurants listed on Zomato.
* Identify which restaurant category receives the most votes.
* Study rating distributions across restaurants.
* Understand customer spending preferences.
* Compare ratings between online and offline ordering modes.
* Visualize trends using charts and graphs.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

## 📂 Dataset Information

The dataset contains information about restaurants, including:

* Restaurant Name
* Online Order Availability
* Table Booking Availability
* Ratings
* Votes
* Approximate Cost for Two People
* Restaurant Type

## 🔍 Data Preprocessing

* Loaded dataset using Pandas.
* Cleaned and transformed rating values.
* Converted rating data into numerical format.
* Checked data types and dataset structure.

## 📊 Analysis Performed

### 1. Restaurant Type Distribution

* Counted restaurants by category.
* Found that **Dining** restaurants are the most common.

### 2. Votes Analysis

* Analyzed total votes received by each restaurant type.
* **Dining restaurants** received the highest number of votes.

### 3. Rating Distribution

* Visualized ratings using a histogram.
* Most restaurants have ratings between **3.5 and 4.0**.

### 4. Average Spending by Couples

* Analyzed approximate cost for two people.
* Most couples prefer restaurants costing around **₹300**.

### 5. Online vs Offline Ratings

* Compared ratings using boxplots.
* Restaurants accepting **online orders generally receive higher ratings**.

### 6. Heatmap Analysis

* Created a heatmap to study the relationship between restaurant type and online ordering availability.

## 📈 Visualizations

The project includes:

* Count Plot
* Line Plot
* Histogram
* Box Plot
* Heatmap

## 📋 Key Findings

✅ Dining restaurants dominate the dataset.

✅ Dining restaurants receive the maximum votes.

✅ Most restaurant ratings fall between 3.5 and 4.0.

✅ Customers prefer restaurants costing around ₹300 for two people.

✅ Online ordering restaurants tend to have better ratings than offline-only restaurants.

## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/zomato-data-analysis.git
```

2. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Run the Jupyter Notebook or Google Colab file.

4. Load the dataset and execute all cells.

## 📁 Project Structure

```text
Zomato-Data-Analysis/
│
├── Zomato data.csv
├── Zomato Data Analysis.ipynb
├── README.md
└── images/
```

## 👨‍💻 Author

**Piyush Nande**

---

⭐ If you found this project useful, consider giving it a star on GitHub!
