# Marketing Funnel & Conversion Performance Analysis

This project analyzes a bank marketing campaign dataset to evaluate customer conversion performance, identify trends, and provide actionable business insights through data visualization and exploratory data analysis (EDA).

## 📌 Project Overview

The objective of this analysis is to:

* Measure overall customer conversion rates.
* Compare conversion performance across marketing channels.
* Analyze customer demographics such as age.
* Visualize conversion patterns using charts and graphs.
* Generate insights to improve future marketing campaigns.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## 📂 Dataset

The project uses the **Bank Marketing Dataset** (`bank.csv`) containing customer information and campaign outcomes.

Key attributes include:

* Age
* Contact Method
* Campaign Information
* Customer Response (`y`)

  * `yes` → Converted
  * `no` → Not Converted

## 📊 Analysis Performed

### 1. Data Cleaning

* Loaded the dataset.
* Checked data types and missing values.
* Removed duplicate records.

### 2. Conversion Rate Analysis

* Calculated overall conversion rate.
* Compared converted vs non-converted customers.

### 3. Channel-wise Performance

* Analyzed conversion rates by contact channel.
* Identified the most effective communication methods.

### 4. Customer Demographics

* Studied age distribution of customers.
* Compared age groups against conversion outcomes.

### 5. Correlation Analysis

* Generated a correlation heatmap for numerical variables.
* Identified relationships between customer attributes.

## 📈 Visualizations

The notebook includes:

* Customer Conversion Count Plot
* Channel-wise Conversion Bar Chart
* Conversion Percentage Pie Chart
* Age Distribution Histogram
* Age vs Conversion Box Plot
* Correlation Heatmap

## 🔍 Key Insights

### Customer Conversion

* Non-converted customers significantly outnumber converted customers.
* Overall conversion rate is relatively low.

### Marketing Channels

* Certain contact channels perform better than others.
* Channel optimization can improve campaign effectiveness.

### Customer Age

* Most customers belong to middle-age groups.
* Age-based targeting may increase conversions.

### Campaign Strategy

* Repeated campaign contacts do not necessarily improve conversions.
* Excessive outreach may reduce customer engagement.

## 🚀 Future Improvements

* Build predictive machine learning models for conversion prediction.
* Perform customer segmentation.
* Analyze additional demographic and behavioral features.
* Develop interactive dashboards using Power BI or Tableau.

## ▶️ How to Run

```bash
git clone <your-repository-url>
cd <repository-name>
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
task3infutureinternintenship.ipynb
```

## 📄 Author

Developed as part of a Data Analytics / Marketing Performance Analysis project using Python and Exploratory Data Analysis techniques.
