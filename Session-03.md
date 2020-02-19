# Session 03

## 1) Final refactor of ITU-MiniTwit-API

We refactored the minitwit simulator api to use ruby with the routing library Roda, just like the main application. The API allows an ongoing simulator to run requests against our backend in order to ensure continued functionality. The API also uses the Sequel database abstraction layer which makes it possible to reuse the model classes defined in the refactor of the application. 
The choice of using Roda seemed natural as the main application uses it as well. This allows us to run the application and the API without introducing more dependencies into the project. Also, it makes sense when you consider the overhead of making sure all developers are familiar with potentially newly introduced frameworks.

## 2) Continue refactoring of your ITU-MiniTwit

### a) Introduce a DB abstraction layer in your ITU-MiniTwit

In the previous session, as part of our refactor, we introduced a database abstraction layer in the form of the library Sequel. The library allows us to create classes representing the entities in the database, and allows easy interaction through these model classes. All of these model classes are placed in the /models folder.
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
A dependency graph of the minitwit application is maintained in the `release-xx/graphviz.txt` file (release-03 and onwards). The contents of the file can be used as input for the Graphviz tool (online version available at: [http://www.webgraphviz.com/](http://www.webgraphviz.com/)) 
