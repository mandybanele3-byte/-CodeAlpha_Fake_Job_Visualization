# Fake Job Advertisement Visualization Dashboard

This project was completed for **Task 3: Data Visualization** during the CodeAlpha Data Analytics Internship.

## Project Purpose

This project transforms fake-job advertisement data into clear and engaging visualisations. The dashboard highlights patterns that may help job seekers, recruitment platforms and cybersecurity-awareness organisations recognise suspicious job opportunities.

## Dashboard Preview

![Fake Job Advertisement Dashboard](fake_job_dashboard.png)

## Dataset

The project uses the Employment Scam Aegean Dataset, containing 17,880 job advertisements.

Dataset source: [Real or Fake Job Posting Prediction – Kaggle](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)

The dataset is not included because of its size. Download `fake_job_postings.csv` from Kaggle and place it in the same folder as the notebook.

## Dashboard Visualisations

The dashboard presents:

1. Legitimate versus fraudulent advertisements
2. Fraud rate by company-logo availability
3. Fraud rate by company-profile availability
4. Fraud rate by remote-work status
5. Fraud rate by employment type
6. Countries with the most fraudulent advertisements

## Key Insights

- Fraudulent advertisements represented approximately 4.9% of the cleaned dataset.
- Advertisements without company logos had a higher fraud rate.
- Missing company profiles were strongly associated with fraud.
- Remote advertisements had a higher fraud rate than non-remote advertisements.
- Part-time advertisements showed the highest employment-type fraud rate.
- The United States contained the largest number of fraudulent advertisements, but it also contributed most of the records.

## Recommendations

Job seekers should:

- Research employers through official websites.
- Verify vacancies through official careers pages.
- Check recruiter email addresses and contact details.
- Treat missing employer information as a warning sign.
- Never pay registration or processing fees.
- Never share passwords or one-time passwords.
- Consider multiple warning indicators instead of relying on one feature.
- Use scam-awareness tools such as SentinelX when examining suspicious opportunities.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Visual Studio Code

## Repository Files

- `fake_job_visualization.ipynb` – visualisation source code
- `fake_job_dashboard.png` – completed dashboard
- `requirements.txt` – required Python packages
- `README.md` – project documentation

## Installation

Install the required packages:

`pip install -r requirements.txt`

Download `fake_job_postings.csv`, place it in the project folder and run:

`fake_job_visualization.ipynb`

## Limitations

- The dataset is highly imbalanced.
- Some categories contain small samples.
- Visual patterns show associations rather than causation.
- Missing information does not automatically prove fraud.

## Conclusion

This project demonstrates how data visualisation can transform analytical findings into an understandable story. Missing employer information, absent logos, remote-work claims and unclear employment details may act as warning indicators, but no single feature conclusively proves fraud.

## Author

**Banele Mandy Ndiweni**

CodeAlpha Data Analytics Intern  
AI and cybersecurity learner  
Developer of SentinelX
