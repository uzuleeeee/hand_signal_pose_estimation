# Hand signal pose estimation
Perform real-time recognition of 10 custom poses used by South Korean artillery units to signal numbers

## Project Overview
This project aims to classify poses from a real-time camera feed into one of 10 poses used by South Korean artillery units

### South Korean artillery unit hand signals
[![Hand signal demonstration video](https://img.youtube.com/vi/q86A75UKb5k/0.jpg)](https://youtu.be/q86A75UKb5k?si=U6-gH_-DCyIh8Kdv&t=14)


South Korean artillery units use hand signals to communicate the numbers 0 - 9
- Used to accurately convey firing data in environments with high noise levels or where voice communication is impossible.

## Development Process

### Dataset
The data was collected using OpenCV to capture images from the webcam and MediaPipe's Pose model to detect pose landmarks from the frame.

<img src="https://i.imgur.com/AzKNp7A.png" width="500">

Of the 33 landmarks available, landmarks 11 - 24 were stored as all 10 poses were based on the upper torso.

### Training
Using Scikit-learn, 5 models (RandomForestClassifier, GradientBoostingClassifier, Support Vector Classifier, KNeighborsClassifier, LogisticRegression) were trained and evaluated using cross validation.

Logistic Regression had the best performance in terms of accuracy, precision, and recall, and also had the fastest prediction speed.
The Logistic Regression model was then trained on the full dataset and implemented in the final testing of the model.

### Testing the Model
Using the trained Logistic Regression model, live predictions from a webcam feed were made.
The predicted label and probability is shown on the webcam feed using OpenCV.
