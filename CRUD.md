## Update

### Update database

- In db, added user_id foreign key to posts table, from current_user.id 
./posts_controller.rb
- In post_params method, ```require user_id```

./posts/new.html.erb
- form.hidden_filed :user_id, value => current_user.id

### Update models 
- A post belongs to a ```:user```
- And a user has_many ```:posts```

Update other tests to create a user and include user_id: user.id in create methods

### Update TDD

Write test for 'update' in same format at 'create' test. It passes automatically.

We use ```PATCH /``` -> because we are only updating part of a post, the message

