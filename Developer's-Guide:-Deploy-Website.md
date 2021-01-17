### 1. Go to your working directory, activate virtual environment, and sign in to Heroku
```
cd FullMonteWeb
source venv/bin/activate
heroku login
```
### 2. on your master branch, get the latest
```
git fetch
git pull
```
### 3. switch to your working branch and merge with master (and resolve any conflicts)
```
git merge master
```
### 4. migrate remote database into your own database (this script uses migration files to modify your local database based on the changes made to the remote database)
```
python manage.py migrate
```
### 5. make your local changes, when you want to test out local changes, run the following then go to ```localhost:5000``` on your browser
```
heroku local web
```
**Note:** If you ever make changes in models.py, it means that you would need to modify your local database (add/delete tables or attributes) for your code to work, so you need to run the following before running ```heroku local web```
```
python manage.py makemigrations
python manage.py migrate
```
(makemigrations will create new migration files that tell the database how it needs to be modified) \
### 6. once done with all your changes, run make migrations one last time just to be sure
```
python manage.py makemigrations
```
### 7. commit all changes, including all migration files. Then push and merge into master
### 8. switch to master branch and run the following:
```
git push heroku master
```

## Notes: if the database is ever messed up, you can compare the remote database against your local data base
### 1. check local database (```\q``` to exit)
```
sudo -u postgres psql postgres
\d
```

### 2. check remote database (```\q``` to exit)
```
heroku pg:psql
\d
```

### 3. try to match the entries in the 0001_inital migration file with the database you are migrating into, and move all other entries into a separate migration file that has the following format:
```
// 0002_some_name.py
import application.storage_backends
from django.conf import settings
from django.db import migrations, models
import django.db.models.deletion


class Migration(migrations.Migration):

    dependencies = [
        migrations.swappable_dependency(settings.AUTH_USER_MODEL),
        ('application', '0001_initial'),
    ]

    operations = [
        migrations.CreateModel(
            // your new model
        ),
        migrations.CreateModel(
            // your new model
        ),
    ]
```