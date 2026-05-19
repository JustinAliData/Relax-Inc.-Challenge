# Relax Inc. — User Adoption Analysis
**Justin Ali** | justin.ali.data@gmail.com

A data science take-home challenge identifying the factors that predict whether a new user becomes "adopted" — defined as logging in on 3 or more separate days within any 7-day window.

---

## Project Overview

| Step | Topic | Methods |
|------|-------|---------|
| 1 | Adoption labeling | Rolling 7-day window logic applied to 207,917 login events |
| 2 | Exploratory Analysis | Adoption rates by creation source, org size, and account age |
| 3 | Predictive Modeling | Random Forest classifier with 5-fold cross-validated ROC-AUC |

---

## Key Results

**Overall adoption rate: 13.4%** (1,602 of 12,000 users)

**Top predictors (by Random Forest feature importance):**

- **Account Age** (importance: 0.50) — the dominant predictor by a wide margin. Adoption jumps from 7.2% for the newest users (Q1) to 15–16% for accounts older than ~4 months. The biggest gap is between Q1 and Q2; after that, rates plateau.
- **Organization Size** (importance: 0.28) — medium orgs (6–20 users) have the highest adoption rate at 16.5%; large orgs (100+ users) drop to 7.9%, likely due to bulk-added passive accounts.
- **Account Creation Source** — Google Auth (16.8%) and Guest Invite (16.6%) users adopt at roughly 2× the rate of Personal Projects users (7.8%), who tend to join passively to view content.
- **Marketing emails** — mailing list opt-in and drip enrollment show near-zero correlation with adoption and carry negligible feature importance.

**Model performance:** 5-fold CV ROC-AUC: **0.6508 ± 0.0128**

---

## Repository Structure

```
├── relax_challenge_solution.ipynb   # Full analysis notebook
├── takehome_users.csv               # User account data (12,000 users)
└── takehome_user_engagement.csv     # Login event data (207,917 rows)
```

## Setup & Usage

**Requirements**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

**Run the notebook**
```bash
jupyter notebook relax_challenge_solution.ipynb
```
Then run all cells (Kernel → Restart & Run All). All figures are saved as `.png` files in the working directory.

---

## Tools & Libraries

`Python` · `pandas` · `NumPy` · `scikit-learn` · `Matplotlib` · `Seaborn`
