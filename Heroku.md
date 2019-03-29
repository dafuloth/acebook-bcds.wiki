URL to access our app from remote server: 
```bash
https://acebook-bcds.herokuapp.com/
```
Travis CI is deployed from Soroush’s account. Heroku is also deployed from Soroush’s account.

Soroush's Heroku account is the only one that allows us to connect to the acebook remote repo, so we're using this account for both Heroku and Travis. 

We deploy our app to the Heroku by using the instructions:

https://docs.travis-ci.com/user/deployment/heroku/"> https://docs.travis-ci.com/user/deployment/heroku/

On master branch, run the commands:
```
travis encrypt $(heroku auth:token) --add deploy.api_key --pro

travis login --pro
```
Log into Soroush's Travis account:

``
travis setup heroku --com
``
The following scripts are added to our travis.yml file:
```
deploy:
 provider: heroku
 api_key: ...
 app: acebook-bcds
 run: "rake db:migrate"
```

We used the following web page instructions to deploy on Heroku:

https://devcenter.heroku.com/articles/git"> https://devcenter.heroku.com/articles/git
```
heroku create
heroku apps:rename acebook-bcds
git push heroku master   (this command might not be needed)
```
In Heroku account, go to the “Deploy” section of your app select “GitHub” as your deployment method, connect to your github repo and in the “Automatic deploys” section select the production branch master and check the “Wait for CI to pass before deploy” checkbox.

Wait 5 minutes.
Here is the URL for the remotely hosted app. Visit this: https://acebook-bcds.herokuapp.com

## If app deploys successfully to Heroku but doesn't run correctly
e.g. Clicking sign in, or sign up, doesn't work
Try running:
```bash
$ heroku login

# Log in to Heroku via the browser

heroku run rake db:migrate

```

## Adding collaborators to Heroku:

In command line:
``` 
heroku access:add <email>
```
