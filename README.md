# Fairness & Bias in AI Loan Approvals : Mitigating Bias and Demonstrating Compliance with EU Requirements Using Fairness-Aware Machine Learning

MBA thesis, Oulu University of Applied Sciences (OAMK), 2026
Author: Urvi Prajapati

## About
This project shows how a bank can find and reduce bias in AI credit decisions
and show compliance with the EU AI Act, using a nine-step procedure.

## What I did
- Dataset: German Credit Dataset (1 000 applicants), sex as protected attribute
- Models: Neural network, Logistic Regression, Random Forest, XGBoost
- Fairness metrics: DPD, DIR, EOD (Fairlearn)
- Bias mitigation: reweighing, class weighting, threshold optimiser
- Automatic compliance reports: model documentation, bias assessment, trade-off summary

## Key results
- Removing sex did not remove bias: two models approved women about 8 points less often
- Threshold optimiser: approval almost equal (76.7 % women, 76.4 % men) with the same accuracy
- Class weighting made the gap worse, so every method must be tested

## Tools
Python, pandas, scikit-learn, TensorFlow/Keras, XGBoost, Fairlearn, Jupyter

## Full thesis
(https://www.theseus.fi/items/e5d7ad5a-4a7f-4306-ab47-f2304180f180)
