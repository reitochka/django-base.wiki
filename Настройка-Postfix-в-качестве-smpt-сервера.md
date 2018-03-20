https://habrahabr.ru/company/ruvds/blog/325356/
http://help.ubuntu.ru/wiki/%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE_%D0%BF%D0%BE_ubuntu_server/%D0%BF%D0%BE%D1%87%D1%82%D0%BE%D0%B2%D1%8B%D0%B5_%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D1%8B/postfix

https://habrahabr.ru/post/151904/
https://www.alexeykopytko.com/2014/postfix-opendkim/
http://debian-help.ru/articles/izmenit-hostname-na-servere-s-debian-linux/

## Настройка DNS зоны:
#### 1.1.1.1 -- заменить на свой ip
#### yourdomain.com -- заменить на свой домен
```
Субдомен           Класс   Приор.   Адрес
@ 	           NS	   0	    ns1.reg.ru.
@ 	           NS	   1	    ns2.reg.ru.	
@ 	           A		    1.1.1.1
www 	           A		    1.1.1.1
mail 	           A		    1.1.1.1
smtp 	           A		    1.1.1.1
@ 	           MX	   10	    mail.yourdomain.com
@ 	           TXT		    v=spf1 a mx ip4:1.1.1.1 ~all
_dmarc 	           TXT		    v=DMARC1; p=none; sp=none; (либо p=reject)
smtp._domainkey    TXT              k=rsa; p=YOUR-PUBLIC-KEY-ys8d7f66df65sdf
_adsp._domainkey   TXT              dkim=all
_domainkey         TXT              t=y; o=~;
```
## Установка Postfix
1. Для установки postfix выполните следующую команду:
```
sudo apt-get install postfix
```
2. Для базовой настройки postfix, выполните следующую команду:
```
sudo dpkg-reconfigure postfix
```
Будет запущен пользовательский интерфейс. На каждом экране выбирайте следующие значения:
```
1. Internet Site
2. mail.yourdomain.com
3. steve (имя пользователя в linux)
4. mail.yourdomain.com, localhost.localdomain, localhost
5. No
6. 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 1.1.0.0/24
7. 0
8. +
9. all
```
3.  Последующие изменения конфига postfix можно производить 2 способами:
      * используя команду postconf, например: 
         ``` sudo postconf -e 'home_mailbox = Maildir/' ```
      * либо непосредственно в файле конфигураци /etc/postfix/main.cf, например: 
         ``` home_mailbox = Maildir/ ```
4.  ggg

