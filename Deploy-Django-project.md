## How to deploy server:
Для начала подключаемся через терминал к серверу:

`$ ssh root@127.0.0.1`

При первом подключении к VPSке, ее нужно обновить:

`$ sudo apt-get update`
`$ sudo apt-get upgrade`

Далее создаем новго пользователя, чтобы не работать под root'ом:

`$ sudo groupadd admin
$ sudo adduser <username>
$ sudo usermod -a -G admin <username>
$ sudo dpkg-statoverride --update -add root admin 4750 /bin/su
$ su <username>`

Настраиваем локали:
открываем файл

`$ sudo nano /etc/default/locale`

и добавляем эти строки:

`LANGUAGE=en_US.UTF-8
LC_ALL=en_US.UTF-8
LANG=en_US.UTF-8
LC_TYPE=en_US.UTF-8`

and then activate changes:

$ sudo locale-gen en_US en_US.UTF-8
($ sudo locale-gen en_US.UTF-8)
$ sudo dpkg-reconfigure locales
 ($export LC_ALL="en_US.UTF-8"
  $export LANGUAGE="en_US.UTF-8"
  $locale)
To connect to server via ssh without password, need to do on your computer:
$ ssh-copy-id <username>@server
Install all needed packages:
$ sudo apt-get install nano python3 nginx python3-setuptools python3-venv python3-dev git build-essential supervisor mysql-server libmysqlclient-dev
Create and activate virtual enviroment:
$ python3 -m venv <name_of_venv>
$ source <name_of_venv>/bin/activate
Install all needed libraries for python:
(<name_of_venv>) pip install django gunicorn mysqlclient 
How to install EXISTED Django-app:
Initialize your local repository:
$ git init
Clone your project from working repository:
$ git clone https://github.com/myproject.git
Change <name_of_project>/settings.py:
ALLOWED_HOSTS = ['127.0.0.1', 'your_server_host']
How to install NEW Django-app:
Make new project:
(<name_of_venv>) django-admin startproject <name_of_project>
Make new application:
(<name_of_venv>) python manage.py startapp <name_of_app>
Change <name_of_project>/settings.py:
ALLOWED_HOSTS = ['127.0.0.1', 'your_server_host']
INSTALLED_APPS = [
  ...
  '<name_of_app>',
]
DATABASES = {
  'default': {
    'ENGINE': 'django.db.backends.mysql',
    'NAME': '<my_database>',
    'USER': '<username>',
    'PASSWORD': 'password',
    'HOST': 'localhost',
    'PORT': '',
  }
}
TIME_ZONE='Europe/Moscow'
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR,'<name_of_app>/static')
How to install and run Mysql server:
If version of mysql < 5.7, you need to run:
$ sudo mysql-install_db
Set mysql-server and follow the instructions:
$ sudo mysql_secure_installation
Creatre db for Django-app:
$ sudo mysql -u root -p
> CREATE DATABASE <djangoapp_db> CHARACTER SET UTF8;
> CREATE USER <username>@localhost IDENTIFIED BY 'password';
> GRANT ALL PRIVILEGES ON <djangoapp_db>.* TO '<username>'@'localhost';
> FLUSH PRIVILEGES;
> exit;
Let's return to deploying web-app:
Set database Django-app
(<name_of_venv>) python manage.py migrate
(<name_of_venv>) python manage.py makemigrations
(<name_of_venv>) python manage.py createsuperuser
Collect static files in Django-app
$ python manage.py collectstatic
Start nginx frond-end server, make new config
$ sudo nano /etc/nginx/sites-enabled/my_conf.conf
and copy this:

server {
    listen 80;
    server_name 111.222.333.44; #либо ip, либо доменное имя
    access_log  /var/log/nginx/example.log;

    location  /static {
        alias /home/admin/project/app/static;
    }

    location / {
        proxy_pass http://127.0.0.1:8000; 
        proxy_set_header Host $server_name;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
  }
start nginx:

$ sudo service nginx restart
or
$ sudo /etc/init.d/nginx restart
Start gunicorn, make new gunicorn config:
$ nano /path/to/<name_of_project>/<name_of_project>/gunicorn.conf.py
and copy this:

bind = '127.0.0.1:8000'
workers = 3
user = '<username>'
Configure and run supervisor for gunicorn:
$ sudo nano /etc/supervisor/conf.d/<name_of_project>.conf
and add this info:

[program:<name_of_project>]
command = /path/to/<name_of_venv>/bin/gunicorn <name_of_project>.wsgi:application -c /path/to/<name_of_project>/<name_of_project>/gunicorn.conf.py
directory = /path/to/<name_of_project>
user = <username>
autorestart = true
redidect_stderr = true
and run supervisor:

$ sudo supervisord
How to use git:
Create new short name for repository
$ git remote add <myproj> master
Download last update
$ git pull <myproj> master
Upload last update
$ git add * (or names of needed files)
$ git commit -m 'Comment for commit'
$ git push <myproj> master
How to use supervisor:
Read updated configs
$ supervisorctl reread
???
$ supervisorctl update
Get status of project
$ supervisorctl status <myproject>
Restart project
$ supervisorctl restart <myproject>
How to use mysql:
Connect to database
$ sudo mysql -u <username> -p
Some commands to show some info
> SHOW DATABASEES;
> USE <database_name>;
> SHOW TABLES;
> SHOW COLUMNS FROM <table_name>;
> SELECT * FROM <table_name>
How to make database dump
$ mysqldump -u <username> -p dbname_old > dbname.sql
$ mysql -u <username2> -p dbname_new < dbname.sql
How to start mysql server
$ sudo /etc/init.d/mysql start
delete smth
> DLETE FROM <table_name> WHERE <column> like '%some_text%' LIMIT 1;