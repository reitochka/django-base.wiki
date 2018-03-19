https://habrahabr.ru/company/ruvds/blog/325356/
http://help.ubuntu.ru/wiki/%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE_%D0%BF%D0%BE_ubuntu_server/%D0%BF%D0%BE%D1%87%D1%82%D0%BE%D0%B2%D1%8B%D0%B5_%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D1%8B/postfix

https://habrahabr.ru/post/151904/
https://www.alexeykopytko.com/2014/postfix-opendkim/
http://debian-help.ru/articles/izmenit-hostname-na-servere-s-debian-linux/

## Настройка DNS зоны:
#### 0.0.0.0 -- заменить на свой ip
#### yourdomain.com -- заменить на свой домен
```
Субдомен           Класс   Приор.   Адрес
@ 	           NS	   0	    ns1.reg.ru.
@ 	           NS	   1	    ns2.reg.ru.	
@ 	           A		    62.109.7.144
www 	           A		    62.109.7.144
mail 	           A		    62.109.7.144
smtp 	           A		    62.109.7.144
@ 	           MX	   10	    mail.yourdomain.com
@ 	           TXT		    v=spf1 a mx ip4:62.109.7.144 ~all
_dmarc 	           TXT		    v=DMARC1; p=none; sp=none;
smtp._domainkey    TXT              k=rsa; p=YOUR-PUBLIC-KEY-ys8d7f66df65sdf
_adsp._domainkey   TXT              dkim-all
_domainkey         TXT              t=y; o=~;
```
## Установка Postfix


