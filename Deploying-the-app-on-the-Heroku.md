We are trying to deploy our app to the Heroku by using the instructions from the following page:
<a href="https://docs.travis-ci.com/user/deployment/heroku/"> https://docs.travis-ci.com/user/deployment/heroku/ </a>

We went to the branch. Then we ran the command below:
travis encrypt $(heroku auth:token) --add deploy.api_key --pro

travis login --pro

Then we logged into soroush's account:

Then we ran the command travis setup heroku --com . 

Then we adde the following scripts to our travis.ylm file:

deploy:
 provider: heroku
 api_key: ...
 app: acebook-bcds
 run: "rake db:migrate"


## After that, we used the following web page instructions to deploy on Heroku:

< a href = "https://devcenter.heroku.com/articles/git"> https://devcenter.heroku.com/articles/git </a>
