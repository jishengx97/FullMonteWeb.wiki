# #synch PostgresSQL database with remote

1. Go to your working directory, activate virtual environment, and sign in to Heroku
```
cd FullMonteWeb
source venv/bin/activate
heroku login
```
2. on your master branch, get the latest
```
git fetch
git pull
```
3. switch to your working branch and merge with master
```
git merge master
```
4. migrate remote database into your own database
```
python manage.py migrate
```
5. delete all files in application/migrations/
6. make migrations (you will end up with 0001_initial.py)
```
python manage.py makemigrations
```
7. make your local changes, when you want to test out local changes, run the following then go to ```localhost:500``` on your browser
```
heroku local web
```
8. commit all changes, push, and merge into master
9. if you made changes in models.py, you have to make migrations again without deleting 0001_initial.py, this will generate some new migration files
```
python manage.py makemigrations
```
10. check in the migration files, push, and merge into master
11. switch to master branch and run the following:
```
git push heroku master
```

## Notes: if the database is ever messed up, you can compare the remote database against your local data base
1. check local database (```\q``` to exit)
```
sudo -u postgres psql postgres
\d
```

2. check remote database (```\q``` to exit)
```
heroku pg:psql
\d
```

3. try to match the entries in the 0001_inital migration file with the database you are migrating into, and move all other entries into a separate migration file that has the following format:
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