# Introduction
This is a brief development environment setup process for Linux/Mac based machines. This will allow you to make and test local changes to the code.

# Dependencies
This project uses python version 2.7 and PIP. Have these installed (preferably through a repository manager) before setting up the project.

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

A dump of a testing database is included in the source code. You can create a new database based on this on your machine:
```
cd <YourEnvName>/SJSUideasHub-Backend
mysql -u root 'derkle$ideashub' -p < ideashub.sql
```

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
If you get errors for MySQL-pyhton install, make sure your MySQL database is running and you have mysql-config installed.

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
python manage.py makemigrations --settings=IdeasHubProject.settings.dev-{your_name}-settings.py
python manage.py migrate --settings=IdeasHubProject.settings.dev-{your_name}-settings.py
python manage.py runserver --settings=IdeasHubProject.settings.dev-{your_name}-settings.py

```

[Next Page: Objects and Models](https://github.com/dereklopes/SJSUideasHub-Backend/wiki/Objects-Models)