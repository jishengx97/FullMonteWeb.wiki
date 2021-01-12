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

## Programming Error: Relation does not exist
When there are issues with postgres database ```django.db.utils.ProgrammingError: relation "<some relation>" does not exist```, make sure you properly follow the steps in [Deploy Website](https://github.com/jishengx97/FullMonteWeb/wiki/Developer's-Guide:-Deploy-Website)


# #FullMonteWeb Account Errors

## Authentication Error during FullMonteWeb account sign up"
1. log in to developer's team Gmail
2. go to https://www.google.com/settings/security/lesssecureapps
3. turn on the "Allow less secure apps" button
4. try signing up for an account again
5. If still doesn't work, go to https://accounts.google.com/DisplayUnlockCaptcha and click "Allow"
6. try signing up for an account again