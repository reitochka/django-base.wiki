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
```
$ sudo addgroup ftp www-data (добавляем пользователя ftp в группу пользователей www-data,грубо говоря, таким образом сможем работать с файлами которые принадлежат веб-серверу)
```
,,,
```
$ sudo chown -R ftp:www-data /var/www/
```
#### 5. Создание виртуального юзера:
```
$ sudo ftpasswd --passwd --file=/etc/proftpd/ftpd.passwd --name=<ftp_username> --shell=/bin/false --home=/path/to/ftp_folder --uid=107 --gid=33
```
где: 
* ftpasswd — утилита для работы с AuthUserFile
* passwd — ключ, который говорит, что мы хотим создать пользователя и защитить подключение к серверу паролем
* file — ключ, который показывать в каком файле будут храниться данные (путь к файлу, в нашем случае /etc/proftpd/ftpd.passwd)
* name — имя пользователя
* shell — шелл (оболочка, в нашем случае /bin/false — несуществующая оболочка для виртуального пользователя)
* home — домашний каталог — папка доступ к которой мы будем предоставлять, обычно каталог с сайтом
* uid — id пользователя <username> (узнать id вашего пользователя можно выполнив в консоли команду «id <username>» — результат вернет id пользователя и покажет id группы)
* gid — id группы <group_name>, мы используем 33 — это ид группы www-data
#### 6. Перезапуск 
```
$ sudo service proftpd restart
```
7. Другие команды ftp сервера 
* Проверка статуса сервера
```
$ sudo service proftpd status
```
* Запуск сервера, если он не запущен
```
$ sudo service proftpd start
```