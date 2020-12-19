Once the project has been run, it will be deployed on two local docker containers which will containerize the entire project. One container will contain the mariadb database and the other container will run all the commands, sql scripts and python scripts to get the required output. 

The output will then be mounted onto a result volume, which will house all the plots and html files that will be generated as a byproduct of the project. 

To reproduce, ensure all the project files are present along with the baseball.sql file on a local directory. Then use the terminal to access that directory and use the command `docker-compose up` to build out the containers and get the results mounted to the result volume.

## Conclusion: 
- Need better features, more pitching stats than what were used.
- Need to drop a few batting features due to the large correlations between some of the features. 
- Could do better imputations with missing data. 
- Need to reduce dimensions to allow more than one interval to be used for the Rolling Averages.
- Could try cross validation with the models to maybe improve performance and get more consistent results.