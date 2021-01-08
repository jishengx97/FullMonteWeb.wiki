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

# #Runtime Errors

## Django Programming Error
When there are issues with postgres database (django.db.utils.ProgrammingError: relation "<some relation>" does not exist):
1. clear the local database schema and create a new one:
```
sudo -u postgres psql postgres
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
```
2. run:
```
python manage.py makemigrations
python manage.py migrate
```
3. Must create a new account on the website after this is done.

## Authentication Error during FullMonteWeb account sign up"
1. log in to developer's team Gmail
2. go to https://www.google.com/settings/security/lesssecureapps
3. turn on the "Allow less secure apps" button
4. try signing up for an account again