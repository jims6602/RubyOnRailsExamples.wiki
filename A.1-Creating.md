## Changing to Repository Location

```   
cd /c/RudyOnRailsExamples
```  

## Creating New Application called simpleblog
```   
rails new simpleblog
```   
## The files created by **new** command  

``` 
Gemfile  
Gemfile.lock   
README.md  
Rakefile  
app   
bin   
config  
config.ru   
db  
lib   
log  
package.json  
public   
test   
tmp      
vendor   
```   

## Important Files  
* simpleblog is the Project Folder that you create.

``` C:\RudyOnRailsExamples\simpleblog ``` 

* application.html.erb as a default for rendering any page which rended in the yield tag. You put all you stylesheet link tags and javascript include tags you want include in your project in this file.   

``` \app\views\layouts\application.html.erb ```

* routes.rb list all of your URL routes, in the same order that they appear in the file. 

``` \config\routes.rb ```    

## Building Project
You might have to go into the Gemfile and change the following line of code by removing the s from https to http

```  
source 'https://rubygems.org'   
```  

## Change the Project Folder  

```    
/c/RudyOnRailsExamples/simpleblog    
```  
 
## Building the Project  

```    
bundle install  
```    

## Generate a controller   
```   
rails generate controller <controller-name>
```   
```  
rails generate controller Posts

create  app/controllers/posts_controller.rb
invoke  erb
create    app/views/posts
invoke  test_unit
create    test/controllers/posts_controller_test.rb
invoke  helper
create    app/helpers/posts_helper.rb
invoke    test_unit
invoke  assets
invoke    coffee
create      app/assets/javascripts/posts.coffee  
invoke    scss   
create      app/assets/stylesheets/posts.scss  
```   
## Look at all of your routes (Only posts table)   

```   
rake routes

Prefix    Verb        URI Pattern                    Controller#Action
root      GET         /                               posts#index
about     GET         /about(.:format)                pages#about
posts     GET         /posts(.:format)                posts#index
          POST        /posts(.:format)                posts#create
new_post  GET         /posts/new(.:format)            posts#new
edit_post GET         /posts/:id/edit(.:format)       posts#edit
post      GET         /posts/:id(.:format)            posts#show
          PATCH       /posts/:id(.:format)            posts#update
          PUT         /posts/:id(.:format)            posts#update
          DELETE      /posts/:id(.:format)            posts#destroy
```    

## Generating Post Model

```  
rails g model Post title:string body:text

invoke    active_record
create    db/migrate/20181022222300_create_posts.rb
create    app/models/post.rb
invoke    test_unit
create    test/models/post_test.rb
create    test/fixtures/posts.yml
``` 

## Building **posts** table in SQL Lite Database   

In the step about in create db/migrate/20181022222300_create_posts.rb

``` 
rake db:migrate

== 20181022222300 CreatePosts: migrating ======================================
-- create_table(:posts)
-> 0.0061s
== 20181022222300 CreatePosts: migrated (0.0062s) =============================
```  

## Building **Comment** Model   

```    
$ rails g model Comment username:string body:text post:references
      invoke  active_record
      create    db/migrate/20181028000740_create_comments.rb
      create    app/models/comment.rb
      invoke    test_unit
      create      test/models/comment_test.rb
      create      test/fixtures/comments.yml
```   
## Building **comment** table in SQL Lite Database  

```    
$ rake db:migrate
== 20181028000740 CreateComments: migrating ===================================
-- create_table(:comments)
   -> 0.0200s
== 20181028000740 CreateComments: migrated (0.0232s) ==========================
```     

## Look at all of your routes (For posts and comments tables)     

``` 
$ rake routes

           Prefix Verb   URI Pattern                                 Controller#Action
             home GET    /                                           posts#index
            about GET    /about(.:format)                            pages#about
    post_comments GET    /posts/:post_id/comments(.:format)          comments#index
                  POST   /posts/:post_id/comments(.:format)          comments#create
 new_post_comment GET    /posts/:post_id/comments/new(.:format)      comments#new
edit_post_comment GET    /posts/:post_id/comments/:id/edit(.:format) comments#edit
     post_comment GET    /posts/:post_id/comments/:id(.:format)      comments#show
                  PATCH  /posts/:post_id/comments/:id(.:format)      comments#update
                  PUT    /posts/:post_id/comments/:id(.:format)      comments#update
                  DELETE /posts/:post_id/comments/:id(.:format)      comments#destroy
            posts GET    /posts(.:format)                            posts#index
                  POST   /posts(.:format)                            posts#create
         new_post GET    /posts/new(.:format)                        posts#new
        edit_post GET    /posts/:id/edit(.:format)                   posts#edit
             post GET    /posts/:id(.:format)                        posts#show
                  PATCH  /posts/:id(.:format)                        posts#update
                  PUT    /posts/:id(.:format)                        posts#update
                  DELETE /posts/:id(.:format)                        posts#destroy      
```      
## Generating controller  

```   
$ rails g controller Comments
      create  app/controllers/comments_controller.rb
      invoke  erb
      create    app/views/comments
      invoke  test_unit
      create    test/controllers/comments_controller_test.rb
      invoke  helper
      create    app/helpers/comments_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/comments.coffee
      invoke    scss
      create      app/assets/stylesheets/comments.scss
```   






