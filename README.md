# Resume Callback Analysis

This project explores employer callbacks using a historical field-experiment dataset. The focus is on statistical analysis, classification performance, decision thresholds and differences in model behaviour across demographic groups.

Completed as part of a university-supervised internship at Guru Nanak Dev University, this project follows the earlier [Online Job Portal prototype](https://github.com/harshsandhu03/online-job-portal), which used synthetic data.

[Open the analysis notebook](Resume_Callback_Analysis_Final.ipynb) · [View the dataset](resume.csv)

## Dataset

The OpenIntro dataset contains 4,870 experimental résumés submitted to job advertisements in Boston and Chicago, of which 392 received an employer callback (8.05%). The experimental race and gender labels represent signals conveyed by the names assigned to the fictitious applicants.

[OpenIntro CSV](https://www.openintro.org/data/csv/resume.csv) · [Data dictionary and study source](https://openintrostat.github.io/openintro/reference/resume.html)

## Methodology

- Data cleaning, validation and exploratory analysis of callback rates.
- Advertisement-level and matched-résumé comparisons.
- Grouped train/test splitting by job advertisement to keep applications to the same advertisement out of both sets.
- Classification using logistic regression, random forest, decision tree and AdaBoost.
- Threshold comparisons and training-set cross-validation to examine precision–recall trade-offs.
- Subgroup evaluation by race, gender and their intersections, with demographic labels excluded from model inputs.

## Selected findings

| Observation | Result |
| --- | --- |
| Overall callback rate | 8.05% |
| Callback rate for White-associated names | 9.65% |
| Callback rate for Black-associated names | 6.45% |
| Job advertisements with more callbacks to White-associated names | 111 |
| Job advertisements with more callbacks to Black-associated names | 46 |

The classification task is highly imbalanced. On the held-out advertisements, always predicting no callback achieved 92.0% accuracy while identifying none of the callbacks. Random forest attained 88.7% accuracy but identified only 9 of the 78 callbacks.

For logistic regression, changing the threshold from 0.500 to the training-selected value of 0.528 increased test precision from 8.9% to 9.2% and reduced recall from 41.0% to 35.9%. These results illustrate why accuracy alone is insufficient, and why threshold selection and subgroup error rates matter.

## Run the analysis

Clone or download this repository and keep the notebook and CSV in the same directory.

```sh
python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn
python -m jupyterlab Resume_Callback_Analysis_Final.ipynb
```

Run all cells in order. The notebook uses the local `resume.csv` if present; otherwise, it downloads the public OpenIntro CSV. Saved results were produced with Python 3.12, pandas 2.2.3, NumPy 2.3.5, seaborn 0.13.2 and scikit-learn 1.8.0. Results may vary with library versions.

## Limitations

The data capture historical employer responses in two cities, not applicant merit or subsequent job performance. The subgroup results rely on one held-out split, and some groups have few positive observations; their error-rate estimates are consequently uncertain. Further work could quantify uncertainty by resampling whole advertisements and comparing results across grouped splits.

This is an academic analysis, not a recruitment decision system.

## Author

Harshwardhan Singh — Computational Statistics and Data Analytics, Guru Nanak Dev University, India.

## Reference

Bertrand, M., and Mullainathan, S. (2004). *Are Emily and Greg More Employable than Lakisha and Jamal? A Field Experiment on Labor Market Discrimination.* American Economic Review, 94(4), 991–1013. [DOI](https://doi.org/10.1257/0002828042002561)
