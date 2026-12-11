# 🧩 Autism Detection System

### A Web-Based Multimodal Screening System Using Facial Image Analysis and Behavioral Questionnaire Data

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
</p>

---

## 📌 Overview

The **Autism Detection System** is a web-based multimodal screening application designed to estimate the likelihood of Autism Spectrum Disorder (ASD) using two input sources:

- **Behavioral Questionnaire:** Analyzes questionnaire responses and relevant demographic information.
- **Facial Image Analysis:** Uses a deep learning-based image classification model to analyze uploaded facial images.

The application integrates machine learning and deep learning models to generate screening results through an interactive web interface.

It also provides prediction confidence information, general suggestions and downloadable PDF reports.

> **Disclaimer:** This is an academic screening project, not a medical diagnostic tool. It cannot replace professional clinical evaluation.

---

## ✨ Key Features

- 🧠 **Multimodal Screening** – Behavioral questionnaire and facial image analysis.
- 📋 **Behavioral Assessment** – Processes questionnaire responses and demographic information.
- 🖼️ **Facial Image Analysis** – CNN-based facial image classification.
- 📊 **Prediction Results** – Displays screening outcomes and confidence information.
- 📄 **PDF Reports** – Generates downloadable screening reports.
- 💡 **Suggestions** – Provides general guidance based on screening results.
- 🌐 **Interactive Interface** – Streamlit frontend with Flask backend functionality.

---

## 🏗️ System Architecture

The application processes behavioral questionnaire responses and facial images through separate prediction pipelines.

```mermaid
flowchart TD
    A["User"] --> B["Streamlit Web Interface"]
    B --> C{"Assessment Type"}
    C --> D["Behavioral Questionnaire"]
    C --> E["Facial Image Upload"]
    D --> F["Data Preprocessing"]
    F --> G["Feature Scaling"]
    G --> H["Machine Learning Model"]
    E --> I["Image Preprocessing"]
    I --> J["CNN Deep Learning Model"]
    H --> K["Prediction Results"]
    J --> K
    K --> L["Screening Output"]
    L --> M["Confidence Information"]
    L --> N["Suggestions"]
    L --> O["PDF Report"]
```

---

## ⚙️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | Flask |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / Keras |
| Data Processing | Pandas, NumPy |
| Model Persistence | Joblib |
| Image Processing | Pillow |
| Development Tools | VS Code, Git, GitHub |

---

## 🔬 Machine Learning & Deep Learning

### 1. Behavioral Questionnaire Model

Uses structured questionnaire responses and demographic information for machine learning-based prediction.

**Input Features:**
- Age and gender
- Ethnicity
- Jaundice history
- Family history of ASD
- Previous use of screening applications
- Behavioral questionnaire responses (Q1–Q8)
- Person completing the assessment

**Processing Pipeline:**
1. Collect questionnaire responses.
2. Preprocess input features.
3. Apply the trained feature scaler.
4. Load the trained machine learning model.
5. Generate prediction results and confidence information.

### 2. Facial Image Classification Model

Uses a Convolutional Neural Network (CNN) developed with TensorFlow/Keras.

**Processing Pipeline:**
1. Upload a facial image.
2. Resize the image to 224 × 224 pixels.
3. Preprocess the image.
4. Pass the image through the trained CNN model.
5. Generate image classification results.

### 3. Screening Results

The application presents the outputs of its assessment components through the web interface, along with confidence information and general suggestions.

---

## 📂 Project Structure

```text
Autism-Detection-System/
│
├── ASD/
│   ├── Application Source Code
│   ├── Machine Learning Components
│   ├── Deep Learning Components
│   └── Supporting Resources
│
├── ASD_Report_Test1.pdf
├── feedback.csv
├── temp_Test1.jpg
├── users.json
│
└── README.md
```

*Refer to the actual repository files for the complete project structure.*

---

## 🚀 Getting Started

### Prerequisites

- Python
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/TejasTalele23/Autism-Detection-System.git
```

### 2. Navigate to the Project

```bash
cd Autism-Detection-System
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```powershell
venv\Scripts\activate
```

### 4. Install Dependencies

If a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

### 5. Run the Application

Navigate to the application directory:

```bash
cd ASD
```

Run the Streamlit entry-point file:

```bash
streamlit run your_app_file.py
```

Replace `your_app_file.py` with the actual Streamlit application filename. Start the Flask backend separately if required by your configuration.

---

## 🎯 Project Objectives

- Explore machine learning applications in behavioral screening.
- Apply deep learning to facial image classification.
- Develop an interactive web-based screening application.
- Integrate trained models into a usable application.
- Generate accessible screening results and reports.

---

## 🔮 Future Enhancements

- Improve model performance and generalization.
- Add explainability techniques for model predictions.
- Enhance image preprocessing.
- Strengthen data privacy and application security.
- Improve accessibility and user experience.
- Perform further model validation.

---

## ⚠️ Disclaimer

This project is developed for academic, educational and research purposes.

The predictions are experimental model outputs and must not be interpreted as a confirmed diagnosis of Autism Spectrum Disorder. A proper ASD diagnosis requires evaluation by qualified healthcare professionals.

This application is not a substitute for medical advice, diagnosis or treatment.

---

## 👨‍💻 Developer

**Tejas Talele**

Computer Engineer | Java Developer | Aspiring Software Engineer

- **GitHub:** [@TejasTalele23](https://github.com/TejasTalele23)
- **LinkedIn:** [tejastalele](https://www.linkedin.com/in/tejastalele/)
- **Email:** [tejastalele23@gmail.com](mailto:tejastalele23@gmail.com)

---

<p align="center">
  <strong>Built with curiosity, code, and technology for social impact.</strong>
</p>
