#  Student Productivity Intelligence System

>  Consolation Prize — IIT Mandi Xpecto'26 × Siemens Digital Industries Software

A 3-part machine learning pipeline that predicts student productivity and provides exact data-driven habit change recommendations.  
Built using the **AI Studio from the Altair RapidMiner Platform**.

---

## 📌 Project Details

| | |
|-|-|
| Contest | IIT Mandi Xpecto'26 — Data Science Contest |
| Theme | Education |
| Platform | Altair RapidMiner AI Studio |
| Dataset | 6,000 student records · 9 features |
| Award |  Consolation Prize |
| By | Garima Patel — KLE Technological University |

---

## 🎯 Problem

Schools have no data-driven early warning system for at-risk students.  
This system identifies Low productivity students **before** grades drop.

---

##  3-Part Pipeline

### Part 1 — K-Means Clustering
- k=5 · Squared Euclidean Distance · Normalized features
- Discovered 5 student personality types with zero labels

| Cluster | Personality | Productivity |
|---------|-------------|-------------|
| cluster_1 | 😵 Doomscroller | 🔴 Low |
| cluster_4 | 🌙 Night Owl | 🟡 Low–Med |
| cluster_0 | ⚖️ Balanced Student | 🟡 Medium |
| cluster_3 | 📚 Grinder | 🟢 High |
| cluster_2 | 🏆 Optimizer | 🟢 Very High |

### Part 2 — Random Forest Classifier
- 100 trees · Gini criterion · Max depth 10
- 10-fold stratified cross validation
- **Accuracy: 80.10% ± 1.54%**

### Part 3 — Recommendation Engine
- `gap = avg_next_class_value − student_value`
- Example output: *"CUT social media by 1.39 hrs/day"*

---

##  Results

| Class | Precision | Recall |
|-------|-----------|--------|
| Low | 87.68% | 86.81% |
| High | 80.04% | 70.56% |
| Medium | 71.40% | 76.36% |
| **Overall** | **80.10%** | **±1.54%** |

---

##  Files

| File | Description |
|------|-------------|
| `IITMD_GarimaPatel_ProductivityProject.rmp` | RapidMiner pipeline |
| `social_media_productivity_6000.csv` | Training dataset |
| `test_students_v2.csv` | 3 test student profiles |
| `presentation.pdf` | Project presentation |

---

## 🔧 How to Run

1. Install Altair RapidMiner AI Studio (free at altair.com)
2. Open the `.rmp` file
3. Update the CSV file path in Read CSV operator
4. Press ▶ Run

---

## Key Design Decisions

- **Data leakage prevention** — productivity_score set to ID role
- **Normalization** — min-max 0→1 before K-Means
- **Stratified sampling** — class proportions preserved in every fold
- **Gap analysis** — recommendations from real Aggregate class averages

---

## Data set used 
**Social Media Addiction vs Productivity Dataset (Kaggle)**
https://www.kaggle.com/datasets/asifxzaman/social-media-addiction-vs-productivity-dataset?res
ource=download

*Built using the AI Studio from the Altair RapidMiner Platform*  
*Garima Patel · KLE Technological University · Xpecto'26*
