# Is ViewComponent the Future of Rails? 
$ rails new view_component 
$ bundle add tailwindcss-rails  
$ rails g model User name email
$ rails db:migrate 
$ rails g controller SiteController index 
$ rails g controller UsersController new create  
$ rails tailwindcss:install 

$ bundle add view_component 
$ rails g component NewUserForm --stimulus -> rails g view_component:component NewUserForm
$ rails g component UserDetails --stimulus -> rails g view_component:component UserDetails --stimulus 
$ rails g component Alert --stimulus 





# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ...
