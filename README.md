<div align="center">


    
# 🦴 OsteoAI

### Hybrid Deep Learning Framework for Knee Osteoporosis Diagnosis

Classifies knee X-ray images as **Normal**, **Osteopenia** or **Osteoporosis**, through a Django web app.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1.1-092E20?logo=django&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.16.1-FF6F00?logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.8+-5C3EE8?logo=opencv&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?logo=scikitlearn&logoColor=white)

</div>

---

## Overview

Manual reading of knee X-rays for bone density loss is time-consuming and needs expert analysis. OsteoAI automates a first assessment using **DenseNet121 transfer learning** with medical image preprocessing, and presents the results in an end-to-end web application.

## Features

- User registration and login
- Model training from the web interface
- Exploratory data analysis (class distribution and sample images)
- Real-time prediction from an uploaded X-ray (JPG, JPEG, PNG)
- Confidence scores, class probabilities and medical recommendations
- Metrics (accuracy, precision, recall, F1, AUC, confusion matrix) saved as JSON
- Trained model saved in `.keras` and `.h5` formats

## Pipeline

```mermaid
flowchart LR
    A[Knee X-ray] --> B[Grayscale enhancement<br/>+ CLAHE]
    B --> C[Resize and<br/>normalize]
    C --> D[DenseNet121<br/>transfer learning + fine-tuning]
    D --> E{Prediction}
    E --> F[Normal]
    E --> G[Osteopenia]
    E --> H[Osteoporosis]
```

Training uses a stratified train-test split and class balancing.

## Dataset

1,860 knee X-ray images in 3 classes.

| Class | Images |
|---|---|
| Normal | ~500 |
| Osteopenia | ~620 |
| Osteoporosis | ~740 |

![Class distribution](assets/class_distribution.png)

## Results

**Best model: DenseNet121**

| Accuracy | Precision | Recall | F1 Score |
|:---:|:---:|:---:|:---:|
| 83.33% | 83.33% | 83.33% | 83.52% |

### Performance Metrics

![Model performance radar chart](assets/performance_radar.png)

### Training Curves (80 epochs)

![Training and validation accuracy](assets/accuracy_curve.png)

![Training and validation loss](assets/loss_curve.png)

Training accuracy reaches about 94% while validation accuracy levels off near 83%, which indicates some overfitting.

## 🖥️ Screenshots

<table>
<tr>
<td width="50%" align="center"><b>Login</b><br><br><img src="assets/Login.png" width="100%"></td>
<td width="50%" align="center"><b>Home</b><br><br><img src="assets/Home.png" width="100%"></td>
</tr>
<tr>
<td width="50%" align="center"><b>Training</b><br><br><img src="assets/Training Dashboard.png" width="100%"></td>
<td width="50%" align="center"><b>EDA Analysis</b><br><br><img src="assets/EDA Dashboard.png" width="100%"></td>
</tr>
<tr>
<td width="50%" align="center"><b>Result-1</b><br><br><img src="assets/Prediction.png" width="100%"></td>
<td width="50%" align="center"><b>Result-2</b><br><br><img src="assets/Prediction1.png" width="100%"></td>
</tr>
</table>

## Usage

1. Register and log in.
2. Explore the dataset on the **EDA** page.
3. Train the model on the **Training** page.
4. Upload a knee X-ray on the **Prediction** page and click **Predict Disease**.

## Future Work

- Grad-CAM visualization
- Vision Transformer integration
- Multimodal learning
- More explainable AI techniques

## ⚠️ Disclaimer

This project is for research and educational purposes only. It is not a certified medical device and must not replace diagnosis by a qualified medical professional.
The system is intended as an AI-assisted screening tool, not a replacement for diagnosis by Doctor.
