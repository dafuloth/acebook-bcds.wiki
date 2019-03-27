Travis CI is deployed from Soroush’s account
Heroku is deployed from Soroush’s account

Soroush's Heroku account is the only one that allows us to connect to the acebook remote repo, so we're using he account for both Heroku and Travis. 

We deploy our app to the Heroku by using the instructions:

<a href="https://docs.travis-ci.com/user/deployment/heroku/"> https://docs.travis-ci.com/user/deployment/heroku/ </a>

We went to the master branch. Then we ran the command below:
```
travis encrypt $(heroku auth:token) --add deploy.api_key --pro

travis login --pro
```
Log into Soroush's Travis account:

travis setup heroku --com . 

Add the following scripts to our travis.yml file:
```
deploy:
 provider: heroku
 api_key: ...
 app: acebook-bcds
 run: "rake db:migrate"
```

## After that, we used the following web page instructions to deploy on Heroku:

< a href = "https://devcenter.heroku.com/articles/git"> https://devcenter.heroku.com/articles/git </a>
```
heroku create
heroku apps:rename acebook-bcds
git push heroku master   (this command might not be needed)
```
In Heroku account, go to the “Deploy” section of your app select “GitHub” as your deployment method, connect to your github repo and in the “Automatic deploys” section select the production branch master and check the “Wait for CI to pass before deploy” checkbox.

Wait 5 minutes.
Here is the URL for the remotely hosted app. Visit this: https://acebook-bcds.herokuapp.com