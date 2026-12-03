# 🏏 Indian Cricket Player Face Identification

## 📌 Project Overview

This project is an Indian Cricket Player Face Identification System developed using Python and Deep Learning.

It uses **MobileNetV2 Transfer Learning** to identify five Indian cricket players from uploaded images.

The model predicts the player's name and displays the prediction confidence score.

## 🎯 Project Objectives

- Identify Indian cricket players from images.
- Apply Deep Learning and Transfer Learning techniques.
- Train a model using cricket player image datasets.
- Predict player names from uploaded photographs.
- Evaluate model performance using test data.

## 👨‍💻 Players Included

The model is trained to recognize these five players:

1. Jasprit Bumrah
2. MS Dhoni
3. Ravindra Jadeja
4. Rohit Sharma
5. Virat Kohli

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- OpenCV
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- PIL (Pillow)
- Google Colab

## 🧠 Model Architecture

This project uses **MobileNetV2**, a pretrained Convolutional Neural Network (CNN), with Transfer Learning.

The base model is initialized with ImageNet weights and its pretrained layers are frozen.

Additional layers include:
- Data Augmentation
- Rescaling
- Global Average Pooling
- Dense Layer (128 neurons)
- Dropout Layer
- Softmax Output Layer (5 classes)

## ⚙️ Project Workflow

1. Load and extract the cricket player image dataset.
2. Organize images according to player names.
3. Preprocess images and resize them to 128 × 128 pixels.
4. Encode player names into numerical labels.
5. Split the dataset into training, validation and testing sets.
6. Apply data augmentation.
7. Train the MobileNetV2-based classification model.
8. Evaluate the model using test data.
9. Upload a new image to predict the cricket player's name.
10. Display the predicted player and confidence score.

## 📊 Dataset Information

- Total Images: 328
- Number of Players: 5
- Image Dimensions: 128 × 128 × 3
- Training Set: 60%
- Validation Set: 20%
- Testing Set: 20%

## 📈 Model Performance

The model achieved the following test performance in the current notebook:

- Test Accuracy: 30.30%
- Test Loss: 1.8503

The model is a work in progress, and further improvements in accuracy are possible through additional training data and model optimization.

## ✨ Features

- Cricket player image classification.
- Image upload for prediction.
- Player name identification.
- Prediction confidence score.
- Top 5 prediction scores.
- Low-confidence prediction warning.
- Confusion matrix visualization.
- Training and validation accuracy graphs.
- Training and validation loss graphs.
- Saved trained model in Keras format.

## 📂 Project Files

- `Face_Identifiaction.ipynb` – Main Jupyter Notebook containing data preprocessing, model training, evaluation and prediction.
- `cricket_player_model.keras` – Saved trained model.
- `player_names.json` – Saved player class names.

## 🚀 How to Run the Project

This project is developed in Google Colab.

1. Open the notebook in Google Colab.
2. Upload the cricket player dataset ZIP file.
3. Run the notebook cells in order.
4. Train and evaluate the model.
5. Upload a cricket player's image using the image upload widget.
6. View the predicted player name and confidence score.

## 🔮 Future Improvements

- Improve model accuracy.
- Add more Indian cricket players.
- Increase the size and diversity of the dataset.
- Develop a user-friendly web application.
- Improve recognition of unclear and low-quality images.

## 👩‍💻 Author

**Saniya Koyal**
