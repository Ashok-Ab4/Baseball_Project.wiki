This page involves the processes taken to clean up the data, given that the database was voluminous and had plenty of minor errors scattered around.

Lets first get a feel for the major tables in the database that were used for feature engineering:
 
- game: contains basic information about the game, like game_id, date the game took place, type of game(regular season/playoffs)

- team_batter_counts: includes batting statistics aggregated for an entire team for each game. Has information like home team id, away team id, final score, batting stats (hits, at bats, strikeouts, stolen bases, etc). Major avenue for feature engineering.

- boxscore: has information about game_id and the score as well as weather(wind, temperature).

- inning: The root of the database. Contains play by play information for every play and every game in the database.

### Cleaning: 
A major conversion/ change made to the dataset was changing the stolen base and caught stealing stats on the team batting counts table, which was subsequently used in a lot of feature calculations.

Due to errors generated while extracting data from the inning table into the team batting counts table, the columns caughtstealing2b, caughtstealing3b, caughtstealinghome, stolen2b, stolen3b, stolenhome had no values in them at all. They were essentially 0

That was corrected with a query that pulled out the actual values for the said columns into a separate table called fixed_stealing, which was then used to update the existing values in the team batting counts table to generate a new table called team batting counts fixed which contained correct and upto date calculations of the base stealing statistics. The same issue exists in the team pitching counts as well. 

There is also missing data in the Alternate positions column in the positions table, and a lot of other columns like this in a few other tables.

Most of the feature engineering was done on the Rolling Average Tables created on the team batting counts table, which contained team-based statistics for each team on each game day aggregated over a 200-day period preceding the current game.

From here the data was prepared to be combed through for features.

[Next: Feature Engineering](https://github.com/Ashok-Ab4/BDA696MLENG/wiki/Baseball:-Feature-Engineering)