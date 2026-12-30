# Customer Lifetime Value (CLV) Prediction System

Predicts the **lifetime value** of an insurance customer, meaning the total revenue the business can expect from that customer over the relationship. CLV predictions help decide where to focus marketing, retention and service effort.

## What's inside

- `Customer.ipynb`: the full notebook, covering data cleaning, feature engineering and model training.
- `code.py`: the same pipeline as a script, ending with an interactive prompt that predicts CLV for a new customer.
- `insurance-ltv-decrease.csv`: the insurance customer dataset.

## How it works

- Encodes the categorical fields: gender, area, qualification, number of policies and policy type.
- Splits the income bands into numeric lower and upper bounds.
- Trains a **Linear Regression** model on demographic, claim and policy features, and reports R² on a held-out split.

## Tech stack

Python · pandas · scikit-learn · Jupyter

## Getting started

```bash
pip install -r requirements.txt
python code.py
```
