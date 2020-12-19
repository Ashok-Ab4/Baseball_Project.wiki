About 40 features were generated using the [Baseball Statistics](https://en.wikipedia.org/wiki/Baseball_statistics) page. Most of them will be listed below. 

All of these calculations were based off of the Rolling Average Tables. The Rolling Average table is essentially the team_batting_counts table joined to itself and all the information aggregated for a 200 day interval before that particular game happened. Also made a 100 and 50 day table, but couldn't include it in the final train dataset because of excessive null values.

| Feature       | Meaning       |              
| ------------- | ------------- | 
| Rolling Batting Average  | Ratio of Hits to at Bats  |              
| [Pythagorean Expectation](https://en.wikipedia.org/wiki/Pythagorean_expectation)   | Estimate of the percentage of wins a team should have had based on runs scored and allowed  |    
| [Batting average on balls in play](https://en.wikipedia.org/wiki/Batting_average_on_balls_in_play) | measures how many of a batter’s balls in play go for hits, or how many balls in play against a pitcher go for hits, excluding home runs. |
| [Total Bases](https://en.wikipedia.org/wiki/Total_bases)| measures the total number of bases a batter has achieved with hits. |
| [Extra Base Hits](https://en.wikipedia.org/wiki/Extra_base_hit)| Hits where batters are able to go past 1st base without benefit of a fielding error | 
| [Total Average](https://en.wikipedia.org/wiki/Total_average) | total average is calculated by summing the accumulated bases and dividing by the number of outs the player makes |
| [Slugging Percentage](https://en.wikipedia.org/wiki/Slugging_average) | measure of the productivity of a hitter.  |
| [On Base Percentage](https://en.wikipedia.org/wiki/On-base_percentage) |  measures how frequently a batter reaches base. |
| [On Base Plus Slugging](https://en.wikipedia.org/wiki/On-base_plus_slugging) | sum of a player's on-base percentage and slugging percentage |
| ground ball to fly ratio | ground balls allowed divided by fly balls allowed |          
| [Plate Appearance per strikeout](https://en.wikipedia.org/wiki/Plate_appearances_per_strikeout) | represents a ratio of the number of times a batter strikes out to their plate appearance |
| [Walk to Strikeout Ratio](https://en.wikipedia.org/wiki/Walk-to-strikeout_ratio) | number of strikeouts divided by number of base on balls |
| [Gross Production Average](https://en.wikipedia.org/wiki/Gross_Production_Average) | 1.8 times on-base percentage plus slugging percentage, divided by four |
| At Bats per Home Run | at bats divided by home runs |
| [Times On Bases](https://en.wikipedia.org/wiki/Times_on_base) | times reaching base as a result of hits, walks, and hit-by-pitches |
| [Stolen Base percentage](https://en.wikipedia.org/wiki/Stolen_base_percentage) | the percentage of bases stolen successfully |
| Home and Away Streak | The home and away teams streaks coming into the game |

Each of these stats were calculated for both the home and away teams, bringing the number of predictors up to 40. 

Since an ML classification model would do little to derive the relationship between the home and away variables, it was decided to only consider the difference and ratio between the home and away variables. 

These features were then all put together in the final output table, before it was exported to python for the feature analyses.

[Next: Feature Analysis](https://github.com/Ashok-Ab4/BDA696MLENG/wiki/Baseball:-Feature-Analysis)
