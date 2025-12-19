# Diabetes Health Indicators Data Visualization

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.1.0-green.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7.2-orange.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

**Data Visualization Course Project**

Faculty of Computers and Artificial Intelligence
Information Systems Department
Benha University

</div>

---

## 📋 Project Information

| Item | Details |
|------|---------|
| **Course** | Data Visualization |
| **Department** | Information Systems |
| **Faculty** | Computers and Artificial Intelligence |
| **University** | Benha University |
| **Instructor** | Ahmed Maher |
| **Lecturer** | Dr. Fady Mohamed |

### Team Members

- Mohamed Abdelkader
- Mohamed Ashraf
- Mahmoud Ibrahim

---

## 📊 Project Overview

This project presents a comprehensive analysis and visualization of diabetes health indicators using the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015 dataset. Through exploratory data analysis and advanced visualization techniques, we investigate the relationships between various health, lifestyle, and demographic factors with diabetes prevalence.

### Objectives

- Explore diabetes prevalence across different population segments
- Identify key health and lifestyle risk factors associated with diabetes
- Analyze demographic patterns and socioeconomic influences
- Create publication-ready visualizations for health insights
- Apply statistical methods to validate findings

---

## 📁 Dataset Information

**Source**: CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015
**Records**: 253,680 survey responses
**Features**: 22 health and demographic variables
**Target Variable**: Diabetes status (No diabetes, Prediabetes, Diabetes)

### Key Features

- **Health Indicators**: Blood pressure, cholesterol, BMI, general health
- **Lifestyle Factors**: Physical activity, diet, smoking, alcohol consumption
- **Demographics**: Age, sex, education, income level
- **Medical History**: Stroke, heart disease, healthcare access

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook
- Basic understanding of data analysis

### Installation

1. **Clone or download the project**

```bash
git clone <repository-url>
cd diabetes-data-visualization
```

2. **Create project structure**

```bash
mkdir -p data/raw data/processed notebooks figures
```

3. **Install required packages**

```bash
pip install -r requirements.txt
```

4. **Download the dataset**

- Visit [Kaggle Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)
- Download `diabetes_012_health_indicators_BRFSS2015.csv`
- Place it in the `data/raw/` folder

5. **Launch Jupyter Notebook**

```bash
jupyter notebook
```

---

## 📓 Project Structure

```
diabetes-data-visualization/
│
├── data/
│   ├── processed/                    # Cleaned data
│   │   └── diabetes_cleaned.csv
│   └── raw/                          # Original dataset
│       └── diabetes_012_health_indicators_BRFSS2015.csv
│
├── figures/                          # Generated visualizations (12 total)
│   ├── age_distribution.png
│   ├── binary_indicators.png
│   ├── bmi_by_diabetes.png
│   ├── continuous_distribution.png
│   ├── correlation_matrix.png
│   ├── demographics.png
│   ├── feature_importance.png
│   ├── health_heatmap.png
│   ├── lifestyle_factors.png
│   ├── risk_factors.png
│   ├── summary_dashboard.png
│   └── target_distribution.png
│
├── notebooks/                        # Analysis notebooks
│   ├── data_preprocessing.ipynb      # Data loading & cleaning
│   ├── exploratory_analysis.ipynb    # Statistical analysis
│   └── visualization.ipynb           # Visualizations
│
├── .gitignore                        # Git ignore rules
├── README.md                         # Project documentation
└── requirements.txt                  # Python dependencies
```

---

## 🔬 Analysis Workflow

### 1. Data Preprocessing (`data_preprocessing.ipynb`)

- Load and inspect the dataset
- Check for missing values and duplicates
- Validate data quality and ranges
- Export cleaned dataset for analysis

### 2. Exploratory Analysis (`exploratory_analysis.ipynb`)

- **Univariate Analysis**: Distribution of individual features
- **Bivariate Analysis**: Relationships between features and diabetes
- **Correlation Analysis**: Feature interdependencies
- **Statistical Testing**: Chi-square tests and ANOVA
- **Demographics Study**: Age, income, and education patterns

### 3. Data Visualization (`visualization.ipynb`)

- **Univariate Visualizations**: Histograms, bar charts
- **Bivariate Visualizations**: Box plots, violin plots, heatmaps
- **Multivariate Visualizations**: Grouped bar charts, correlation matrices
- **Interactive Plots**: Plotly-based dynamic visualizations
- **Summary Dashboard**: Comprehensive overview

---

## 📈 Key Findings

### Health Risk Factors

- **BMI**: Strong positive correlation with diabetes (r = 0.29)
- **High Blood Pressure**: Present in 76% of diabetes cases
- **High Cholesterol**: Present in 64% of diabetes cases
- **General Health**: Clear gradient from excellent to poor health

### Lifestyle Patterns

- **Physical Activity**: Protective effect (42% in diabetes vs 57% in healthy)
- **Diet**: Lower fruit/vegetable consumption in diabetes cases
- **Smoking**: Higher prevalence in prediabetes cases

### Demographics

- **Age**: Diabetes prevalence increases exponentially with age
- **Income**: Inverse relationship with diabetes risk
- **Education**: Higher education associated with lower risk
- **Sex**: Similar prevalence between males and females

### Statistical Significance

All major risk factors showed significant association with diabetes (p < 0.001)

---

## 📊 Visualizations Generated

The project produces 12+ publication-ready visualizations:

1. Target variable distribution (count and percentage)
2. Continuous variables distribution (BMI, mental health, physical health)
3. Binary health indicators overview
4. BMI by diabetes status (box plot and violin plot)
5. Age distribution and diabetes prevalence
6. General health status heatmap
7. Correlation matrix of all features
8. Top features correlated with diabetes
9. Health risk factors comparison
10. Lifestyle factors grid
11. Demographics analysis (income and education)
12. Comprehensive summary dashboard

Plus 2 interactive visualizations using Plotly.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Python 3.8+** | Programming language |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib** | Static visualizations |
| **Seaborn** | Statistical visualizations |
| **Plotly** | Interactive visualizations |
| **SciPy** | Statistical testing |
| **Jupyter** | Interactive development environment |

---

## 💡 Usage Instructions

### Running the Analysis

Execute notebooks in the following order:

```bash
1. Open: notebooks/data_preprocessing.ipynb
   - Run all cells to clean the data

2. Open: notebooks/exploratory_analysis.ipynb
   - Run all cells for statistical analysis

3. Open: notebooks/visualization.ipynb
   - Run all cells to generate all visualizations
```

### Viewing Results

- All visualizations are automatically saved to `figures/` directory
- Cleaned data is saved to `data/processed/` directory
- Interactive plots appear within the notebook

---

## 📚 Academic Context

This project demonstrates:

- **Data Science Workflow**: From raw data to insights
- **Statistical Analysis**: Hypothesis testing and correlation analysis
- **Visualization Principles**: Effective use of colors, layouts, and chart types
- **Reproducible Research**: Well-documented, organized code structure
- **Professional Presentation**: Publication-ready figures

### Skills Demonstrated

✅ Data cleaning and preprocessing
✅ Exploratory data analysis
✅ Statistical hypothesis testing
✅ Data visualization best practices
✅ Python programming for data science
✅ Jupyter notebook documentation
✅ Project organization and version control

---

## 📝 Conclusions

### Main Insights

1. **Multifactorial Disease**: Diabetes is influenced by health, lifestyle, and demographic factors
2. **Modifiable Risk Factors**: Physical activity and diet show potential for intervention
3. **Age and BMI**: Strongest predictors of diabetes status
4. **Socioeconomic Disparities**: Clear gradient in diabetes prevalence
5. **Clustering of Risk Factors**: High BP and cholesterol often co-occur

### Public Health Implications

- Early intervention programs targeting high-risk groups
- Focus on lifestyle modifications (physical activity, diet)
- Address socioeconomic barriers to healthcare
- Age-specific screening and prevention strategies

---

## 🤝 Acknowledgments

- **CDC BRFSS** for providing the comprehensive health survey data
- **Kaggle** for hosting the dataset
- **Ahmed Maher** for course instruction and guidance
- **Dr. Fady Mohamed** for academic supervision
- **Faculty of Computers and AI, Benha University** for resources and support

---

## 📄 License & Dataset Citation

**Dataset**: CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015
**License**: Public domain (U.S. Government work)
**Source**: [Kaggle - Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)

---

## 📧 Contact

For questions or feedback about this project:

**Team Members:**
- Mohamed Abdelkader
- Mohamed Ashraf
- Mahmoud Ibrahim

**Institution:**
Faculty of Computers and Artificial Intelligence
Information Systems Department
Benha University

---

<div align="center">

**© 2025 - Data Visualization Course Project**

Made with ❤️ for academic excellence

</div>
