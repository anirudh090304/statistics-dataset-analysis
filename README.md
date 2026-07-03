# Breast Cancer Wisconsin Dataset - Statistical Analysis

## Project Overview

This project presents a statistical analysis of the **Breast Cancer Wisconsin Dataset** using Python and Jupyter Notebook. The objective is to apply descriptive and inferential statistical techniques to analyze the dataset, visualize relationships among variables, and interpret the results.

This project was completed as part of a statistics assignment focused on independent dataset analysis.

---

## Objectives

The objectives of this project are to:

- Inspect and summarize the dataset
- Identify variable types
- Compute mean, variance, and standard deviation
- Create data visualizations (histogram, boxplot, and scatter plot)
- Analyze data distribution and skewness
- Perform correlation analysis
- Conduct an independent two-sample t-test
- Perform one-way ANOVA
- Interpret the statistical results

---

## Dataset

**Dataset Name:** Breast Cancer Wisconsin Dataset

The dataset contains measurements computed from digitized images of fine needle aspirates (FNA) of breast masses. These measurements describe characteristics of the cell nuclei and are used to classify tumors as either **Benign (B)** or **Malignant (M)**.

### Dataset Summary

- Total Records: **569**
- Total Features: **30 numerical features**
- Target Variable: **Diagnosis (Benign / Malignant)**

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

---

## Statistical Analysis Performed

This project includes:

- Dataset inspection (`head()`, `info()`, `describe()`)
- Variable type identification
- Mean, variance, and standard deviation calculations
- Histogram visualization
- Boxplot visualization
- Scatter plot visualization
- Distribution and skewness analysis
- Correlation matrix and heatmap
- Independent two-sample t-test
- One-way ANOVA
- Interpretation of statistical findings

---

## Key Insights

- The dataset contains no missing values and is suitable for statistical analysis.
- Descriptive statistics summarize the central tendency and variability of tumor characteristics.
- Histograms and boxplots help visualize the distribution and identify potential outliers.
- Scatter plots reveal relationships between selected numerical features.
- Correlation analysis highlights strong positive correlations among several tumor measurement variables.
- The t-test evaluates whether there is a statistically significant difference between two selected groups.
- ANOVA determines whether significant differences exist among three selected groups based on feature values.

---

## Repository Structure

```
Breast-Cancer-Wisconsin-Statistical-Analysis/
│
├── anirudh_statistical_analysis_submit_.ipynb
├── README.md
└── breast_cancer_dataset.csv (if included)
```

---

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/your-github-username/Breast-Cancer-Wisconsin-Statistical-Analysis.git
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `anirudh_statistical_analysis_submit_.ipynb` and run all cells.

---

## Conclusion

This project demonstrates the practical application of descriptive statistics, data visualization, correlation analysis, hypothesis testing using the independent t-test, and one-way ANOVA on the Breast Cancer Wisconsin Dataset. The analyses provide insights into the characteristics of breast cancer data and illustrate how statistical methods can be used to explore and interpret real-world datasets.

---

## Author

**Anirudh**

---

## License

This project was created for educational purposes as part of a university statistics assignment.
