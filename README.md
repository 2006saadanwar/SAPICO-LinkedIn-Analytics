# SAPICO LinkedIn Analytics — ML Project

An end-to-end data analysis and machine learning project built on LinkedIn content analytics data exported from SAPICO's company page. The project explores daily performance metrics and individual post data to uncover insights and build predictive models.

---

## Dataset

LinkedIn Analytics Export containing two tabs:
- **Metrics** — 365 days of daily impressions, clicks, reactions, comments, reposts, and engagement rate
- **All Posts** — 243 individual posts with content type, author, campaign info, and performance stats

> Note: The raw data file is not included in this repository as it contains company data.

---

## Project Goals

- Explore and visualize LinkedIn performance trends
- Engineer meaningful features from raw data
- Build ML models to predict engagement and classify post performance

---

## Key Findings

- Static posts outperformed Video posts in average engagement rate despite video being commonly favored on LinkedIn
- Content type is a stronger predictor of post performance than the day of the week it was posted
- The best and worst performing days showed clear patterns useful for scheduling future content

---

## Models Built

| Model | Task | Score |
|-------|------|-------|
| Random Forest Regressor | Predict daily engagement rate | R2 = 0.892 |
| Decision Tree Classifier | Classify posts as high or low performers | Accuracy = 87.8% |

---

## Tools and Libraries

- Pandas — data loading and cleaning
- NumPy — feature engineering and rolling averages
- Matplotlib — data visualization
- Scikit-learn — machine learning models and evaluation

---

## How to Run

1. Clone this repository
```bash
git clone https://github.com/YOUR_USERNAME/SAPICO_ML.git
cd SAPICO_ML
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib scikit-learn xlrd
```

3. Add your LinkedIn analytics export to the folder and rename it to:
```
saudipak_content_1782286823068.xls
```

4. Open the notebook
```bash
jupyter notebook SAPICO_ML.ipynb
```
Or open it directly in Google Colab or VS Code.

---

## Folder Structure

```
SAPICO_ML/
│
├── SAPICO_ML.ipynb       # Main project notebook
└── README.md             # Project documentation
```
