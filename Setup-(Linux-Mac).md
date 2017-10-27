# Introduction
This is a brief development environment setup process for Linux/Mac based machines. This will allow you to make and test local changes to the code.

# Dependencies
This project uses python version 3.6.2 or 2.7.10 and PIP. Have these installed (preferably through a repository manager) before setting up the project.

Note: If Python 2 breaks in any way, we will stop supporting it. Our production environment is controlled by us, so there is no need to support old versions of python.
# Database
We use MySQL. Currently there are no version requirements, so just use the latest. Have it up and running on localhost and default port. **This must be done before installing pip requirements**

Installation may differ from system to system. Be sure to install mysql-server and mysql-config or the equivalent packages for your system.

Set up a root user with whatever password. We recommend '123' for our testing environment.

From here, log into the MySQL CLI and create a new database:
```
mysql -u root -p
# Enter password:
CREATE DATABASE derkle$ideashub;
```
The DB name can be customized as long as you use that throughout the rest of your settings.

From here, make sure django is configured correctly for your database, username, and password:

1. Open SJSUideasHub-Backend/IdeasHubProject/settings.py
2. Navigate to DATABASES
3. Set the name to 'derkle$ideashub' (or whatever you imported the DB as)
4. Set your user and password

If you change any of the above remember to revert them before submitting a pull request.

We recommend also setting up a DB management tool like sequel pro.

# Virtual Environment
The best way to run the project is in a virtual environment.
Run these commands to get set one set up:
```
### PYTHON 3.6.2
# Create a new virtualenv
python3 -m venv YourEnvName
# Activate the virtualenv
cd YourEnvEame
source bin/activate
# Clone the source code
git clone https://github.com/dereklopes/SJSUideasHub-Backend.git
# Install project requirements
cd SJSUideasHub-Backend/
pip install -r requirements.txt
```

```
### PYTHON 2.7.10
# Install virtualenv
sudo pip install virtualenv
# Create a new virtualenv
virtualenv YourEnvName
# Activate the virtualenv
cd YourEnvEame
source bin/activate
# Clone the source code
git clone https://github.com/dereklopes/SJSUideasHub-Backend.git
# Install project requirements
cd SJSUideasHub-Backend/
pip install -r requirements.txt
```
If you get errors for MySQL-pyhton install, make sure your MySQL database is running and you have mysql-config installed. If you still have errors, and you're running MacOS, try [this](https://stackoverflow.com/a/12621216).

# Settings per environment
Due to the fact that environments could change settings (such as MySQL connection information), it is recommended you make your own settings.py file for django to use.

To do so, go to /IdeasHubProject/settings and create a dev-{your_name}-settings.py file. Include this at the top:
```
from base-settings.py import *
```

See dev-derek-settings.py for example settings.

# Running the server
After setup, you can run the server by going to your virtual environment and activating it. Once activated, run:
```
cd SJSUideasHub-Backend
python manage.py makemigrations --settings=IdeasHubProject.settings.dev_{your_name}_settings.py
python manage.py migrate --settings=IdeasHubProject.settings.dev_{your_name}_settings.py
python manage.py runserver --settings=IdeasHubProject.settings.dev_{your_name}_settings.py

```
If at one point you change the models, you can run `makemigrations` and `migrate` again. If you need a full refresh and a fresh start, run the following:
```
mysql -u root -p
drop database derkle$ideashub
create database derkle$ideashub
exit
rm -f IdeasHub/migrations/0*.py
python manage.py makemigrations
python manage.py migrate
```