# Cybersecurity Attacks Exploratory Data Analysis

## Overview
This project explores a cybersecurity network attack dataset using exploratory data analysis (EDA).  
The objective is to understand attack behavior, system response patterns, and the relationship between anomaly scoring and detection actions.

The analysis focuses on identifying trends across operating systems, attack types, severity levels, network activity, and security responses.

---

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Key Areas of Analysis
- Attack distribution across operating systems
- Relationship between attack types, severity, and protocol
- Anomaly score behavior across features
- System response patterns (Blocked / Allowed / Logged)
- Network activity distribution (ports, segments, timestamps)

---

## Key Takeaways

| Finding | Implication |
|--------|-------------|
| Windows dominates attack volume | Reflects market share rather than inherent vulnerability |
| Attack types are evenly distributed across OS, protocol, and severity | Dataset appears synthetically balanced |
| Anomaly scores show no correlation with any feature | Score is heuristic and global, not feature-driven |
| Anomaly score does not influence Action Taken | Detection response is independent of scoring |
| Most events are handled by 1–2 systems | No single security layer provides full coverage |
| Port 56765 has the highest median anomaly score | Potential candidate for deeper investigation in real environments |
| No temporal attack patterns by day or hour | Attacks are uniformly distributed without time-based structure |

---

## Important Note
Several uniform distributions observed in this dataset (severity, protocol, network segment) suggest it may be synthetically generated or heavily balanced for machine learning purposes.

As a result, findings should be interpreted with caution, especially when considering real-world cybersecurity applicability.

---

## Project Notebook
https://www.kaggle.com/code/amrkabbary/cybersecurity-attacks-exploratory-data-analysis

---

## Purpose
This project was built as part of my data analytics portfolio to demonstrate:
- Exploratory analysis of cybersecurity data
- Pattern detection in structured logs
- Interpretation of security system behavior
- Ability to translate raw data into insights

---
