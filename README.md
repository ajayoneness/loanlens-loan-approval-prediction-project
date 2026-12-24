# LoanLens: Loan Approval Prediction System using Machine Learning and Flask

A Python machine learning project that predicts whether a loan is likely to be approved. You enter an applicant's income, loan amount, term, CIBIL score and assets, and a Random Forest model trained on a real Kaggle dataset gives the decision, how sure it is, and the reasons behind it.

![LoanLens loan approval prediction app on a laptop](https://project-api.codeaj.com/media/projects/images/loanlens-loan-approval-prediction-system-machine-learning-flask-final-y_0KM5413.webp)

**Get the full source code:** [LoanLens on CodeAj Marketplace](https://projects.codeaj.com/projects/loanlens-loan-approval-prediction-system-machine-learning-flask-final-year-project/)

> This repository is a project overview. The source code is not stored here. It's available from the listing linked above.

## What is LoanLens?

LoanLens is a loan pre-screening tool for a loan officer. It runs offline on a normal laptop with Flask, scikit-learn and SQLite. There's no paid API and no cloud service.

The interface is designed like a private bank's credit desk: an ivory page, bottle green and brass accents, and every result laid out as a printable credit memo.

## Features

- **Prediction from 11 inputs:** dependents, education, self employed, annual income, loan amount, term, CIBIL score and four asset values.
- **Approval probability:** shown on a gauge, with an approved or rejected stamp on the memo.
- **Reasons in plain words:** CIBIL score band, loan-to-income ratio, asset cover and loan term.
- **EMI estimate:** monthly instalment for the amount and term.
- **Live ratios on the form:** loan-to-income and asset cover update as you type, next to a CIBIL scale.
- **History:** every check is saved and searchable by applicant name.
- **Model dashboard:** accuracy, precision, recall, F1, ROC-AUC, cross-validation and charts for all three models.
- **Admin panel:** all predictions from all officers, all users and approval totals.
- **Two roles:** loan officer and admin, with hashed passwords.

## How the model was trained

The training lives in `train_model.ipynb`, saved with all its outputs:

```
Kaggle dataset (kagglehub)
    |
    v
EDA: class balance, CIBIL histogram, correlation heatmap
    |
    v
Clean + encode + 3 ratio features + stratified 80/20 split
    |
    v
Logistic Regression | Random Forest | XGBoost
    |
    v
Best by F1 -> model/loan_model.joblib -> Flask app
```

The dataset is the public Loan Approval Prediction Dataset on Kaggle (4,269 applications, MIT licence). On it, the Random Forest scored 1.000 F1 on the test set and 0.999 F1 in 5-fold cross-validation, and Logistic Regression scored 0.931. The CIBIL score carries about 79% of the importance, which is why tree models do so well here. Real bank data is messier.

![LoanLens project architecture](https://project-api.codeaj.com/media/projects/slider_images/loanlens-loan-approval-prediction-system-machine-learning-flask-_TpGXoSX.webp)

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python 3, Flask 3 |
| Machine learning | scikit-learn, XGBoost, pandas, NumPy, joblib |
| Training | Jupyter Notebook, Matplotlib, Seaborn, kagglehub |
| Database | SQLite |
| Frontend | Jinja2, HTML5, CSS3, Chart.js, Lucide icons |
| Auth | Werkzeug password hashing |

## Who is it for?

- BCA, MCA, BTech CSE and BSc IT students looking for an AI/ML final year project with a real dataset
- Anyone learning scikit-learn who wants to see a model behind a working web app
- Faculty teaching classification and credit risk

Basic Python is enough to follow the code.

## Get the full source code

The complete project is available on CodeAj Marketplace:

**[LoanLens: Loan Approval Prediction System using Machine Learning and Flask](https://projects.codeaj.com/projects/loanlens-loan-approval-prediction-system-machine-learning-flask-final-year-project/)**

The download has the Flask app, the executed training notebook, the trained model, demo data and a setup guide. A setup and code walkthrough is offered as a separate paid service on the same page.

## About CodeAj Marketplace

[CodeAj Marketplace](https://projects.codeaj.com/) is a Bangalore-based store for final year and major project source code in Python, Django, Flask, machine learning, Next.js and more.
