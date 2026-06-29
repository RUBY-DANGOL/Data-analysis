# Disease Symptoms and Precautions Analysis

This repository contains a Jupyter notebook and supporting datasets for exploring the relationship between diseases, symptoms, and precautions. The analysis focuses on understanding symptom patterns, combining disease reference data, and testing simple machine learning models for disease prediction from symptom inputs.

## Project Files

- [analysis.ipynb](/C:/Users/rubin/Desktop/data-analysis/analysis.ipynb) - main notebook with exploratory analysis, visualizations, data merging, and classification experiments
- [dataset/DiseaseAndSymptoms.csv](/dataset/DiseaseAndSymptoms.csv) - disease-to-symptom mapping with up to 17 symptom columns
- [dataset/Disease precaution.csv](/dataset/Disease%20precaution.csv) - disease-to-precaution mapping with 4 precaution columns
- [dataset/disease_symptom_importance_summary.csv](/dataset/disease_symptom_importance_summary.csv) - summary of top symptoms and their frequencies by disease

## What The Notebook Covers

The notebook is organized around this flow:

1. Load and inspect the disease/symptom and precaution datasets.
2. Check data quality, missing values, and disease overlap between sources.
3. Analyze symptom frequency, symptom counts, and precaution frequency.
4. Merge symptom and precaution information into a unified medical reference.
5. Explore disease groupings, shared symptoms, and symptom co-occurrence.
6. Build a disease-symptom matrix for correlation-style analysis.
7. Create multiple plots to explain symptom and disease patterns.
8. Train and compare several classifiers:
   - Decision Tree
   - Random Forest
   - Logistic Regression
   - SVM
   - Bagging Classifier
9. Compare feature importance across models.

## Main Libraries Used

The notebook uses Python with these libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scipy`
- `scikit-learn`

## How To Run

1. Create and activate a Python environment.
2. Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

3. Open the notebook:

```bash
jupyter notebook analysis.ipynb
```

## Important Path Note

The notebook currently reads CSV files with:

```python
pd.read_csv('DiseaseAndSymptoms.csv')
pd.read_csv('Disease precaution.csv')
```

In this repository, those files are inside the `dataset/` folder. If you run the notebook from the repository root, update the paths to:

```python
pd.read_csv('dataset/DiseaseAndSymptoms.csv')
pd.read_csv('dataset/Disease precaution.csv')
```

## Project Goal

The core idea of the project is:

`symptoms -> likely disease -> recommended precautions`

This makes the notebook useful as both:

- an exploratory data analysis exercise
- a basic disease-prediction and medical-reference prototype

## Notes

- Missing values in the symptom columns appear to be expected because different diseases have different numbers of listed symptoms.
- The notebook includes both explanation-focused analysis and model-building sections.
- This project appears educational and analytical; it should not be treated as medical advice.

**I took the dataset from kaggle, but I forgot the source, if anybody knows the source then text link to me in LinkedIN**
```LinkedIN
https://www.linkedin.com/in/rubina-dangol-maharjan-6036692aa/
```

