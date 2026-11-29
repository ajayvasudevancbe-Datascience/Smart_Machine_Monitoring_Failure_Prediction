# 🏭 Smart Machine Monitoring – Failure Prediction

## 📌 Project Overview

An end-to-end **Machine Learning project** that predicts industrial machine failures using sensor data and an **XGBoost classification model**.

The project uses machine sensor information to identify potential failures and provides an interactive Streamlit dashboard for monitoring and prediction.

## 🚀 Live Demo

[**Open Streamlit Application**](https://smart-manufacturing-ai-nzdjnlfuvg4tfjelfjrfjh.streamlit.app/)

## 🎯 Project Objectives

- Analyze industrial machine sensor data.
- Identify machine failure patterns.
- Develop a machine failure prediction model.
- Predict machine failure probability.
- Evaluate model performance.
- Build an interactive monitoring dashboard.
- Support predictive maintenance analysis.

## 📊 Dataset

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Records:** 10,000
- **Problem Type:** Binary Classification
- **Target Variable:** Machine Failure (0/1)

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Processing |
| NumPy | Numerical Operations |
| Scikit-learn | Machine Learning |
| XGBoost | Failure Classification |
| Plotly | Interactive Visualizations |
| Streamlit | Dashboard Development |

## 🔄 Machine Learning Workflow

```mermaid
flowchart TD
    A(["🏭 Dataset Collection"])
    B["1. Data Cleaning"]
    C["2. Exploratory Data Analysis"]
    D["3. Feature Engineering"]
    E["4. Data Preprocessing"]
    F["5. Model Training"]
    G["6. Model Evaluation"]
    H["7. Failure Prediction"]
    I["8. Dashboard Development"]
    J["9. Interactive Visualization"]
    K(["🚀 Deployment"])

    A --> B --> C --> D --> E
    E --> F --> G --> H
    H --> I --> J --> K

    style A fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px
    style B fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style C fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style D fill:#FEF3C7,stroke:#D97706,color:#78350F
    style E fill:#FEF3C7,stroke:#D97706,color:#78350F
    style F fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    style G fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    style H fill:#FCE7F3,stroke:#DB2777,color:#831843
    style I fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style J fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style K fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px
```

## 💡 Key Features

- Industrial machine monitoring
- Machine failure prediction
- Failure probability estimation
- Interactive dashboard
- Model performance evaluation
- CSV upload and analysis
- Prediction history

## 🤖 Machine Learning Model

**Algorithm:** XGBoost Classifier

**Problem:** Binary Classification

**Target:** Machine Failure (0/1)

## 📊 Application Features

- View machine monitoring information.
- Upload CSV files for analysis.
- Generate machine failure predictions.
- View failure probabilities.
- Explore interactive Plotly visualizations.
- Review prediction history.

## ▶️ Run Locally

Clone the repository:

```bash
git clone https://github.com/ajayvasudevancbe-Datascience/Smart-Manufacturing-AI.git
```

Navigate to the project folder:

```bash
cd Smart-Manufacturing-AI
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run app.py
```

## 👨‍💻 Author

**Ajay Vasudevan**

B.Sc. Data Science

- GitHub: [ajayvasudevancbe-Datascience](https://github.com/ajayvasudevancbe-Datascience)
- LinkedIn: [Ajay Vasudevan](https://www.linkedin.com/in/ajay-vasudevan-8800953a1/)

