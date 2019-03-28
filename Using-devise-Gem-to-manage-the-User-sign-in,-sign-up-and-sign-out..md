## The devise Gem

The devise gem is used to handle the issues related to users such as sign-up, sign-in and sign-out.

In order to use the devise gem, we make the following steps:

1. Adding the devise gem to our Gemfile.

gem 'devise'

2. running the bundle install in our terminal.

3. Running the generator inside the command line by the following command:

$ rails generate devise:install

4. Putting the following text in the file which address is "config/environments/development.rb" . 

config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }

5. Making the user model by running the following command in the terminal:

$ rails generate devise User

6. Creating the user table by the following command in terminal:

rails db:migrate






