https://root.zt.ua/nastroika-ftp-servera-proftpd-v-ubuntu-14-04-lts/
1) Установка ftp сервера:
```
$sudo apt-get install proftpd
```
2) Редактируем конфигурационный файл сервера:
```
$sudo nano /etc/proftpd/proftpd.conf
```
И меняем там:
a) раскомментировать строку "DefaultRoot ~ "
b) добавить в конец "AuthUserFile /etc/proftpd/ftpd.passwd"  #  в данном файле и будут храниться настройки авторизации пользователей ftp сервера
3) Переходим
```
$sudo nano /etc/shells
```
и добавляем в конец строчку 
```
/bin/false
```