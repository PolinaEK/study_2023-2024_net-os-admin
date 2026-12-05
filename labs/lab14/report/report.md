---
## Front matter
title: "Отчёт по лабораторной работе №14"
subtitle: "Отчет"
author: "Кичигина Полина Евгеньевна"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Приобретение навыков настройки доступа групп пользователей к общим ресурсам
по протоколу SMB.


# Последовательность выполнения работы

Настройка сервера Samba

1. На сервере установите необходимые пакеты:
dnf -y install samba samba-client cifs-utils
2. Создайте группу sambagroup для пользователей, которые будут работать с Samba-
сервером, и присвойте ей GID 1010:
groupadd -g 1010 sambagroup
3. Добавьте пользователя user к группе sambagroup (вместо user используйте ваш ло-
гин):
usermod -aG sambagroup user
4. Создайте общий каталог в файловой системе Linux, в который предполагается
монтировать разделяемые ресурсы:
mkdir -p /srv/sambashare
5. В файле конфигурации /etc/samba/smb.conf:
(a) измените параметр рабочей группы (вместо USER укажите имя (логин) вашего
пользователя):
[global]
workgroup = USER-NET
(b) в конце файла добавьте раздел с описанием общего доступа к разделяемому
ресурсу /srv/sambashare:
[sambashare]
comment = My Samba Share
path = /srv/sambashare
write list = @sambagroup
6. Убедитесь, что вы не сделали синтаксических ошибок в файле smb.conf, используя
команду:
testparm
7. Запустите демон Samba и посмотрите его статус:(рис. [-@fig:001]).

![Демон Samba](image/1.png){#fig:001 width=70%}

8. Для проверки наличия общего доступа попробуйте подключиться к серверу с помо-
щью smbclient:
smbclient -L //server
(при запросе пароля нажмите Enter для работы под анонимным пользователем).
9. Посмотрите файл конфигурации межсетевого экрана для Samba:
less /usr/lib/firewalld/services/samba.xml
10. Настройте межсетевой экран:
firewall-cmd --add-service=samba
firewall-cmd --add-service=samba --permanent
firewall-cmd --reload

11. Настройте права доступа для каталога с разделяемым ресурсом:
chgrp sambagroup /srv/sambashare
chmod g=rwx /srv/sambashare
12. Посмотрите контекст безопасности SELinux:
cd /srv
ls -Z
13. Настройте контекст безопасности SELinux для каталога с разделяемым ресурсом:
semanage fcontext -a -t samba_share_t "/srv/sambashare(/.*)?"
restorecon -vR /srv/sambashare
14. Проверьте, что контекст безопасности изменился:
cd /srv
ls -Z
15. Разрешите экспортировать разделяемые ресурсы для чтения и записи:
setsebool samba_export_all_rw 1
setsebool samba_export_all_rw 1 -P
16. Посмотрите UID вашего пользователя и в какие группы он включён:
id
17. Под вашим пользователем user попробуйте создать файл на разделяемом ресурсе
(вместо user используйте ваш логин):
cd /srv/sambashare
touch user@server.txt
18. Добавьте вашего пользователя user в базу пользователей Samba (вместо user ис-
пользуйте ваш логин):
smbpasswd -L -a user
(при запросе укажите пароль для SMB-пользователя, например, совпадающий с па-
ролем учётной записи вашего пользователя user).(рис. [-@fig:002]).

![Добавляем пользователя](image/2.png){#fig:002 width=70%}

Монтирование файловой системы Samba на клиенте

1. На клиенте установите необходимые пакеты1:
dnf -y install samba-client cifs-utils
2. На клиенте посмотрите файл конфигурации межсетевого экрана для клиента
Samba:
less /usr/lib/firewalld/services/samba-client.xml
3. На клиенте настройте межсетевой экран:
firewall-cmd --add-service=samba-client
firewall-cmd --add-service=samba-client --permanent
firewall-cmd --reload
4. На клиенте создайте группу sambagroup и добавьте в неё пользователя user (вместо
user используйте ваш логин):
groupadd -g 1010 sambagroup
usermod -aG sambagroup user
5. На клиенте в файле конфигурации /etc/samba/smb.conf измените параметр рабо-
чей группы:
[global]
workgroup = USER-NET
6. Для проверки наличия общего доступа попробуйте подключиться с клиента к сер-
веру с помощью smbclient:
smbclient -L //server
В отчёте укажите, под какой учётной записью вы просматриваете ресурсы сервера.
7. Подключитесь с клиента к серверу с помощью smbclient под учётной записью ва-
шего пользователя (вместо user используйте ваш логин):
smbclient -L //server -U user
В отчёте укажите, под какой учётной записью вы просматриваете ресурсы сервера.
1Модуль файловой системы cifs находится в пакете kernel-modules. Проверьте его наличие.
102 Лабораторная работа № 14
8. На клиенте создайте точку монтирования:
mkdir /mnt/samba
9. На клиенте получите доступ к общему ресурсу с помощью mount (вместо user_name
используйте ваш логин):
mount -o username=user_name,user,rw,uid=user_name,gid=sambagroup
//server/sambashare /mnt/samba↪
При появлении запроса пароля введите пароль SMB-пользователя.
10. Убедитесь, что user может записывать файлы на разделяемом ресурсе (вместо user
используйте ваш логин):
cd /mnt/samba
touch user@client.txt
11. Отмонтируйте каталог /mnt/samba:
umount /mnt/samba
12. Для настройки работы с Samba с помощью файла учётных данных:
(a) на клиенте создайте файл smbusers в каталоге /etc/samba/:
touch /etc/samba/smbusers
chmod 600 /etc/samba/smbusers
с содержанием следующего формата:
username=<username>
password=<password>
Например:
username=user
password=123456
(вместо user используйте ваш логин и SMB-пароль вашего пользователя).
(b) На клиенте в файле /etc/fstab добавьте следующую строку (вместо user_name
укажите ваш логин):
//server/sambashare /mnt/samba cifs
user,rw,uid=user_name,gid=sambagroup,
credentials=/etc/samba/smbusers,_netdev 0 0
↪
↪
(c) Подмонтируйте общий ресурс:
mount -a
13. Убедившись, что ресурс монтируется, вы можете перезагрузить клиента для про-
верки, что ресурс монтируется и после перезагрузки, а у пользователя есть доступ
к разделяемым ресурсам. (рис. [-@fig:003]).

![Монтирование Samba на клиенте](image/3.png){#fig:003 width=70%}

Внесение изменений в настройки внутреннего
окружения виртуальных машин

1. На виртуальной машине server перейдите в каталог для внесения изменений
в настройки внутреннего окружения /vagrant/provision/server/, создайте в нём
каталог smb, в который поместите в соответствующие подкаталоги конфигурацион-
ные файлы:
cd /vagrant/provision/server
mkdir -p /vagrant/provision/server/smb/etc/samba
cp -R /etc/samba/smb.conf /vagrant/provision/server/smb/etc/samba/
2. В каталоге /vagrant/provision/server создайте исполняемый файл smb.sh:
cd /vagrant/provision/server
touch smb.sh
chmod +x smb.sh
Открыв его на редактирование, пропишите в нём следующий скрипт (вместо user
укажите свой логин)(рис. [-@fig:004]).

![Изменения на сервере](image/4.png){#fig:004 width=70%}

3. На виртуальной машине client перейдите в каталог для внесения изменений
в настройки внутреннего окружения /vagrant/provision/client/, создайте в нём
каталог smb, в который поместите в соответствующие подкаталоги конфигурацион-
ные файлы:
cd /vagrant/provision/client
mkdir -p /vagrant/provision/client/smb/etc/samba
cp -R /etc/samba/smb.conf /vagrant/provision/client/smb/etc/samba/
cp -R /etc/samba/smbusers /vagrant/provision/client/smb/etc/samba/
4. В каталоге /vagrant/provision/client создайте исполняемый файл smb.sh:
cd /vagrant/provision/client
touch smb.sh
chmod +x smb.sh
Открыв его на редактирование, пропишите в нём следующий скрипт (вместо user
укажите свой логин)(рис. [-@fig:005]).

![Изменения на клиенте](image/5.png){#fig:005 width=70%}

5. Для отработки созданных скриптов во время загрузки виртуальных машин server
и client в конфигурационном файле Vagrantfile необходимо добавить в соответ-
ствующих разделах конфигураций для сервера и клиента.

# Выводы

Мы приобрели навыки настройки доступа групп пользователей к общим ресурсам
по протоколу SMB.

# Ответы на контрольные вопросы:

1. `[data]` + `path = /data` + `read only = no` (или `writable = yes`).
2. В секции ресурса указать `read only = no` (или `writable = yes`), при этом права файловой системы Linux также должны разрешать запись.
3. Использовать `write list = @имя_группы` (или `valid users = @имя_группы` для ограничения доступа, `write list` для права записи).
4. `samba_enable_home_dirs`.
5. `hosts allow = 192.168.10.0/24` (можно также добавить `hosts deny = ALL`).
6. `pdbedit -L` (или `pdbedit -w -L`).
7. Пользователю нужно выполнить `cifscreds add -u имя_пользователя SMB server_name`, чтобы добавить свои учётные данные в связку ключей ядра.
8. При монтировании использовать опцию `multiuser`, а в `credentials` указать `alice` (или другую учётную запись с минимальными правами); обычные пользователи затем используют `cifscreds` для добавления собственных учётных данных.
9. Использовать файл учётных данных (например, `credentials=/etc/samba/smbusers`), установить для него права `600`, чтобы другие пользователи не могли прочитать его содержимое.
10. `smbclient -L //server` (или `smbclient -L //IP_сервера`).
