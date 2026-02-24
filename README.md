# AI-Driven Financial Fraud Detection & Risk Mitigation System

##  Project Overview
This project develops a machine learning model to detect fraudulent financial transactions using a simulated 30-day dataset containing over 6.3 million records.

The objective is to proactively detect fraud while handling extreme class imbalance (~0.1%).

---

##  Key Highlights
- Time-based train-test split
- XGBoost classifier
- scale_pos_weight for imbalance handling
- Feature engineering based on fraud behavior
- Near-perfect classification performance on simulated dataset
- Business-oriented prevention recommendations

---

##  Key Insights
- Fraud occurs mainly in TRANSFER and CASH-OUT
- Fraud often involves account draining
- Balance inconsistencies strongly indicate fraud

---

## Model Considerations
The dataset contains deterministic balance patterns, leading to strong separability. Real-world deployment would require additional behavioral features and continuous monitoring.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Seaborn
- XGBoost
- Scikit-learn

---

##  Future Improvements
- Threshold tuning
- Model calibration
- Cross-validation
- Production deployment simulation

---

## Author
Mandar