# 🌱 Plant Morphology Metrics Analysis

An exploratory data analysis and machine learning project focused on studying plant morphological characteristics using greenhouse data. The project examines plant growth attributes, leaf characteristics, and root measurements to understand patterns and explore the classification of plants based on leaf count.

## 📌 Project Overview

Plant morphology plays an important role in understanding plant growth, development, and overall characteristics.

This project uses Python-based data analysis and machine learning techniques to investigate different plant measurements, identify patterns in the dataset, and explore relationships between morphological features.

The analysis includes data exploration, statistical summaries, visualizations, and classification models to categorize plants based on leaf count.

## 🎯 Project Objectives

- Analyze different plant morphological characteristics.
- Explore relationships between plant height, canopy height, leaf area, and root measurements.
- Perform exploratory data analysis (EDA) to understand the dataset.
- Visualize patterns and distributions across plant measurements.
- Apply machine learning classification algorithms to categorize leaf count.
- Compare classification models using accuracy and confusion matrices.

## 📂 Dataset Description

The project uses the `green house.csv` dataset containing 30,000 records and 11 columns.

### Features

| Feature | Description |
|---|---|
| ID | Plant identifier (R1, R2, R3) |
| Canopy Height | Height of the plant canopy |
| Plant Height | Overall plant height |
| Vegetarian Wet % | Vegetative wet percentage |
| Vegetarian Dry % | Vegetative dry percentage |
| Root Wet % | Root wet percentage |
| Root Dry % | Root dry percentage |
| Leaf Area | Measured leaf area |
| Leaf Count | Number of leaves |
| Root Depth | Depth of the root system |
| Root Length | Length of the root system |

## 🛠️ Technologies Used

- **Python** – Core programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine learning algorithms
- **Jupyter Notebook** – Interactive development environment

## 🔍 Project Workflow

### 1. Data Loading and Exploration
- Imported the greenhouse dataset using Pandas.
- Examined the first few records.
- Checked dataset dimensions and column names.
- Reviewed data types and statistical summaries.

### 2. Data Quality Assessment
- Checked for missing values.
- Identified duplicate records.
- Examined data types and dataset structure.

### 3. Exploratory Data Analysis (EDA)
- Analyzed descriptive statistics.
- Explored distributions of plant measurements.
- Examined relationships between morphological characteristics.
- Created visualizations to understand patterns in the dataset.

### 4. Machine Learning

The project explores classification and regression techniques.

**Linear Regression**
- Demonstrated linear regression using synthetic regression data.
- Visualized the relationship between generated observations and the fitted regression line.

**Logistic Regression**
- Implemented Logistic Regression classification.
- Explored decision boundaries using synthetic classification data.
- Applied classification to the greenhouse dataset by converting leaf count into six quantile-based categories.

**K-Nearest Neighbors (KNN)**
- Implemented KNN classification on the greenhouse dataset.
- Used StandardScaler for feature scaling.
- Compared its classification performance with Logistic Regression.

### 5. Model Evaluation

The classification models were evaluated using:
- Accuracy Score
- Confusion Matrix

These metrics help assess how effectively the models classify observations into leaf-count categories.

## 📊 Key Areas of Analysis

The project focuses on:

- Plant and canopy height measurements.
- Vegetative and root wet/dry percentages.
- Leaf area and leaf count.
- Root depth and root length.
- Classification of leaf-count categories.

## 📁 Repository Structure

```text
Plant-Morphology-Metrics/
│
├── Plant Morphology Metrics.ipynb
├── green house.csv
├── AI REPORT.pdf
└── README.md
```

## ⚙️ How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/rsouparnika/Plant-Morphology-Metrics.git
```

**2. Navigate to the project directory**

```bash
cd Plant-Morphology-Metrics
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

Open `Plant Morphology Metrics.ipynb` and execute the cells sequentially.

Make sure `green house.csv` is available in the same directory.

## 🚀 Future Enhancements

- Perform more detailed statistical analysis of plant characteristics.
- Explore additional machine learning algorithms.
- Improve model validation using cross-validation.
- Compare classification performance using additional evaluation metrics.
- Develop an interactive dashboard for visualizing plant morphology data.
- Explore predictive models for plant growth characteristics.



---

*This project explores the application of data analysis and machine learning techniques to greenhouse plant morphology data.*
