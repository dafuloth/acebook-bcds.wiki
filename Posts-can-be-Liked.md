##(Feature) Posts can be 'liked'

<p>DESCRIPTION<br>
Posts and comments can be 'liked' and the number of likes is visible next to the post or comment

<p>ACCEPTANCE CRITERIA
A signed in user can:

<br>click on a 'like' emoji next to posts and comments to indicate a like, and can then click on it to remove that like.
<br>a count of likes shows next to the like emoji
<br>Users can like each post only once

<p>PROCESS

follow these instructions: https://medium.com/full-taxx/how-to-add-likes-to-posts-in-rails-e81430101bc2

```
rails g model Like post:references user:references

rails db:migrate
```

View table in postgres
```
SELECT * FROM likes; 
```
We have 2 foreign keys: post_id and user_id

```
rails g controller likes
```

## Writing the test
Write the feature test: users_can_like_posts_spec.rb
We've decided to go with a link because it's simpler. 

## Add resource
Add to config/routes.rb
```
resources :likes
```

Now we can see the routes in the routes:
```
rails routes
```
## Update main.index.html.erb
Add a link to the view
```
<%= link_to "like", new_like_path %>
```

## Run the tests
We get a failing error because we need to define the 'new' method for likes. 







