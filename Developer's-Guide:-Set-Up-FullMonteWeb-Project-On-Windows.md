# #prerequisite

## 1. Windows Subsystem for Linux(WSL)
Since the [Gunicorn](https://docs.gunicorn.org/en/stable/) is not supported in Windows, we have to install the WSL on Windows. 
To install WSL. Please check [WSL Installation Guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10). \
Note: Make sure to also enable Virtualization in the BIOS: [Enabling virtualization on Your Computer](https://2nwiki.2n.cz/pages/viewpage.action?pageId=75202968).

## 2.Vscode with `Remote-WSL` plugin on Windows
Guide for installation and usage of the plugin [here](https://code.visualstudio.com/docs/remote/wsl).

## 3. Install Python 3.7.4 on WSL
Follow the steps in [here](https://tecadmin.net/install-python-3-7-on-ubuntu-linuxmint/). \
Note: the Python version has to be **3.7.4** and pip also has to use **Python3.7.4**.

## 4.Heroku Postgres

### 4.1 Install Postgres on WSL
Follow [Postgres installation on Liunx](https://devcenter.heroku.com/articles/heroku-postgresql#set-up-postgres-on-linux).
After Postgres installed, run command to start running the local server.
```
sudo service postgresql start
```


### 4.2 Install Heroku CLI on WSL
Run the following command to download and install Heroku CLI. 
```
curl https://cli-assets.heroku.com/install.sh | sh
```
Run `heroku --version` to check the Heroku CLI is properly installed.\
To login to Heroku, you need to have a Heroku account. If not, sign up [here](https://signup.heroku.com/dc).


# #Set Up CodeBase and Run

### 1. Initialize Code Base
```
git clone https://github.com/jishengx97/FullMonteWeb
cd FullMonteWeb
``` 
### 2. Create and activate virtual environment
```
python -m venv venv --prompt Capstone
source venv/bin/activate
```
Note: If your `python` program command does not already execute python3.7, you can either stick with calling `python3.7` instead, or put an alias in `~/.bashrc`

### 3. Install the required packages
```
pip install -r requirements.txt
```

### 4. Create `.env` file and add the following lines in it.
```
SECRET_KEY='#hn!b@)0r(dl49hko$2+7m%#lalw86)eluve-900m2wo=$0=!5'
AWS_SECRET_ACCESS_KEY='1y69ajjgxd30zdcnnrIu9+Vd9eEdwbn9x6XME0HE'
fullmonteuser='fullmontesuite@gmail.com'
fullmontepassword='capstone2020' 
```

### 5. Login Heroku and connect Heroku with the project
```
heroku login
heroku git:remote -a fullmontesuite
```
This allows us to run "git push heroku master" to deploy.

### 6. Run project
```
python manage.py makemigrations
python manage.py migrate
python manage.py collectstatic
heroku local web
```
Note: If you encounter a password authentication error while running manage.py, refer to the [Troubleshooting](https://github.com/jishengx97/FullMonteWeb/wiki/Developer's-Guide:-Troubleshooting) page for how to change the password for the database.
If everything works properly, you will see the output like this:
```
5:02:38 PM web.1 |  [2020-09-14 17:02:38 -0400] [4764] [INFO] Starting gunicorn 20.0.4
5:02:38 PM web.1 |  [2020-09-14 17:02:38 -0400] [4764] [INFO] Listening at: http://0.0.0.0:5000 (4764)
5:02:38 PM web.1 |  [2020-09-14 17:02:38 -0400] [4764] [INFO] Using worker: sync
5:02:38 PM web.1 |  [2020-09-14 17:02:38 -0400] [4767] [INFO] Booting worker with pid: 4767
```
You can open browser and go to `localhost:5000` 
## Some Postgres commands you may need:
Start the Postgres server.
```
sudo pg_ctlcluster 12 main start
```
Go to the database.
```
sudo -u postgres psql postgres
```
Change the password for the database "postgres" to "sql" (the default in the project).
```
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'sql';"
```
