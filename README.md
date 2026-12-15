# Mental Health in Technology-Related Jobs: Employee Clustering Analysis

## Project Overview

This project applies **Unsupervised Machine Learning** to explore workplace mental-health experiences and perceptions among employees in technology-related jobs.

Using the OSMI Mental Health in Tech 2016 survey dataset, the project identifies groups of employees with similar responses concerning employer-provided mental-health benefits, workplace communication, access to support resources and perceptions of organisational support.

The purpose is to provide an interpretable overview that can help Human Resources identify potential areas for improving workplace mental-health support.

## Project Objectives

- Explore and prepare the mental-health survey dataset.
- Handle missing values and inconsistent data.
- Apply feature selection, encoding and scaling.
- Identify employee groups using K-Means clustering.
- Evaluate clustering performance using inertia and silhouette scores.
- Compare K-Means with Gaussian Mixture Model (GMM).
- Apply Principal Component Analysis (PCA) for dimensionality reduction and visualisation.
- Interpret the identified clusters and suggest HR interventions.

## Dataset

**Dataset:** OSMI Mental Health in Tech 2016

**Source:** [Kaggle – Mental Health in Tech 2016](https://www.kaggle.com/osmi/mental-health-in-tech-2016)

The original dataset contains 1,433 observations and 63 variables.

For this analysis, the employee-focused subset contains 1,146 non-self-employed respondents.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Methodology

The project follows these main stages:

1. **Exploratory Data Analysis:** Examining dataset structure, variables, missing values and descriptive statistics.
2. **Data Cleaning:** Handling invalid age values and standardising selected text responses.
3. **Feature Selection:** Selecting eleven categorical workplace mental-health variables and one numerical age variable.
4. **Data Preprocessing:** Applying median imputation for age, categorical imputation, One-Hot Encoding and RobustScaler.
5. **Clustering:** Applying K-Means and evaluating different cluster numbers.
6. **Model Comparison:** Exploring Gaussian Mixture Models as an alternative.
7. **Dimensionality Reduction:** Using PCA to visualise the clustering results in two dimensions.
8. **Interpretation:** Examining cluster characteristics and developing recommendations for HR.

## Key Results

The selected K-Means model identified two provisional employee profiles.

| Cluster | Employees | Percentage |
|---|---:|---:|
| Cluster 0 – Lower perceived workplace mental-health support | 698 | 60.91% |
| Cluster 1 – Higher perceived workplace mental-health support | 448 | 39.09% |
| **Total** | **1,146** | **100%** |

**Selected K-Means silhouette score:** 0.1085

The relatively low silhouette score indicates weak separation between the clusters. Therefore, the identified groups should be interpreted as exploratory profiles rather than clearly separated natural categories.

The two-component PCA projection explained approximately 24.29% of the total variance.

## Visualisations

The repository includes the following visual outputs:

- `cluster_distribution.png` – Distribution of employees across clusters.
- `pca_clusters.png` – Two-dimensional PCA visualisation.
- `question_1.png` to `question_7.png` – Comparisons of workplace mental-health responses across clusters.

## Project Files

| File | Description |
|---|---|
| `Mental_Health_Clustering_Exam.ipynb` | Complete Python implementation |
| `cluster_distribution.png` | Cluster distribution visualisation |
| `pca_clusters.png` | PCA visualisation |
| `question_1.png` – `question_7.png` | Cluster comparison figures |
| `mental_health_employee_clusters.csv` | Employee records with cluster assignments |
| `cluster_age_profile.csv` | Cluster age profile |
| `gmm_model_comparison.csv` | GMM model comparison results |


### PCA Cluster Visualisation

![PCA Visualisation](pca_clusters.png)

### Employee Cluster Distribution

![Cluster Distribution](cluster_distribution.png)

### Workplace Mental-Health Comparisons

![Comparison 1](question_1.png)

![Comparison 2](question_2.png)

![Comparison 3](question_3.png)

![Comparison 4](question_4.png)

![Comparison 5](question_5.png)

![Comparison 6](question_6.png)

![Comparison 7](question_7.png)


## How to Run the Project

1. Download or clone this repository.
2. Download the OSMI Mental Health in Tech 2016 dataset from Kaggle.
3. Open `Mental_Health_Clustering_Exam.ipynb` using Google Colab or Jupyter Notebook.
4. Upload or configure the dataset path as required by the notebook.
5. Run the notebook cells sequentially to reproduce the analysis.

## HR Recommendations

Based on the exploratory findings, the project highlights several potential areas for HR attention:

- Improve employee awareness of available mental-health benefits.
- Strengthen workplace mental-health education and communication.
- Promote psychological safety and reduce fear of negative consequences.
- Improve confidentiality and trust in mental-health support services.
- Provide clear procedures for accessing support and requesting medical leave.
- Conduct regular anonymous employee surveys to monitor progress.

## Limitations

- The analysis focuses on non-self-employed respondents.
- Missing and self-reported survey responses may affect interpretation.
- The silhouette score indicates weak cluster separation.
- The two-dimensional PCA projection captures only 24.29% of the total variance.
- The results are exploratory and should not be treated as clinical classifications or causal evidence.

## Conclusion

This project demonstrates how unsupervised machine learning can be applied to workplace mental-health survey data to identify broad employee response profiles.

Although the clustering results have limitations, they provide an exploratory basis for understanding differences in perceived organisational support and identifying potential areas for targeted HR interventions.

## Author

**Zainab Musa Hassan**

Machine Learning – Unsupervised Learning and Feature Engineering

GitHub Repository: [Mental Health in Tech Clustering](https://github.com/ZainabMusahassan/mental-health-in-tech-clustering)



*This project was developed as an academic case study for the IU course DLBDSMLUSL01 – Machine Learning: Unsupervised Learning and Feature Engineering.*
