# ATS RE604 EMNIST HOG SVM Classification

Nama: Septedy Indrajannah  
NIM: 4222211006  
Mata Kuliah: Machine Vision / Computer Vision  
Kode Mata Kuliah: RE604

This project is a midterm project for the Machine Vision / Computer Vision course.

The objective of this project is to classify handwritten letters from the EMNIST Letters dataset using Histogram of Oriented Gradients (HOG) feature extraction and Support Vector Machine (SVM) classifier.

## Dataset

The dataset used in this project is EMNIST Letters from Kaggle.

Only 2600 balanced samples are used:
- 26 letter classes
- 100 samples for each class

The dataset is split into:
- 80% training data
- 20% testing data

## Method

The classification pipeline consists of:

1. Load EMNIST Letters dataset
2. Select 2600 balanced samples
3. Shuffle the dataset
4. Visualize sample images
5. Split data into training and testing sets
6. Extract HOG features
7. Train SVM classifier
8. Tune HOG and SVM parameters using Grid Search with LOOCV
9. Evaluate model performance

## HOG Parameters

The HOG parameters tested include:
- orientations
- pixels_per_cell
- cells_per_block

## SVM Parameters

The SVM parameters tested include:
- kernel
- C
- gamma

## Evaluation Metrics

The model is evaluated using:
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-score

## Final Result

The best model was obtained using HOG feature extraction and SVM classifier with Grid Search and LOOCV evaluation.

## Files

- `EMNIST_HOG_SVM_LOOCV.ipynb`: Main notebook containing the full implementation and results.
- `requirements.txt`: Python libraries required to run the notebook.
- `.gitignore`: Ignored files and folders, including dataset files.