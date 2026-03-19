# Spam Message Detection using Pattern Recognition

## Overview  
This project implements a machine learning system to classify text messages as spam or ham (non-spam). The system applies pattern recognition techniques using natural language processing and supervised learning models.

The objective of this project is to demonstrate how artificial intelligence can be applied to a real-world problem such as spam detection.

---

## Dataset  
The dataset used in this project is the SMS Spam Collection Dataset:

Kaggle: https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset  
UCI Repository: https://archive.ics.uci.edu/dataset/228/sms+spam+collection  

The dataset contains 5,572 labeled messages categorized as spam or ham.

---

## Methodology  

### Data Cleaning  
- Removed unnecessary columns containing mostly missing values  
- Renamed columns to `label` and `message`  
- Converted labels from categorical values to numerical format (ham = 0, spam = 1)  

### Text Preprocessing  
- Converted text to lowercase  
- Removed punctuation and numerical values  
- Removed stopwords  

### Feature Extraction  
- Applied TF-IDF (Term Frequency-Inverse Document Frequency) to convert text into numerical feature vectors  

### Model Training  
Two machine learning models were implemented:  
- Naive Bayes  
- Logistic Regression  

### Evaluation  
Models were evaluated using:  
- Accuracy  
- Classification report (precision, recall, F1-score)  
- Confusion matrix  

---

## Results  

| Model                | Accuracy |
|---------------------|----------|
| Naive Bayes         | 96.23%   |
| Logistic Regression | 96.32%   |

Both models achieved high accuracy, with Logistic Regression performing slightly better.

---

## Limitations  
- Some spam messages were incorrectly classified as ham (false negatives)  
- Models rely only on textual patterns  
- Performance may vary with different datasets  

---

## Future Work  
- Use larger and more diverse datasets  
- Apply advanced models such as deep learning techniques  
- Improve feature extraction methods  
- Incorporate additional features such as message metadata  

---

## Example Predictions  

| Message                                      | Prediction |
|----------------------------------------------|------------|
| Congratulations! You have won a free iPhone  | Ham        |
| Claim your prize now!!!                      | Spam       |
| Can you send me the notes from class?        | Ham        |

---

## Project Structure  

Spam-Message-Detection/  
│── data/  
│── notebook/  
│── README.md  

---

## Links  

GitHub Repository:  
https://github.com/HadiAkbar/Spam-Message-Detection-Using-Pattern-Recognition  

Colab Notebook:  
https://colab.research.google.com/drive/1Yv_ssDiIfjBg_iZAGUTSc5SBQ2hBMWk2  

---

## Author  

Hadi Akbar  
University of New Brunswick  
CS 4795 – Artificial Intelligence  

---

## References  

- SMS Spam Collection Dataset (Kaggle)  
- UCI Machine Learning Repository  
- Russell, S., and Norvig, P., Artificial Intelligence: A Modern Approach  
- Scikit-learn Documentation  
