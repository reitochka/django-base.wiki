## Первичная настройка VPS:
1. Для начала подключаемся через терминал к серверу под root'ом:
```
$ ssh root@127.0.0.1
```

2. При первом подключении к VPSке, ее нужно обновить:
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

3. Создаем новго пользователя, чтобы не работать под root'ом:
```
$ sudo groupadd admin
$ sudo adduser <username>
$ sudo usermod -a -G admin <username>
$ sudo dpkg-statoverride --update -add root admin 4750 /bin/su
$ su <username>  // логинимся под новым пользователем
```

4. Настраиваем локали:
```
$ sudo locale-gen en_US en_US.UTF-8
$ sudo dpkg-reconfigure locales
```

проверяем командой `$locale`, если что-то не настроилось, добиваем вручную:
```
$ export LC_ALL="en_US.UTF-8"
$ export LANGUAGE="en_US.UTF-8"
```

5. To connect to server via ssh without password, need to do on your computer:
```
$ ssh-copy-id <username>@server
```

6. Устанавливаем все необходимые пакеты:
```
$ sudo apt-get install nano python3 nginx python3-setuptools python3-venv python3-dev git build-essential supervisor mysql-server libmysqlclient-dev
```

7. Создаем и активируем виртуальное окружение:
```
$ python3 -m venv <venv_name>
$ source <venv_name>/bin/activate
```

8. Устанавливаем все необходимые либы для Python:

не забываем сначала обновить pip
```
pip install --upgrade pip
```
```
(<venv_name>) pip install django gunicorn mysqlclient django-widget-tweaks
```

9. Клонируем готовый проект с Git:
```
$ git clone https://github.com/<project_name>.git
```

10. Меняем <project_name>/settings.py:
```
ALLOWED_HOSTS = ['127.0.0.1', 'your_server_host']
```

11.  Устанавливаем и запускаем MySql сервер:
Пишем команду в терминал и отвечаем yes\no на вопросы:
```
$ sudo mysql_secure_installation
```
После установки нужно создать БД для нашего приложения:
```
$ sudo mysql -u root -p
```
```
> CREATE DATABASE <djangoapp_db> CHARACTER SET UTF8;
> CREATE USER <username>@localhost IDENTIFIED BY 'password';
> GRANT ALL PRIVILEGES ON <djangoapp_db>.* TO '<username>'@'localhost';
> FLUSH PRIVILEGES;
> exit;
```


12. Настраиваем БД под наше приложение
```
(<name_of_venv>) python manage.py migrate
(<name_of_venv>) python manage.py makemigrations
(<name_of_venv>) python manage.py createsuperuser
```
Collect static files in Django-app
```
$ python manage.py collectstatic
```

13. Создаем новый конфиг nginx'a, запускаем его:
```
$ sudo nano /etc/nginx/sites-enabled/<project_name>.conf
```
и добавляем:
```
server {
    listen 80;
    server_name 111.222.333.444; #либо ip, либо доменное имя
    access_log  /var/log/nginx/example.log;

    location  /static {
        alias /home/<username>/<project_name>/<app_name>/static; # меняем строку
    }
    location  /media {
        alias /home/<username>/<project_name>/<app_name>/media; # меняем строку
    }

    location / {
        proxy_pass http://127.0.0.1:8000; 
        proxy_set_header Host $server_name;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
  }
```
запускаем nginx:
```
$ sudo service nginx restart
```
или
```
$ sudo /etc/init.d/nginx restart
```
если nginx не запустился то смотрим что запущено на порту: `fuser -v -n tcp 80` или `netstat -napl | grep 80` и убиваем процесс с помощью `sudo fuser -k 80/tcp`

14. Создаем конфиг и запускаем gunicorn:
```
$ sudo nano /path/to/<project_folder>/<project_name>/gunicorn.conf.py
```
and copy this:
```
bind = '127.0.0.1:8000'
workers = 3
user = '<username>'
```
15. Configure and run supervisor for gunicorn:
```
$ sudo nano /etc/supervisor/conf.d/<project_name>.conf
```
and add this info:
```
[program:<project_name>]
command = /path/to/<venv_name>/bin/gunicorn <project_name>.wsgi:application -c /path/to/<project_folder>/<project_name>/gunicorn.conf.py
directory = /path/to/<project_folder>
user = <username>
autorestart = true
redidect_stderr = true
```
и запускуаем supervisor если он еще не запущен:
```
$ sudo supervisord
```

Перечитываем обновленные конфиги
```
$ sudo supervisorctl reread
```
```
$ sudo supervisorctl update
```
Get status of project
```
$ sudo supervisorctl status <project_name>
```
Restart project
```
$ sudo supervisorctl restart <project_name>
```

16. https://certbot.eff.org/

## How to use git:
Create new short name for repository
```
$ git remote add <myproj> master
```
Download last update
```
$ git pull <myproj> master
```
Upload last update
```
$ git add * (or names of needed files)
$ git commit -m 'Comment for commit'
$ git push <myproj> master
```

## How to use mysql:
Connect to database
```
$ sudo mysql -u <username> -p
```
Some commands to show some info
```
> SHOW DATABASEES;
> USE <database_name>;
> SHOW TABLES;
> SHOW COLUMNS FROM <table_name>;
> SELECT * FROM <table_name>
```
How to make database dump
```
$ mysqldump -u <username> -p dbname_old > dbname.sql
$ mysql -u <username2> -p dbname_new < dbname.sql
```
How to start mysql server
```
$ sudo /etc/init.d/mysql start
```
delete smth
```
> DLETE FROM <table_name> WHERE <column> like '%some_text%' LIMIT 1;
```