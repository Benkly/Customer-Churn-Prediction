# Swan Teleco: Customer Churn Analysis and Predictive Modelling

A data science project for **Swan Consulting** that analyses customer churn for a California-based telecommunications provider. The project delivers exploratory analysis, customer segmentation, and a predictive churn model to support a targeted retention campaign.

## Business Context

Approximately 27% of Swan Teleco's customer base is churning. This project addresses four deliverables from the retention brief:

1. **Demographics of churners** - who churns, what products they hold, and why they leave.
2. **Factors that promote retention** - what keeps customers, and which sign-up add-on a $2.50 employee incentive should target.
3. **Top-500 mailer list** - the 500 highest-risk active customers for a direct-mail retention campaign.
4. **Churn risk scores** - a probability score and risk band (Low / Medium / High) for every remaining customer.

## Key Findings

- Churners are typically on **month-to-month contracts**, using **fibre optic** internet, paying via **electronic check**, with **short tenure** and **no protective add-ons** (online security, tech support).
- The top churn drivers are **competitors** and **service/support issues** rather than raw price.
- **Online security** is recommended for the $2.50 sign-up incentive (reduces churn from ~42% to ~15%).
- A tuned **Random Forest** model achieves **ROC-AUC ~0.85** on held-out data.

## Project Structure

```
swan/
├── eda-and-clustering.ipynb   # Full analysis notebook (EDA, clustering, modelling)
├── swan_data.csv              # Source dataset (7,043 customers, 31 features)
├── requirements.txt           # Python dependencies
├── outputs/
│   ├── churn_risk_scores.csv  # Risk score for every remaining customer (deliverable 4)
│   ├── top_500_at_risk.csv    # Top 500 at-risk customers for mailer (deliverable 3)
│   └── SwanTeleco_Info_Deck.pptx  # Informational slide deck with recommendations
└── README.md
```

## Methodology

The notebook follows five stages:

1. **Data loading, cleaning and validation** - fixes whitespace in `Total Charges`, validates rows against a Pydantic schema.
2. **Exploratory data analysis** - examines product holdings, churn reasons, and retention factors.
3. **Customer segmentation (K-Means)** - clusters churned (k=3) and retained (k=4) customers separately to identify archetypes.
4. **Predictive modelling** - trains a Random Forest classifier to score individual churn probability.
5. **Output generation** - produces the top-500 mailer list and full risk-score file.

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook or JupyterLab

### Installation

```bash
pip install -r requirements.txt
```

### Dependencies

- pandas
- matplotlib
- seaborn
- scikit-learn
- pydantic

### Running the Analysis

```bash
jupyter notebook eda-and-clustering.ipynb
```

Run all cells sequentially. The notebook writes output files to the `outputs/` directory.

## Dataset

The source file `swan_data.csv` contains 7,043 customer records with 31 columns covering:

- **Demographics** - gender, senior citizen status, partner, dependents
- **Location** - city, state, zip code, lat/long (California)
- **Services** - phone, internet (DSL/fibre), add-ons (security, backup, device protection, tech support, streaming)
- **Account** - tenure, contract type, billing method, payment method, monthly/total charges
- **Churn** - label, value, and self-reported reason (for churned customers only)

## Outputs

| File | Description |
|------|-------------|
| `outputs/churn_risk_scores.csv` | Churn probability, 0-100 risk score, and Low/Medium/High band for every active customer |
| `outputs/top_500_at_risk.csv` | The 500 highest-risk customers selected for the retention mailer |
| `outputs/SwanTeleco_Info_Deck.pptx` | Presentation summarising findings and recommendations |
