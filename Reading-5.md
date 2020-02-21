## Heroku Deployment

* On mac you run brew install heroku/brew/heroku to set up your heroku environment.
* You then need to connect your heroku to a github repository. 
* You then create an app on heroku and prepare to deploy it.
* To ensure your app is running you can input command heroku *ps:scale web=1*
* heroku logs --tail is the command to view your heroku logs, especially helpful when looking for errors.