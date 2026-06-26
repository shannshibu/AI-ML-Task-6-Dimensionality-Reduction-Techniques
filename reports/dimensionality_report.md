# Dimensionality Reduction Techniques Report

## Project Title

Dimensionality Reduction Techniques using PCA and t-SNE on Heart Disease Dataset

## Objective

The objective of this project is to reduce the dimensionality of the Heart Disease dataset while preserving important information. PCA and t-SNE were implemented to compare their effectiveness in feature reduction and data visualization.

## Dataset

* Heart Disease Dataset (UCI/Kaggle)
* Total Records: 920
* Features after preprocessing: 21

## Methodology

1. Loaded the cleaned dataset.
2. Separated features and target variable.
3. Standardized all numerical features using StandardScaler.
4. Applied Principal Component Analysis (PCA) to reduce the dataset to two principal components.
5. Visualized the PCA-transformed data.
6. Applied t-SNE to generate a two-dimensional representation of the dataset.
7. Compared the visualization results of PCA and t-SNE.

## Results

* PCA successfully reduced the dataset to two principal components.
* The first two principal components retained approximately 27% of the total variance.
* PCA showed overlapping classes, indicating that the dataset is not completely linearly separable.
* t-SNE produced clearer clusters and better visual separation between patients with and without heart disease.

## Comparison

| PCA                             | t-SNE                                  |
| ------------------------------- | -------------------------------------- |
| Linear dimensionality reduction | Non-linear dimensionality reduction    |
| Faster computation              | Slower computation                     |
| Preserves maximum variance      | Preserves local neighborhood structure |
| Suitable for feature reduction  | Suitable for visualization             |

## Challenges Faced

* Standardizing features before applying dimensionality reduction.
* Understanding the difference between PCA and t-SNE.
* Interpreting explained variance.
* Comparing visualization results.
* Organizing project files and generated images.

## Conclusion

PCA and t-SNE are powerful dimensionality reduction techniques with different purposes. PCA efficiently reduces feature dimensions while preserving variance, whereas t-SNE provides better visualization of complex datasets by revealing hidden clusters. Both techniques are valuable tools for exploratory data analysis and machine learning workflows.
