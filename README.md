<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=30&duration=3000&pause=1000&color=2196F3&center=true&vCenter=true&width=600&lines=Mess+Analysis+Data+Project;Predictive+Wait+Time+Modeling;Simulated+Cafeteria+Insights" alt="Typing SVG" />
  
  <br/>

  [![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge&logo=github)](https://github.com/prithishmisra23/mess-analysis)
  [![Language](https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python)](https://github.com/prithishmisra23/mess-analysis)
  [![Framework](https://img.shields.io/badge/Framework-Jupyter-orange?style=for-the-badge&logo=jupyter)](https://github.com/prithishmisra23/mess-analysis)
  [![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](https://github.com/prithishmisra23/mess-analysis)
</div>

<br/>

<div align="center">
  <a href="#-exterior--project-overview">🏢 Overview</a> •
  <a href="#-reception--about-the-project">🚪 About</a> •
  <a href="#-vision-floor">👔 Vision</a> •
  <a href="#-intelligence-lab">🤖 Intelligence Lab</a> •
  <a href="#-operations-room">📊 Operations</a>
</div>

<br/>

---

## 🏢 Exterior — Project Overview

> *"Stop guessing the queue. Predict the wait."*

| Key | Value |
| --- | --- |
| **Name** | Mess Analysis |
| **Version** | `1.0.0` |
| **Status** | 🟢 Active |
| **Type** | Data Science & Machine Learning |
| **Primary Language** | Python |
| **License** | MIT |
| **Author** | [Prithish Misra](https://github.com/prithishmisra23) |

---

## 🚪 Reception — About the Project

Tired of waiting 20 minutes in a mess line only to receive mediocre food? This project tackles the age-old student problem of cafeteria logistics. By simulating mess crowd data, waiting times, and food quality, we apply Exploratory Data Analysis (EDA) and predictive modeling to find the optimal times to eat.

### 👥 Who is this for?

| User Type | Use Case |
| :--- | :--- |
| **Students** | Determine the best time to go to the mess to minimize waiting. |
| **Data Enthusiasts** | Review an end-to-end example of EDA and Linear Regression. |
| **Mess Management** | Understand crowd distribution and optimize staff allocation. |

### 🔍 The Core Problem

```diff
❌ Before:
Guessing when the mess is empty, showing up during peak hours, waiting 20 mins, and getting stressed kitchen food.

✅ After:
Using predictive modeling to know exactly how long the wait will be based on the day and time, ensuring maximum efficiency.
```

---

## 👔 Vision Floor

### 🎯 Purpose
To bring data transparency to everyday chaotic environments like student cafeterias, proving that even mundane tasks can be optimized through data science.

### 📐 Design Philosophy

| Principle | Application |
| :--- | :--- |
| **Simplicity First** | Using simulated but highly logical data constraints before moving to complex real-world data collection. |
| **Visual Clarity** | Employing Seaborn and Matplotlib to make trends instantly recognizable. |
| **Explainable AI** | Using Linear Regression instead of a black-box model to understand *why* the wait time increases (coefficient analysis). |

---

## 🤖 Intelligence Lab

Welcome to the data core of the project. This is where the raw simulation turns into predictive power.

### 🧬 ML Pipeline Architecture

```mermaid
graph TB
    A[Data Simulation] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[One-Hot Encoding]
    D --> E[Train/Test Split]
    E --> F[Linear Regression Model]
    F --> G[Wait Time Prediction]
    F --> H[Feature Importance Analysis]
```

### 🧠 Model Details

| Attribute | Details |
| :--- | :--- |
| **Algorithm** | Linear Regression |
| **Evaluation Metric** | R² Score |
| **Target Variable** | `WaitingTime` |
| **Key Features** | `Crowd`, `Time` (Breakfast, Lunch, Dinner), `Day` |
| **Accuracy** | ~0.90+ (Due to controlled simulation constraints) |

### 🔗 Feature-to-Target Relationship

| Feature | Impact on Target (`WaitingTime`) | Hypothesis Validation |
| :--- | :--- | :--- |
| `Crowd` | **High Positive** | Confirmed: More crowd directly correlates to higher wait times. |
| `Time_Lunch` | **Moderate Positive** | Confirmed: Lunch acts as an amplifier for crowd volume. |
| `FoodQuality` | **Excluded** | Intentional: Quality cannot be known prior to visiting. |

### 🔮 Future Upgrade Paths
- **Real Data Integration:** Implement a web scraper or a live counter (e.g., IoT camera) to replace simulated data.
- **Advanced Modeling:** Transition to Random Forest or Gradient Boosting if non-linear patterns emerge in real data.
- **Time-Series Analysis:** Add timestamps instead of discrete categories for finer predictions.

---

## ⚙️ Engineering Floor

### 🗂️ Project Structure

```bash
mess-analysis/
├── mess_analysis.ipynb   # Main Jupyter Notebook containing EDA & Modeling
└── README.md             # This premium documentation
```

### 💻 Technology Stack

| Category | Technology |
| :--- | :--- |
| **Language** | Python 3.x |
| **Environment** | Jupyter Notebook |
| **Data Manipulation** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | Scikit-Learn |

---

## ☁️ Infrastructure Floor

### 🛠️ Local Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/prithishmisra23/mess-analysis.git
   cd mess-analysis
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. **Run the Notebook:**
   ```bash
   jupyter notebook mess_analysis.ipynb
   ```

---

## 📊 Operations Room

### 🌿 Development Workflow

```mermaid
gitGraph
    commit id: "init"
    commit id: "add simulation"
    branch feature/eda
    checkout feature/eda
    commit id: "seaborn plots"
    checkout main
    merge feature/eda
    branch feature/model
    checkout feature/model
    commit id: "linear regression"
    checkout main
    merge feature/model
    commit id: "docs: add premium readme"
```

### 📋 Quality Checklist
- [x] Data Generation Logic is sound
- [x] Visualizations are clear and labeled
- [x] Model prevents data leakage
- [x] Code is thoroughly commented

---

## 📚 Archive

### 📈 Metrics Scale Reference

| Metric | Range | Meaning |
| :--- | :--- | :--- |
| **Crowd** | 1 - 10 | 1 = Empty, 10 = Packed |
| **Quality** | 1 - 10 | 1 = Inedible, 10 = Excellent |
| **Wait Time**| 2+ mins| Minimum wait is 2 minutes |

---

<br/>

<div align="center">
  <i>"Data is just a queue waiting to be processed."</i>
  <br/><br/>
  <a href="https://github.com/prithishmisra23">
    <img src="https://img.shields.io/badge/GitHub-Profile-black?style=for-the-badge&logo=github" alt="GitHub Profile" />
  </a>
</div>
