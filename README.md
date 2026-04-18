# 🌱 Computer Vision Based Tea Leaf Diseases Detection Using Deep Learning Techniques  

Computer Vision based system for **automatic detection of tea leaf diseases** using deep learning techniques.  
This project aims to help farmers and tea estate managers quickly identify diseases from tea leaf images.

---

## 📌 Project Overview

Tea cultivation in Bangladesh faces major challenges due to fungal diseases and insect infestations.  
Manual inspection is slow and often inaccurate.  

This project proposes an **AI-based automated tea leaf disease detection system** that uses deep learning models to analyze leaf images and classify diseases.

This research was conducted as a **Final Year Thesis Project** in the **Department of Computer Science and Engineering, Daffodil International University**.

---

## 🎯 Objectives

- Build a **tea leaf image dataset** from tea gardens in Sylhet, Bangladesh.
- Apply **advanced preprocessing techniques** to improve image quality.
- Train and compare **multiple deep learning models**.
- Develop a **web-based system for real-time disease detection**.

---

## 🦠 Disease Classes

The system detects the following **6 categories**:

1. Brown Blight  
2. Caterpillar  
3. Healthy Leaf  
4. Leaf Rust  
5. Red Spider  
6. Tea Mosquito Bug  

---

## 📊 Dataset

- **Total Original Images:** 1,358  
- **After Data Augmentation:** 12,231 images  
- **Location:** Sylhet Tea Gardens, Bangladesh  

### Image Preprocessing
- Image Resizing
- Data Augmentation
- CLAHE Enhancement
- Background Removal (U²-Net)
- Normalization

---

## 🤖 Deep Learning Models

The following models were tested:

- MobileNetV3-Large
- Vision Transformer (ViT)
- EfficientNetV2-B0

### 🏆 Best Performing Model
**EfficientNetV2-B0**

Performance Results:

| Metric | Result |
|------|------|
| Accuracy | 97.88% |
| Recall | 94.61% – 99.18% |
| Inference Time | ~28 ms |
| Model Size | 29.8 MB |

---

## 🛠 Technologies Used

- Python  
- TensorFlow / Keras  
- OpenCV  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## 🌐 Web Application
<img width="1423" height="943" alt="image" src="https://github.com/user-attachments/assets/ed6098a5-533d-4680-9aef-482a3f3cd7a2" />



The trained model is deployed in a web-based system called **TeaGuard AI**.

Features:

- Upload tea leaf image
- Instant disease prediction
- Confidence score display
- Treatment recommendations
- Bilingual interface (English & Bangla)

---

## 📁 Project Structure

```
tea-leaf-disease-detection
│
├── dataset/
├── preprocessing/
├── models/
├── notebooks/
├── web-app/
├── results/
├── requirements.txt
└── README.md
```

---

## 📈 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve
- K-Fold Cross Validation

---

## 🌍 Impact

This system can help:

- Farmers detect tea diseases early
- Reduce pesticide misuse
- Improve crop production
- Support AI-based precision agriculture

---

## 📚 Thesis Information

**Title:**  
Computer Vision Based Tea Leaf Diseases Detection Using Deep Learning Techniques

**Authors:**  
Md. Shoaib Ahammed  
Debangshu Acharjee  

**Supervisor:**  
Mohammad Monirul Islam  
Assistant Professor, Department of CSE  
Daffodil International University

---

## 🔮 Future Work

- Mobile application deployment
- IoT-based smart agriculture integration
- Larger tea leaf dataset
- Real-time field monitoring system

---

## 👨‍💻 Author

**Md. Shoaib Ahammed**  
CSE Graduate | Full Stack Developer | AI Research Enthusiast
