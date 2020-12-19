Various Features were developed in the previous section and we have a variety of ways of trying to determine their efficacy for model training. We will go through a few of them :- 

- Difference with mean of response plots
- Plotting Response with predictor to see relationship
- Correlation Matrix of all the predictors
- Brute Force variable Combination plots

### Difference with mean plots:- 
 Obtained by binning predictor values for a particular response. Supposed to show the distribution of the response over the various binning values.

Some of the plots
![newplot (5)](https://user-images.githubusercontent.com/55112763/102700307-4cf8a280-4272-11eb-8824-767bae981988.png)
![newplot (6)](https://user-images.githubusercontent.com/55112763/102700345-9517c500-4272-11eb-9014-37a0d5e0e065.png)

##Response predictor relationships:
 Response vs Predictor relationship plotted based on the type of response and the type of the predictor. Usually signifies any specific kind of relationship or pattern between the two.

One clear example of that is seen here with the feature HT_streak and the response. When the streak is between 0 and -5 the home team generally loses, and when the streak is between 0 and 5 the home team generally wins. These are the kind of relationships that are made clear using these plots.
![newplot (3)](https://user-images.githubusercontent.com/55112763/102700387-e922a980-4272-11eb-9ea2-e9e73f81da2e.png)

Unfortunately in this case, none of the other relationships stand out or are indicative of any underlying relationship.

##Correlation Matrix
 These are to see which of the predictors are highly correlated so that they can be removed before the training begins.

![newplot](https://user-images.githubusercontent.com/55112763/102700458-81209300-4273-11eb-9453-b6ba99496911.png)

