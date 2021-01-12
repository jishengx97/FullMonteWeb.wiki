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

## When there is model additions or deletions from models.py
1. Go to your working director, activate virtual environment, and sign in to Heroku
```
cd FullMonteWeb
source venv/bin/activate
heroku login
```
2. go to your local Postgres SQL database and delete profiles_roadmapprofile
```
sudo -u postgres psql postgres
DROP TABLE profiles_roadmapprofile;
\q
```
3. make migrations
```
python manage.py makemigrations
python manage.py migrate
```
4. launch and go to ```localhost:500``` on your browser
```
heroku local web
```