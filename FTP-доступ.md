https://root.zt.ua/nastroika-ftp-servera-proftpd-v-ubuntu-14-04-lts/
#### 1. Установка пакета proftpd:
```
$ sudo apt-get install proftpd
```
#### 2. Редактируем конфигурационный файл сервера:
```
$ sudo nano /etc/proftpd/proftpd.conf
```
И меняем там:
* раскомментировать строку `DefaultRoot ~ `
* добавить в конец `AuthUserFile /etc/proftpd/ftpd.passwd` в данном файле и будут храниться настройки авторизации пользователей ftp сервера
#### 3. Переходим
```
$ sudo nano /etc/shells
```
и добавляем в конец строчку `/bin/false`
#### 4. ???
#### 5. Создание виртуального юзера:
```
$ sudo ftpasswd --passwd --file=/etc/proftpd/ftpd.passwd --name=wordpress --shell=/bin/false --home=/var/www/html --uid=107 --gid=33
```
где: 
* ftpasswd — утилита для работы с AuthUserFile
* passwd — ключ, который говорит, что мы хотим создать пользователя и защитить подключение к серверу паролем
* file — ключ, который показывать в каком файле будут храниться данные (путь к файлу, в нашем случае /etc/proftpd/ftpd.passwd)
* name — имя пользователя
* shell — шелл (оболочка, в нашем случае /bin/false — несуществующая оболчка для виртуального пользователя)
* home — домашний каталог — папка доступ к которой мы будем предоставлять, обычно каталог с сайтом
* uid — id пользователя ftp (узнать id вашего пользователя можно выполнив в консоли команду «id ftp» — результат вернет id пользователя и покажет id группы)
* gid — id группы, мы используем 33 — это ид группы www-data
#### 6. Перезапуск 
```
$ sudo service proftpd restart
```
7. Другие команды ftp сервера 
```
$ sudo service proftpd status
$ sudo service proftpd start
```