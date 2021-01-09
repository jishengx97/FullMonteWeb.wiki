# #Heroku Postgres Errors

## When the postgresql server is down
Run the following in your terminal:
```
sudo service postgresql start
```

## Password authentication error while running manage.py
Change the password for the database "postgres" to "sql" (the default in the project).
```
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'sql';"
```

## Relation does not exist
When there are issues with postgres database (django.db.utils.ProgrammingError: relation "<some relation>" does not exist):

** If you are running local host, follow these instructions: **
1. Clear the local database schema and create a new one:
```
sudo -u postgres psql postgres
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
```
2. Make Migrations:
```
python manage.py makemigrations
python manage.py migrate
```
3. Exit out of DB using ```\q``` and run ```heroku local web``` to try again

** If you are running the deployed project, follow these instructions: **
1. Clear the local database schema and create a new one:
```
heroku pg:psql
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
```
2. Run migration on Heroku server
```
heroku run python manage.py migrate
```
3. Try out website

# #FullMonteWeb Account Errors

## Authentication Error during FullMonteWeb account sign up"
1. log in to developer's team Gmail
2. go to https://www.google.com/settings/security/lesssecureapps
3. turn on the "Allow less secure apps" button
4. try signing up for an account again