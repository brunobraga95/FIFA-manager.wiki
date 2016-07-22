Machine Learning Model
===============
The Machine Learning algorithm used to predict users enrollment is called Random Forest (http://www.listendata.com/2014/11/random-forest-with-r.html). We decided to write a python script that will run every night at a specific time, train our model feeding it with customers that already were accepted or rejected (Since the Machine Learn will try to predict if a user should be accepted or rejected, it only makes sense to feed it with these kind of users). The whole process should work as follows:

1. Upload algorithm on Heroku Scheduler
2. Every time algorithm runs, save model result and log files on S3
3. When user is accessed from dashboard page (and its status is not approved neither rejected), retrieve model from s3 and run prediction.
4. Display prediction on page 

![Heroku Process](https://s3.amazonaws.com/brunobraga/herokuDiagram.png)

* **Monitor.sh**: Script that starts the whole process and call the main script, Monitor.sh keeps waiting until the other scripts successfully returns, otherwise, it will recall the whole process until it returns with a success status.

![Machine Learning Process](https://s3.amazonaws.com/brunobraga/main-script.png)

* **main.py**: Actual Machine Learning Script that will call other files to retrieve and generate customers data **(Rules results)** and based on these data, train the model and save result on a S3 Bucket. 

### Other Files

* **data.py**: This file will be called from main.py. Data.py make an API call to the back end to get the most recent 30 users. Then it checks which of these users still do not have their rules result on firebase, when it finds them, data.py generate these rules and save them on firebase. After having all users rules information, data.py will feed the model so it can be trained.  
* **requeriments.txt**: File that specify all dependencies that are needed to run script ().
* **procfile**: https://devcenter.heroku.com/articles/procfile

More information about running python scripts on heroku: https://devcenter.heroku.com/articles/python-pip

Heroku Scheduler: https://elements.heroku.com/addons/scheduler