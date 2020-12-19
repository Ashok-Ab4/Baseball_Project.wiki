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
| RF | 0.523438	| 0.519479 | 0.519159 |	0.518471 | 0.519159 |
| SVM | 0.530692 | 0.265346 | 0.500000 |0.346701 | 0.500000 |
|ADABoost| 0.530692 | 0.519421 | 0.512928 | 0.476827 | 0.512928 |
|Logistic Regression | 0.529018 | 0.264952 | 0.498423 | 0.345985 | 0.498423 |

![newplot (7)](https://user-images.githubusercontent.com/55112763/102700800-9a770e80-4276-11eb-989a-980a3c7349fc.png)

Not good signs as the accuracy and the ROC curves show. Lot of potential for improvement on this particular iteration of the project. 

We will discuss conclusions and areas of improvement in the final section.

[Next: Conclusion](https://github.com/Ashok-Ab4/BDA696MLENG/wiki/Conclusion-and-Scope)