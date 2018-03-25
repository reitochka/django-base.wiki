### 1. Прежде всего необходимо VENV 
- если его нет, то создаем
```$ python3 -m venv <venv_name>```
- активируем его
```$ source <venv_name>/bin/activate```
-  если у нас свежая VPS или чистая ОС, то накатываем доп пакеты для корректной работы всего:
```
$ sudo apt-get install python3 nginx python3-setuptools python3-venv python3-dev git build-essential supervisor mysql-server libmysqlclient-dev
```
- накатываем либы в venv:
```
(<venv_name>) pip install django gunicorn mysqlclient django-widget-tweaks
```

### 2. Создаем новый Django проект:
- создаем сам проект:
```
 (<venv_name>) django-admin startproject <name_of_project>
```
- заходим в созданную папку
- создаем приложение:
```
(<venv_name>) python manage.py startapp <name_of_app>
```

### 3. Создаем БД и настраиваем ее:
- если сервер БД еще не настроен, то:
```
sudo mysql_secure_installation
```
и тыкаем y\n
- создаем БД для конкретного приложения:
```
$ sudo mysql -u root -p
> CREATE DATABASE <db_name> CHARACTER SET UTF8;
> CREATE USER <username>@localhost IDENTIFIED BY 'password';
> GRANT ALL PRIVILEGES ON my_database.* TO '<username>'@'localhost';
> FLUSH PRIVILEGES;
> exit;
```
- открываем в IDE наш проект
- меняем сеттинги:
```
 ALLOWED_HOSTS = ['127.0.0.1', 'your_server_host']
INSTALLED_APPS = [
  ...
  '<name_of_app>',
]
DATABASES = {
  'default': {
    'ENGINE': 'django.db.backends.mysql',
    'NAME': '<db_name>',
    'USER': '<username>',
    'PASSWORD': 'password',
    'HOST': 'localhost',
    'PORT': '',
  }
}
TIME_ZONE='Europe/Moscow'

STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, '<name_of_app>/static')

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, '<name_of_app>/media/')

MAX_UPLOAD_SIZE = "5242880"

LOGIN_URL = '/login/'
LOGOUT_URL = '/logout/'
REGISTER_URL = '/register/'

```
- делаем миграции БД:
```
(<venv_name>) python manage.py migrate
(<venv_name>) python manage.py makemigrations
(<venv_name>) python manage.py createsuperuser
```
- собираем статические файлы:
```
python manage.py collectstatic
```

### 4. Досоздаем необходимые папки и файлы:
- создаем папку <name_of_app>/templates (уже в самой IDE)
- создаем файл <name_of_app>/urls.py:
```
from django.conf.urls import url
from . import views

urlpatterns = [
    url(r'^$', views.index, name="index"),
]
```
- создаем файл ```<name_of_app>/forms.py```, его можно оставить пустым
- в файле ```<name_of_project>/urls.py``` добавляем:
```
from django.conf.urls import url, include
...
urlpatterns = [
    ...
    url(r'^', include("<name_of_app>.urls")),
]
```
- в файле views.py добавляем:
```
# @login_required
def index(request):
    return render(request, "index.html")
```

### 5. Настраиваем Git:
- для начала переходим в папку где лежит manage.py и делаем: ```git init```
- заодно сразу создаем гитигнор: ```touch .gitignore```
и заносим в него что-то типо:
```
/app/__pycache__/
/project/__pycache__/
/project/templatetags/__pycache__/
/app/migrations/__pycache__/
/app/migrations/
/app/media/
/db.sqlite3
/.idea
```
- создаем короткое имя для репозитория:
```
git remote add <short_name> <link_to_repo>
```
- заливаем первый коммит:
```
git add * (or names of needed files)
git commit -m 'Comment for commit'
git push <short_name> master
```