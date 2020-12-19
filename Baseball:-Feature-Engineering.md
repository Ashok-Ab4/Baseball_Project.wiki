About 40 features were generated using the [Baseball Statistics](https://en.wikipedia.org/wiki/Baseball_statistics) page. Most of them will be listed below. 

All of these calculations were based off of the Rolling Average Tables. The Rolling Average table is essentially the team_batting_counts table joined to itself and all the information aggregated for a 200 day interval before that particular game happened. Also made a 100 and 50 day table, but couldn't include it in the final train dataset because of excessive null values.

| Feature       | Meaning       |              
| ------------- | ------------- | 
| Rolling Batting Average  | Ratio of Hits to at Bats  |              
| [Pythagorean Expectation](https://en.wikipedia.org/wiki/Pythagorean_expectation)   | Estimate of the percentage of wins a team should have had based on runs scored and allowed  |    
| Batting average on balls in play |  |
| Total Bases|  |
| Extra Base Hits|  | 
| Total Average |  |
| Slugging Percentage |  |
| On Base Percentage |  |
| On Base Plus Slugging |  |
| Plate Appearance per strikeout |  |
| Walk to Strikeout Ratio |  |
| Gross Production Average |  |
| At Bats per Home Run |  |
| Times On Bases |  |
| Stolen Base percentage |  |
| Home and Away Streak |  |
| ground ball to fly ratio |  |          