# 🔒 Enhancing Insider Threat Detection with Machine Learning Techniques

### 🧠 Overview
Insider threats represent one of the most challenging cybersecurity problems faced by modern organizations.  
This project leverages **Machine Learning (ML)** techniques to detect insider threats by analyzing behavioral and activity patterns using the **CERT Insider Threat Dataset**.

By implementing and comparing multiple ML models, this research demonstrates that ensemble methods like **Random Forest** and **Adaboost** outperform traditional algorithms, achieving **97.5% accuracy**.  
To address data imbalance — a critical issue in threat detection — the project employs **SMOTE (Synthetic Minority Oversampling Technique)** for improved model generalization.

---

## 🏗️ System Architecture

**Phases:**
1. **Data Collection & Preprocessing**
   - Used the CERT 5.2 insider threat dataset with **830 behavioral features**.
   - Removed missing values and encoded categorical variables.
   - Features include user activity logs, USB usage, file operations, and time-based attributes.

2. **Handling Class Imbalance**
   - Applied **SMOTE** to balance insider and non-insider classes.
   - From 693,649 samples, only 1,307 were insider threats — addressed using synthetic oversampling.

3. **Model Building & Evaluation**
   - Algorithms used:
     - Logistic Regression (LR)
     - Decision Tree (DT)
     - Random Forest (RF)
     - Support Vector Machine (SVM)
     - K-Nearest Neighbors (KNN)
     - Naïve Bayes (NB)
     - Adaboost
     - XGBoost
   - Hyperparameter optimization using **Grid Search** and **Cross-Validation**.
   - Performance metrics: **Accuracy, Precision, Recall, F1-Score**.

---

## 📊 Results

| Model              | Accuracy | Precision | Recall | F1-Score |
|--------------------|-----------|-----------|--------|----------|
| Logistic Regression | 58% | 57% | 57% | 58% |
| Decision Tree | 97% | 98% | 97% | 97% |
| Random Forest | **97.5%** | 97% | 96% | 97% |
| KNN | 90% | 90% | 89% | 90% |
| SVM | 86% | 86% | 85% | 85% |
| Naïve Bayes | 75% | 76% | 74% | 74% |
| Adaboost | **97.5%** | 97% | 97% | 97% |
| XGBoost | 97% | 97% | 96% | 96% |

✅ **Best Performers:** Random Forest & Adaboost (97.5% accuracy)  
✅ **Balanced Evaluation:** Used F1-score to handle bias from class imbalance.  
✅ **Feature Set:** 830 features, including user activity patterns, file and USB logs.

---

## ⚙️ System Requirements

### 🖥️ Hardware
- **Processor:** Intel i7 or equivalent  
- **RAM:** 8 GB  
- **Storage:** 1 TB HDD or SSD  
- **Display:** 14” Color Monitor  

### 💽 Software
- **Operating System:** Windows 10  
- **Programming Language:** Python 3.x  
- **Frontend:** HTML, CSS, JavaScript  
- **Database:** SQLite  
- **Libraries Used:**
  ```bash
  pip install pandas numpy scikit-learn xgboost imbalanced-learn matplotlib seaborn
  ```

---

## 🧩 Project Structure

```
Enhancing_Insider_Threat_Detection/
│
├── data/
│   └── CERT_dataset.csv
│
├── notebooks/
│   └── Insider_Threat_Detection.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── model_training.py
│   ├── smote_balancing.py
│   ├── evaluation.py
│   └── visualization.py
│
├── webapp/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── app.py
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🚀 Execution Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/Enhancing_Insider_Threat_Detection.git
   cd Enhancing_Insider_Threat_Detection
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Preprocessing**
   ```bash
   python src/preprocessing.py
   ```

4. **Apply SMOTE and Train Models**
   ```bash
   python src/model_training.py
   ```

5. **Launch Web App (Optional)**
   ```bash
   python webapp/app.py
   ```
   Visit `http://localhost:5000` to view the dashboard.

---

## 🧠 Key Highlights

- 🔍 **Addresses Data Imbalance:** SMOTE ensures better minority class learning.  
- 📈 **Comprehensive Algorithm Comparison:** Eight ML models benchmarked on the same dataset.  
- ⚡ **High Accuracy:** Ensemble models achieved **97.5%**.  
- 🧾 **Real-World Relevance:** Works with actual CERT activity logs.  
- 🔧 **Scalable Implementation:** Can integrate with real organizational monitoring systems.  

---

## 📚 References
1. S. G. et al., *“A Pragmatic Enquiry to Learn Recent Trends in Insider Threat Detection Approaches,”* ICCPCT 2024.  
2. F. Femi-Oyewole et al., *“Survey on Predictive Algorithms to Detect Insider Threat on a Network,”* SEB4SDG 2024.  
3. H. E.-E. Abdallah et al., *“Performance Evaluation Framework for Insider Threat Detection Using ML,”* IMSA 2024.  
4. D. Sridevi et al., *“Detecting Insider Threats in Cybersecurity Using ML and DL,”* 2023.  
5. R. Yousef et al., *“A Machine Learning Framework for Insider Cyber-Crime Detection,”* ICSCAN 2023.  

---

## 👥 Authors
- **Pennada Siva Satya Prasad**, Centurion University of Technology and Management  
- **Sasmita Kumari Nayak**, Centurion University of Technology and Management  
- **M. Vamsi Krishna**, Aditya University  

---

## 📜 License
This project is licensed under the **MIT License** — feel free to use, modify, and share with attribution.

---

### 🌐 Citation
If you use this project or refer to this paper in your research, please cite:

> *P. S. S. Prasad, S. K. Nayak, M. V. Krishna, "Enhancing Insider Threat Detection with Machine Learning Techniques," 2024 IEEE International Conference on Integrated Intelligence and Communication Systems (ICIICS), 2024.*
