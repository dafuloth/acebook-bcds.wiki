# UPDATE

## Update database

- In db, added user_id foreign key to posts table, from current_user.id 
- ```require user_id``` in post_params method in posts_controller.rb

## Update the front end
- Create a hidden field for :user_id with the value current_user.id in posts/new.html.erb

## Update models 
- A post belongs to a ```:user```
- And a user has_many ```:posts```

## Feature TDD: Update (Edit/Patch) and Delete
- Update other tests to create a user and include user_id: user.id in create methods
- Write feature test for 'update'. 
- Write unit test for 'update' in same format at 'create' test. It passes automatically.

### 'PATCH /'

- We use `PATCH /` because we are only updating part of a post, the message

- in `views/main/index.html.erb`, add an update method. `link_to "Update", edit_post_path(path)`. This passes the post to the `edit_post_path`
- after `posts_controller.rb` need to make an edit view
- make a new file in posts `edit.html.erb` and create a form (similar to new post)

### Delete

In order to be able to do the deleting process for the different posts, we should make the following steps:

1. We write the test in the file `spec/features/delete_post_spec.rb`

2. Then we define a method called destroy on the post
