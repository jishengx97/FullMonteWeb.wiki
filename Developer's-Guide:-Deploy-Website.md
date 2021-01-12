# #Test local changes

## When there is no model additions or deletions from models.py
1. Go to your working director, activate virtual environment, and sign in to Heroku
```
cd FullMonteWeb
source venv/bin/activate
heroku login
```
2. launch and go to ```localhost:500``` on your browser
```
heroku local web
```

## When there is model addition or deletion from models.py
1. Go to your working director, activate virtual environment, and sign in to Heroku
```
cd FullMonteWeb
source venv/bin/activate
heroku login
```
2. go to your local Postgres SQL database and delete profiles_roadmapprofile
```
sudo -u postgres psql postgres
DROP TABLE django_migrations CASCADE;
\q
```
3. make migrations (make sure to include the ```--fake``` tag)
```
python manage.py makemigrations
python manage.py migrate --fake
```
4. launch and go to ```localhost:500``` on your browser
```
heroku local web
```


# #Deploy to Heroku

## When there is no model addition or deletion from models.py
1. Go to your working director, activate virtual environment, and sign in to Heroku
```
cd FullMonteWeb
source venv/bin/activate
heroku login
```
2. make sure you have committed, pushed, and merged all your changes to the ```master``` branch
```
git checkout master
git fetch
git pull
git push heroku master
```
## When there is model additions or deletions from models.py
1. Go to your working director, activate virtual environment, and sign in to Heroku
```
cd FullMonteWeb
source venv/bin/activate
heroku login
```
2. go to your local Postgres SQL database and delete django_migrations table
```
heroku pg:psql
DROP TABLE django_migrations CASCADE;
\q
```
3. make sure you have committed, pushed, and merged all your changes to the ```master``` branch
```
git checkout master
git fetch
git pull
git push heroku master
```