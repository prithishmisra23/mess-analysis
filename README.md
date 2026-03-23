# Mess Analysis 🍱

A small, honest look at why I’m always waiting in line at the mess and if there’s a better time to go. 

## 📊 Project Overview
This project uses a simulated dataset (~50 entries) to analyze mess traffic patterns across:
- **Breakfast**: High expectations of peace.
- **Lunch**: The peak rush hour.
- **Dinner**: The mystery middle ground.

## 🛠 Features
- **Data Simulation**: Created using Python's `numpy` and `pandas`. No real data was harmed (or collected) during this study.
- **EDA**: Visualized crowd levels vs. waiting times using `matplotlib` and `seaborn`.
- **Prediction**: A Linear Regression model that tries to guess how long you'll wait based on the crowd, time, and day.

## 🧠 What I Learned
- **Crowd = Waiting**: Obviously. Every extra person adds about 2.5 minutes to the wait.
- **Quality Hits**: Food quality actually seems to drop when it gets too crowded. Kitchen stress is real.
- **Lunch is Pain**: Even with the same crowd level, lunch rush somehow feels slower.

## 📂 File Structure
- `mess_analysis.ipynb`: The main notebook with all the code and thinking.
- `README.md`: This file!

## 🚀 How to Run
Just open the `.ipynb` file in VS Code or Jupyter and run the cells. You’ll need `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scikit-learn`.

---
*Created as part of a small student-style experiment.*
