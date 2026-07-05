# Hand Gesture Recognition Using Machine Learning

## SkillCraft Technology - Machine Learning Task 04

This project implements a machine learning model to recognize and classify different hand gestures from image data.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Pillow
- Scikit-learn
- Joblib
- Google Colab

## Machine Learning Algorithm

Support Vector Machine (SVM)

## Gesture Classes

- Palm
- L
- Fist
- Fist Moved
- Thumb
- Index
- OK
- Palm Moved
- C
- Down

## Project Workflow

1. Downloaded and extracted the LeapGestRecog dataset.
2. Explored the dataset folder structure.
3. Loaded hand gesture images from 10 subjects.
4. Selected image samples from each gesture class.
5. Converted images to grayscale.
6. Resized images to 64 x 64 pixels.
7. Flattened images into feature vectors.
8. Normalized pixel values between 0 and 1.
9. Split the dataset into training and testing sets.
10. Trained an SVM model using a linear kernel.
11. Predicted hand gesture classes.
12. Evaluated the model using accuracy, precision, recall, and F1-score.
13. Created a confusion matrix.
14. Visualized sample gesture predictions.

## Dataset

LeapGestRecog Hand Gesture Recognition Database from Kaggle.

The dataset contains 10 hand gesture classes performed by 10 subjects.

## Note

The trained model `.pkl` file is not included because its file size exceeds GitHub's web upload limit. The model can be retrained by running the provided notebook.

## Repository Naming

SCT_ML_4

## Author

Anjlee s
