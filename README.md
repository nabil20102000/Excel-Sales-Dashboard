# Excel-Sales-Dashboard
A simple Excel Sales Dashboard
# 🥦 Vegetable Sales Dashboard – Excel Data Analytics Project

## 📌 Project Overview

This project focuses on analysing vegetable sales data and developing an interactive Excel Sales Dashboard to gain insights into sales performance, profitability, product categories, discounts, and product losses.

The project uses a publicly available dataset downloaded from Kaggle. The original raw dataset was processed, cleaned, analysed, and transformed into a structured Excel dashboard using Microsoft Excel and Power Query.

The objective is to demonstrate how raw transactional data can be transformed into meaningful business insights through data cleaning, data transformation, financial calculations, PivotTables, PivotCharts, and dashboard development.

---

## 📂 Project Files

This repository contains two main Excel workbooks:

### 1. Raw Sales Dashboard Data (`Raw Sales Dashboard Data.xlsx`)

This is the original Excel workbook containing the raw data obtained from the Kaggle dataset.

It includes the source datasets used for the analysis:

- Sales transaction records
- Product information
- Wholesale price information
- Product loss percentage information

This workbook serves as the original data source and remains separate from the processed dashboard.

### 2. Fixed Sales Dashboard (`Completed Vegetable Sales Dashboard.xlsx`)

This workbook contains the processed and improved version of the original sales data.

Using the raw dataset, I performed data preparation, transformation, calculations, and analysis in Microsoft Excel and Power Query.

The workbook includes:

- Combined sales data from multiple datasets
- Product names and category information
- Wholesale price integration
- Product loss rate integration
- Net sales calculations
- Wholesale cost calculations
- Gross profit calculations
- Estimated product loss cost
- Net profit after estimated product loss

It also includes analytical PivotTables, supporting worksheets, and dashboard visualisations.

---

## 📊 Dashboard Features

The completed dashboard focuses on the following business metrics and visualisations:

- **Total Net Sales:** Overall revenue generated after accounting for recorded returns.
- **Net Profit:** Estimated profit after accounting for wholesale costs and product loss.
- **Profit Margin:** Net profit expressed as a percentage of net sales.
- **Quantity Sold:** Total net quantity of vegetables sold.
- **Monthly Sales Performance:** Monthly comparison of sales and profit.
- **Sales by Product Category:** Revenue contribution from different vegetable categories.
- **Top 5 Products:** Identification of the highest-performing products.
- **Sales vs Returns:** Analysis of sales and returned transactions.
- **Discount Analysis:** Comparison of discounted and non-discounted sales.
- **Product Loss Analysis:** Comparison of average loss rates across product categories.

---

## 🛠️ Tools and Technologies

- Microsoft Excel
- Power Query
- PivotTables
- PivotCharts
- Excel Formulas
- Data Cleaning and Transformation
- Data Visualisation
- Git
- GitHub
- Git Large File Storage (Git LFS)

---

## 🔄 Project Workflow

1. Downloaded the original supermarket sales dataset from Kaggle.
2. Imported the dataset into Microsoft Excel.
3. Organised the source data into separate worksheets.
4. Used Power Query to merge the sales, product, wholesale price, and product loss datasets.
5. Standardised data types and corrected data formatting issues.
6. Created calculated columns for net sales, wholesale costs, gross profit, estimated loss costs, and net profit.
7. Loaded the transformed dataset into Excel.
8. Created PivotTables to analyse monthly performance, product categories, top products, returns, discounts, and product losses.
9. Developed charts and visualisations to communicate business insights.
10. Designed and formatted the final Excel Sales Dashboard.

---

## 📚 Original Dataset and Attribution

The original dataset was downloaded from Kaggle.

**Dataset:** [Supermarket Sales Data](https://www.kaggle.com/datasets/yapwh1208/supermarket-sales-data?resource=download)

**Platform:** Kaggle  
**Dataset publisher:** [yapwh1208](https://www.kaggle.com/yapwh1208)

The original dataset is used as the foundation of this project. The data cleaning, Power Query transformations, calculated fields, PivotTables, analytical summaries, and dashboard design were developed as part of this personal data analytics project.

All credit for the original dataset belongs to its respective creator.

---

## 📦 Large File Storage – Git LFS

Since the Excel workbooks contain large datasets and exceed GitHub's standard 100 MB file upload limit, **Git Large File Storage (Git LFS)** is used to manage the large files.

Git LFS allows large files to be tracked in the repository without storing their full contents directly in regular Git history.

### Files managed using Git LFS

The large Excel workbooks are tracked using Git LFS to make them accessible through the GitHub repository.

### Git LFS setup

To work with this repository, install Git LFS:

https://git-lfs.com/

After installing Git LFS, run:

```bash
git lfs install
```

Clone the repository:

```bash
git clone <repository-url>
```

Navigate into the project directory:

```bash
cd <repository-name>
```

Download the actual LFS-managed files:

```bash
git lfs pull
```

To check which files are managed by Git LFS:

```bash
git lfs ls-files
```

**Note:** Git LFS stores large file contents separately from regular Git objects. Users need Git LFS installed to download the actual files rather than just their pointer files.

---

## 🎯 Project Objectives

The primary objectives of this project are:

- To demonstrate practical Excel data analytics skills.
- To understand and apply Power Query for data cleaning and transformation.
- To combine multiple datasets into a structured analytical dataset.
- To calculate sales, costs, profitability, and estimated product losses.
- To analyse business performance using PivotTables and PivotCharts.
- To develop an interactive and visually informative Excel dashboard.
- To demonstrate how raw business data can be transformed into actionable insights.

---

## 👩‍💻 Author

Developed as a personal Microsoft Excel Data Analytics and Dashboard Development Project.

**Project focus:** Data Cleaning | Power Query | Data Analysis | Business Intelligence | Excel Dashboard Development
