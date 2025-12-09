Leverage Point Detection in Regression

A clean and efficient implementation for detecting high-influence observations in regression datasets using statistical leverage (hat values) and cutoff thresholds.

📌 Overview

This project focuses on identifying data points that disproportionately influence regression models. By calculating leverage values and comparing them against a statistical cutoff, the workflow helps you flag unusual or problematic observations that may distort model performance.

✨ Features

Compute hat values for each observation

Automatically calculate leverage cutoff: 3 × (k + 1) / n

Identify high-influence data points

Clean and minimal Python implementation

Beginner-friendly, analysis-ready workflow

🧠 Formula Used

Cutoff for leverage:

cutoff
=
3
×
𝑘
+
1
𝑛
cutoff=3×
n
k+1
	​


Where:

k = number of predictors

n = number of observations

📂 Project Structure
├── leverage_detection.ipynb
├── data/
│   └── your_dataset.csv
└── README.md

🚀 How to Use

Load your dataset

Set k and n according to the data

Run the script to compute hat values

Compare values with cutoff to detect high-leverage points

🛠 Requirements

Python 3.8+

NumPy

Pandas

Scikit-learn

Matplotlib (optional for visualization)

Install dependencies:

pip install numpy pandas scikit-learn matplotlib

📈 Example Output
Cutoff for leverage value: 0.144
High leverage points: [3, 14, 26]

📜 License
