After the feature engineering was done, we moved on to the model building.

The preprocessing of the data was quite simple, All the numeric data was normalized before being subjected to a train test split and fit onto the classifier. The classifier was then tested on the test data and the various evaluation metrics were extracted for the models.

Here it was found that the home and away team streaks were Nostradamus variables and skewed the accuracy to unrealistic numbers, so they were dropped from the final table.

The models trained were: 
- Random Forest
- SVM
- ADABoost
- Logistic Regression

After fitting the model, these were the performance metrics for the said models:

| Model | Accuracy | Precision | Recall | F-Score | AUC |
| ------ | ------- | --------- | -------- | ------ | ---- |