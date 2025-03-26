# Principal Component Analysis (PCA) on the Iris Dataset

This repository contains a complete tutorial demonstrating how to apply Principal Component Analysis (PCA) on the Iris flower dataset. PCA is used to reduce the dimensionality of the dataset while preserving as much variance as possible, enabling better visualization and simplified modeling.

## Contents

- pca_iris_tutorial.ipynb : Full step-by-step Jupyter notebook
- README.md : Project overview and usage instructions
- requirements.txt : List of required Python libraries
- LICENSE : MIT license
- tutorial.docx or tutorial.pdf : Final export version for submission

## Dataset

The Iris dataset is a multivariate dataset built into scikit-learn. It includes 150 samples from three species of iris flowers, each described by four features:
- Sepal length
- Sepal width
- Petal length
- Petal width

## Learning Objectives

- Understand the concept and mathematics behind PCA
- Apply PCA for dimensionality reduction and visualization
- Visualize explained variance using a scree plot
- Use the transformed components in a classification model
- Evaluate classification performance using confusion matrix and accuracy

## How to Run

1. Clone this repository:
```
git clone https://github.com/your-username/pca-iris-tutorial.git
cd pca-iris-tutorial
```

2. Install the required packages:
```
pip install -r requirements.txt
```

3. Launch the notebook:
```
jupyter notebook pca_iris_tutorial.ipynb
```

## License

This project is licensed under the MIT License.

## Acknowledgements

- Dataset provided by the UCI Machine Learning Repository and available in scikit-learn
- PCA implementation using scikit-learn's decomposition module
