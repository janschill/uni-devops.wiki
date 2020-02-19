# Session 03

## 1) Final refactor of ITU-MiniTwit-API

We refactored the minitwit simulator api to use ruby with the routing library roda, just like the main application. 

## 2) Continue refactoring of your ITU-MiniTwit

### a) Introduce a DB abstraction layer in your ITU-MiniTwit

In the previous session, as part of our refactor, we introduced a database abstraction layer in the form of the library Sequel. The library allows us to create classes representing the entities in the database, and allows easy interaction through these classes.
Example usage:
```ruby
Follower.where(whom_id: unfollow_user.user_id,
               who_id: user.user_id).delete

# or

User.new(email: email,
         username: username,
         password: BCrypt::Password.create(password)).save_changes
```

### b) Release and deploy your ITU-MiniTwit

## 3) Log dependencies of your ITU-MiniTwit



