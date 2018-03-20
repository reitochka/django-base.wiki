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
4.  Настройте Postfix на SMTP-AUTH с использованием SASL (Dovecot SASL), изменения конфига main.cf:
```
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth-client
smtpd_sasl_local_domain =
smtpd_sasl_security_options = noanonymous
broken_sasl_auth_clients = yes
smtpd_sasl_auth_enable = yes
smtpd_recipient_restrictions = permit_sasl_authenticated,permit_mynetworks,reject_unauth_destination
```
> Настройка smtpd_sasl_path является путем, относительным к каталогу запросов Postfix.
5.  Далее создайте или получите цифровой сертификат для TLS. Смотрите подробности в разделе Сертификаты. Этот пример также использует Центр сертификации (CA). Для информации по созданию сертификатов CA смотрите раздел Центр сертификации. 
(Если вы используете собственный Центр сертификации, для подписи сертификата введите:
```
smtpd_tls_CAfile = /etc/ssl/certs/cacert.pem
```
)
6.  Как только у вас появился сертификат, настройте Postfix на использование TLS шифрования как для входящей, так и для исходящей почты:
```
smtp_tls_security_level = may
smtpd_tls_security_level = may
smtp_tls_note_starttls_offer = yes
smtpd_tls_key_file = /etc/ssl/private/server.key
smtpd_tls_cert_file = /etc/ssl/certs/server.crt
smtpd_tls_loglevel = 1
smtpd_tls_received_header = yes
myhostname = mail.yourdomain.com
```
7.  Начальная настройка postfix закончена. Выполните следующую команду для перезапуска сервиса postfix:
```
sudo /etc/init.d/postfix restart
```
## Настройка Dovecot SASL
1.  Чтобы разрешить Dovecot SASL, требуется установить пакет dovecot-common. Для этого из терминала введите следующее:
```
sudo apt-get install dovecot-common
```
2.  Далее потребуется отредактировать /etc/dovecot/dovecot.conf. В секции auth default снимите комментарий с опции socket listen и измените ее следующим образом:
```
mechanisms = plain login
socket listen {
    #master {
      # Master socket provides access to userdb information. It's typically
      # used to give Dovecot's local delivery agent access to userdb so it
      # can find mailbox locations.
      #path = /var/run/dovecot/auth-master
      #mode = 0600
      # Default user/group is the one who started dovecot-auth (root)
      #user = 
      #group = 
    #}
    client {
      # The client socket is generally safe to export to everyone. Typical use
      # is to export it to your SMTP server so it can do SMTP AUTH lookups
      # using it.
      path = /var/spool/postfix/private/auth-client
      mode = 0660
      user = postfix
      group = postfix
    }
  }
```
3.  После того, как Dovecot настроен, перезапустите его:
```
sudo /etc/init.d/dovecot restart
```
## Настройка OpenDKIM 
1. Если настройка OpenDKIM производится для сервера servername.yourdomain.com который отвечает за почту домена yourdomain.com, то необходимо убедиться что:
команда  `$ hostname -f; hostname; hostname -d `возвращает:
```
servername.yourdomain.com
servername
yourdomain.com
```

Если это не так, то необходимо настроить хост следующим образом:
  * Меняем hostname с помощью команды
  ```
  hostname servername
  ```
  * Меняем hostname в файле /etc/hostname:
  ```
  servername
  ```
  * Меняем host в файле /etc/hosts:
  ```
  1.1.1.1    servername.yourdomain.com  servername
  ```
2.  Устанавливаем opendkim
```
sudo apt install opendkim opendkim-tools
```
3.  Создадим набор ключей для сервера исходя из его имени.
```
sudo mkdir /etc/opendkim/
sudo opendkim-genkey -D /etc/opendkim/ -d $(hostname -d) -s $(hostname)
```
4.  Зададим корректные права на доступ к ключам и защитим их от случайной перезаписи.
```
sudo chgrp opendkim /etc/opendkim/*
sudo chmod g+r /etc/opendkim/*
sudo chown opendkim /etc/opendkim/*.private
sudo chmod go-rwx,a-w /etc/opendkim/*.private
sudo chmod a+r /etc/opendkim/*.txt
sudo chattr +i /etc/opendkim/*.txt /etc/opendkim/*.private
```
5.  Пропишем ключи в конфигурационных файлах.
```
sudo echo $(hostname -f | sed s/\\./._domainkey./) $(hostname -d):$(hostname):$(ls /etc/opendkim/*.private) | sudo tee -a /etc/opendkim/keytable
sudo echo $(hostname -d) $(hostname -f | sed s/\\./._domainkey./) | sudo tee -a /etc/opendkim/signingtable
```
6.  Запишем базовую конфигурацию для OpenDKIM включающую только добавление подписей (построчно вводим следубщие строчки).
```
sudo tee -a /etc/opendkim.conf  <<EOF
Canonicalization relaxed/relaxed
Mode s
KeyTable file:/etc/opendkim/keytable
SigningTable file:/etc/opendkim/signingtable
SoftwareHeader yes
Socket /var/spool/postfix/var/run/opendkim/opendkim.sock
PidFile /var/run/opendkim/opendkim.pid
UserID opendkim
EOF
```
7.  Дадим Postfix доступ к сокету OpenDKIM.
```
gpasswd -a postfix opendkim
```
8.  Настроим Postfix на использование OpenDKIM с учетом работы того в chroot.
```
sudo postconf -e 'milter_default_action=accept'
sudo postconf -e 'milter_protocol=2'
sudo postconf -e 'smtpd_milters=unix:/var/run/opendkim/opendkim.sock'
sudo postconf -e 'non_smtpd_milters=unix:/var/run/opendkim/opendkim.sock'
sudo echo SOCKET="local:/var/spool/postfix/var/run/opendkim/opendkim.sock" | sudo tee -a /etc/default/opendkim
sudo echo RUNDIR=/var/spool/postfix/var/run/opendkim | sudo tee -a /etc/default/opendkim
sudo mkdir -p /var/spool/postfix/var/run/opendkim
sudo chown opendkim:opendkim /var/spool/postfix/var/run/opendkim
```
9.  Postfix должен использовать TLS для общения с другими серверами, если возможно
```
sudo postconf -e 'smtp_tls_security_level=may'
```
10.  Перезапустим все задействованные службы.
```
sudo service opendkim restart
sudo service postfix reload
```
11.  Посмотрим публичный ключ и добавим его в DNS.
```
cat /etc/opendkim/*.txt
```
12.  Наконец, проверим что публичный ключ виден миру.
```
dig +short TXT $(hostname -f | sed s/\\./._domainkey./)
```
13.  Можно попросить весь интернет не принимать письма без DKIM-подписи с вашего домена. (необходимо добавить следующие DNS записи )
```
_adsp._domainkey   TXT   "dkim=all"
_dmarc             TXT   "v=DMARC1; p=reject"
```