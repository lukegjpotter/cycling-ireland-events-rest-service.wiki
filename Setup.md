# Database Setup

1. Ensure that Postgres Server is running.  
   I'm using the Postgres Mac App, from [postgresapp.com](http://postgresapp.com).
1. Open a Terminal where the Postgre utils are added to the `$PATH` and execute the following to create the database:  
   `createdb -h localhost -p 5432 -U postgres cyclingirelandevents`  
1. To verify the database, use the following commands:  
   `psql cyclingirelandevents postgres` to connect to the database.  
   `\dt` to view the Database Tables (after the intial run).  
   `select * from road_race_event_database_record;` to see the data.

## DATABASE_URL

This app uses the `DATABASE_URL` to connect to the database. This is a requirement for it to be deployed to Heroku.  
To run this app locally, use the Environmental Variables in your IDE, or set them in the CLI if using that way to Build, Test and Run.

**Locally on the CLI:** Run `./setEnvironmentVariables.sh`  
**In the IDE:** Set the Run Configurations Environmental Variables.

For example, I set the variable `DATABASE_URL` to `postgres://postgres:@localhost:5432/cyclingirelandevents`  
A breakdown of the properties are  
* Username is postgres
* Password is blank in my environment, so "".

The `DatabaseConfiguration` class uses the `DATABASE_URL`.  

The `spring.jpa.hibernate.ddl-auto=create` property can be changed to `create-drop` to delete the database after running. This can be useful in development.

***

# PhantomJsDriver Setup

This app uses PhantonJS Driver as part of the screen scraping. When the pages are loaded, they contain JavaScript which loads the HTML. PhantomJS will render the pages in HTML.

To install it locally, use the following:  
I'm on a Mac, and it won't let me install `phantomjs` to `/usr/bin`, so I have a Tools folder that I use for these development tools. I used the `~/.bash_profile` file to add it to the `$PATH`.

1. Download [PhantomJS](http://phantomjs.org/download.html) and unzip it into a directory.
1. Add the location of `phantomjs` to the `$PATH` via the `~/.bash_profile`.  
   `vim ~/.bash_profile` and add `export PATH=$PATH:~/Tools/phantomjs-2.1.1-macosx/bin`.  
   `source ~/.bash_profile` to add it to the path.
1. Test if it is added to your CLI by executing `phantomjs`, to exit `Ctrl+C`.

## Heroku BuildPack
To add the Heroku BuildPack for PhantomJS, use the following:

    $ heroku buildpacks:add https://github.com/stomita/heroku-buildpack-phantomjs
    $ git push heroku master