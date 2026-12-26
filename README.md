# Identifying Outlier Reviewers on TripAdvisor

## Problem statement
Find unusual reviewers among 980 users from their average ratings for museums, parks, restaurants and nightlife. Ratings are standardised, then Isolation Forest and DBSCAN are applied without labels and compared, with PCA (57.7% of variance) for visualisation.

## Summary of findings
- Most users rate low: median ratings are 1.5 to 2.3.
- Isolation Forest (contamination 0.01) flags 10 users. This count follows from the setting.
- DBSCAN (eps 1.0, min_samples 8) flags 60 users as noise; the count depends on these values.
- All 10 Isolation Forest users are also DBSCAN noise (Jaccard 0.167). Review these first.
- Nightlife separates them most: the 10 average 3.32, against 1.51 for other users.
- Of those 10, 7 show high variation across categories, 2 rate generously and 1 has another mix. None is a uniformly low rater.

## Business recommendations
- Priority review: the 10 users flagged by both models.
- Watch list: the other 50 DBSCAN users.
- Do not block accounts on these flags alone. An unusual rating pattern may be a genuine niche taste.
- Add review counts, timestamps, review text and venue data to test for spam.
- Record moderator decisions, to build labels for measuring precision later.

## Limitations
There are no true labels, so accuracy and precision cannot be measured. The data holds only user averages.

## How to run
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    jupyter notebook

Keep `tripadvisor_reviews.csv` beside `01_Isolation_Forest.ipynb` and `02_DBSCAN.ipynb`.
