# Fashion-MNIST Classification Using HOG, PCA and Machine Learning

### Pattern Recognition Project – M2026

**Institution:** IIIT SRICITY 
**Department:** Electronics and Communication Engineering  
**Course:** Pattern Recognition  
**Academic Year:** M2026

---

## 1. Project Overview

This project presents a comparative study of classical pattern recognition and machine learning techniques for image classification using the Fashion-MNIST dataset.

The project investigates the performance of raw pixel features, Histogram of Oriented Gradients (HOG), Principal Component Analysis (PCA), Support Vector Machines (SVM), and K-Nearest Neighbors (KNN).

Additional experiments include hyperparameter tuning, PCA explained-variance analysis, Convolutional Neural Network (CNN) classification, Local Binary Patterns (LBP), and statistical comparison of classification results.

The updated implementation incorporates the improvements suggested by the Pattern Recognition course instructor.

## 2. Dataset Description

The project uses the Fashion-MNIST dataset, which contains grayscale images of clothing items belonging to ten categories.

| Dataset property | Description |
|---|---|
| Training images | 60,000 |
| Test images | 10,000 |
| Image dimensions | 28 × 28 pixels |
| Number of classes | 10 |
| Image type | Grayscale |

### Class labels

| Label | Category |
|---|---|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

## 3. Classification Methods

The project implements and compares the following six classical classification methods:

1. KNN – Raw Pixels
2. Linear SVM – Raw Pixels
3. PCA + RBF SVM – Raw Pixels
4. HOG + Linear SVM
5. HOG + PCA + Linear SVM
6. HOG + PCA + RBF SVM

### 3.1 HOG Feature Extraction

Histogram of Oriented Gradients (HOG) is used to extract shape and edge information from clothing images. Different HOG cell sizes are investigated to study their effect on classification performance.

### 3.2 Principal Component Analysis

PCA is applied to reduce feature dimensionality while retaining important information. Different component counts are investigated, and individual and cumulative explained-variance plots are generated.

### 3.3 Hyperparameter Tuning

The HOG + PCA + RBF SVM pipeline is investigated through hyperparameter tuning.

The experiments consider:
- HOG cell size.
- RBF-SVM C parameter.
- RBF-SVM gamma parameter.
- Number of PCA components.

The experiment settings recorded in `experiment_settings.json` include:

| Parameter | Recorded value |
|---|---|
| Random state | 42 |
| Cross-validation | Stratified 3-Fold |
| Development set size | 20,000 |
| Best HOG cell size | (4, 4) |
| Best RBF-SVM C | 5.0 |
| Best RBF-SVM gamma | 0.1 |
| Best PCA components | 150 |
| Best CV Macro-F1 | 0.896675 |

## 4. Additional Experiments

### 4.1 CNN Classification

A Convolutional Neural Network is included to compare neural-network-based classification with classical machine learning methods.

The recorded architecture consists of:
- Conv2D – 32 filters.
- MaxPooling2D.
- Conv2D – 64 filters.
- MaxPooling2D.
- Dense – 128 units.
- Dropout.
- Dense – 10 output units.

CNN training accuracy, loss and test metrics are saved in the repository.

### 4.2 Local Binary Patterns

Local Binary Patterns (LBP) are investigated as a texture feature extraction technique.

The recorded LBP configuration is:
- Number of neighbours (P): 8.
- Radius (R): 1.
- Method: Uniform.

HOG and LBP features are compared to investigate the contribution of texture information, with particular attention to the Shirt class F1-score.

### 4.3 Statistical Evaluation

The project includes a McNemar statistical comparison of the leading classical classifiers using their test predictions.

Confusion matrices and classification results are also generated for model evaluation.

## 5. Experimental Evaluation

The experiments use the following evaluation measures:

- Accuracy.
- Macro Precision.
- Macro Recall.
- Macro-F1 score.
- Training time.
- Prediction time.
- Confusion matrix.
- McNemar statistical test.

The experiment settings record 60,000 training images, 10,000 test images and a stratified 3-fold cross-validation procedure on a 20,000-image development set.

Cross-validation is used for model development and parameter selection, while the official test set is used for final evaluation.

## 6. Repository Contents

The following files are present in this repository.

### 6.1 Main implementation and project documents

| File name | Description |
|---|---|
| `PR_Project_revised.ipynb` | Revised Google Colab/Jupyter notebook containing the project implementation and experiments. |
| `PR_revised.pdf` | Revised Pattern Recognition project report. |
| `PR_Feedback_ppt.pptx` | PowerPoint presentation explaining the project feedback and improvements. |
| `experiment_settings.json` | Recorded experiment configuration and selected hyperparameters. |

### 6.2 Model prediction files

The following NumPy files contain prediction arrays for the six classical methods:

| File name | Description |
|---|---|
| `KNN_-_Raw_Pixels_predictions.npy` | KNN raw-pixel predictions. |
| `Linear_SVM_-_Raw_Pixels_predictions.npy` | Linear SVM raw-pixel predictions. |
| `PCA_plus_RBF_SVM_-_Raw_Pixels_predictions.npy` | PCA + RBF SVM raw-pixel predictions. |
| `HOG_plus_Linear_SVM_predictions.npy` | HOG + Linear SVM predictions. |
| `HOG_plus_PCA_plus_Linear_SVM_predictions.npy` | HOG + PCA + Linear SVM predictions. |
| `HOG_plus_PCA_plus_RBF_SVM_predictions.npy` | HOG + PCA + RBF SVM predictions. |

### 6.3 Confusion matrix images

The following images contain confusion matrices for the six classical classification methods:

| File name | Description |
|---|---|
| `confusion_KNN_-_Raw_Pixels.png` | Confusion matrix for KNN using raw pixels. |
| `confusion_Linear_SVM_-_Raw_Pixels.png` | Confusion matrix for Linear SVM using raw pixels. |
| `confusion_PCA_plus_RBF_SVM_-_Raw_Pixels.png` | Confusion matrix for PCA + RBF SVM using raw pixels. |
| `confusion_HOG_plus_Linear_SVM.png` | Confusion matrix for HOG + Linear SVM. |
| `confusion_HOG_plus_PCA_plus_Linear_SVM.png` | Confusion matrix for HOG + PCA + Linear SVM. |
| `confusion_HOG_plus_PCA_plus_RBF_SVM.png` | Confusion matrix for HOG + PCA + RBF SVM. |

### 6.4 CNN output files

| File name | Description |
|---|---|
| `cnn_accuracy.png` | CNN training and validation accuracy plot. |
| `cnn_loss.png` | CNN training and validation loss plot. |
| `cnn_test_metrics.csv` | CNN test-set evaluation metrics. |

### 6.5 Experimental result and comparison files

| File name | Description |
|---|---|
| `final_model_comparison.csv` | Final model performance comparison. |
| `six_methods_test_comparison.csv` | Test-set comparison of the six classical methods. |
| `hog_pca_svm_tuning.csv` | HOG, PCA and RBF-SVM tuning results. |
| `shirt_f1_comparison.csv` | Comparison of Shirt class F1-scores. |
| `all_class_lbp_comparison.csv` | Class-wise comparison of LBP-related results. |
| `all_test_predictions.csv` | Combined test prediction results. |
| `pca_cumulative_variance.png` | PCA cumulative explained-variance plot. |
| `pca_individual_variance.png` | PCA individual explained-variance plot. |

## 7. Technologies Used

The project uses:

- Python
- Google Colab
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Scikit-image
- TensorFlow / Keras

## 8. How to Execute the Project

The main implementation is available in `PR_Project_revised.ipynb`.

### Option 1: Google Colab

1. Open the GitHub repository.
2. Open `PR_Project_revised.ipynb`.
3. Download the notebook or open it using Google Colab.
4. Ensure that the Fashion-MNIST dataset is available through the notebook's data-loading procedure.
5. Execute the notebook from the first cell using **Runtime → Run all**.
6. Wait for the experiments to complete.
7. Review the generated metrics, plots, comparison tables and confusion matrices.

### Option 2: Local Jupyter Notebook

Clone the repository:

```bash
git clone https://github.com/rajesht11-de/PR_project_rectified.git
```

Navigate to the project folder:

```bash
cd PR_project_rectified
```

Install the commonly required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn scikit-image tensorflow jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `PR_Project_revised.ipynb` and execute all cells in order.

**Note:** The repository currently lists the notebook and experiment outputs, but does not list separate Fashion-MNIST CSV dataset files. The notebook's data-loading procedure must therefore be used to obtain or prepare the dataset. Check that procedure before running the project in a fresh environment.

## 9. Instructor Feedback Addressed

| Feedback | Work included in the project |
|---|---|
| Hyperparameter tuning | RBF-SVM C and gamma tuning. |
| HOG parameter investigation | Different HOG cell-size experiments. |
| PCA analysis | Component selection and explained-variance plots. |
| Full dataset evaluation | Experiment configuration records 60,000 training and 10,000 test images. |
| Evaluation of all six methods | Six-method test comparison and prediction files. |
| Statistical testing | McNemar comparison using model predictions. |
| Neural network comparison | CNN implementation and training outputs. |
| Texture feature investigation | LBP and class-wise comparison outputs. |
| Shirt class analysis | Shirt F1-score comparison. |

## 10. Team Members and Contributions

### Member 1: RAJESH TURUBILLI

**Roll Number:** S20240020338

Principal contributions:
- Fashion-MNIST dataset research and selection.
- Data loading and preprocessing.
- Image reshaping and normalisation.
- HOG feature extraction.
- PCA and dimensionality reduction.
- Related project documentation.

### Member 2: NALLA VAMSI KRISHNA CHOUDHURY

**Roll Number:** S20240020313

Principal contributions:
- Classification algorithm implementation.
- KNN and SVM classification approaches.
- Proposed HOG + PCA + RBF SVM methodology.
- Experimental evaluation and performance comparison.
- Result analysis and classification reports.
- Related project documentation.

### Shared Responsibilities

Both members contributed to:
- Project planning and problem formulation.
- Understanding the overall pattern recognition workflow.
- Reviewing experimental results.
- Interpreting final findings.
- Discussing limitations and future improvements.
- Reviewing and finalising the project report.

---

## 11. GitHub Repository

**Repository:**  
https://github.com/rajesht11-de/PR_project_rectified

The repository contains the revised implementation notebook, project report, feedback presentation, prediction arrays, confusion matrices, experiment settings and evaluation results.

---

**Course:** Pattern Recognition  
**Project:** Fashion-MNIST Image Classification  
**Academic Year:** M2026
