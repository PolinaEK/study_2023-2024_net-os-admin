---
## Front matter
title: "Отчёт по лабораторной работе №15"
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

Получение навыков по работе с журналами системных событий.

# Задание

1. Настройте сервер сетевого журналирования событий.
2. Настройте клиент для передачи системных сообщений в сетевой журнал на сервере.
3. Просмотрите журналы системных событий с помощью нескольких программ. При наличии сообщений о некорректной работе сервисов исправьте ошибки в настройках соответствующих служб.
4. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сетевого сервера журналирования.

# Последовательность выполнения работы

Настройка сервера сетевого журнала

1. На сервере создайте файл конфигурации сетевого хранения журналов.
2. В файле конфигурации /etc/rsyslog.d/netlog-server.conf включите приём запи-
сей журнала по TCP-порту 514(рис. [-@fig:001]).

![Включаем прием записей](image/1.png){#fig:001 width=70%}

3. Перезапустите службу rsyslog и посмотрите, какие порты, связанные с rsyslog,
прослушиваются.
4. На сервере настройте межсетевой экран для приёма сообщений по TCP-порту 514(рис. [-@fig:002]).

![Настройка экрана](image/2.png){#fig:002 width=70%}

Настройка клиента сетевого журнала

1. На клиенте создайте файл конфигурации сетевого хранения журналов.
2. На клиенте в файле конфигурации /etc/rsyslog.d/netlog-client.conf включите
перенаправление сообщений журнала на 514 TCP-порт сервера (вместо user укажи-
те свой логин).
3. Перезапустите службу rsyslog(рис. [-@fig:003]).

![Настройка клиента сетевого журнала](image/3.png){#fig:003 width=70%}

Просмотр журнала

1. На сервере просмотрите один из файлов журнала
tail -f /var/log/messages
Обратите внимание на имя хоста и другие сообщения о работе сервисов. При нали-
чии сообщений о некорректной работе сервисов исправьте ошибки в настройках
соответствующих служб.
2. На сервере под пользователем user (вместо user укажите свой логин) запустите
графическую программу для просмотра журналов:
gnome-system-monitor
3. На сервере установите просмотрщик журналов системных сообщений lnav или его
аналог:
dnf -y install lnav
4. Просмотрите логи с помощью lnav или его аналога:
lnav
Просмотрите записи с сервера и клиента.(рис. [-@fig:004]).

![Смотрим логи](image/4.png){#fig:004 width=70%}

Внесение изменений в настройки внутреннего
окружения виртуальных машин

1. На виртуальной машине server перейдите в каталог для внесения изменений
в настройки внутреннего окружения /vagrant/provision/server/, создайте в нём
каталог netlog, в который поместите в соответствующие подкаталоги конфигура-
ционные файлы.
2. В каталоге /vagrant/provision/server создайте исполняемый файл netlog.sh.
Открыв его на редактирование, пропишите в нём следующий скрипт(рис. [-@fig:005]).

![Изменения на сервере](image/5.png){#fig:005 width=70%}

3. На виртуальной машине client перейдите в каталог для внесения изменений
в настройки внутреннего окружения /vagrant/provision/client/, создайте в нём
каталог nentlog, в который поместите в соответствующие подкаталоги конфигура-
ционные файлы.
4. В каталоге /vagrant/provision/client создайте исполняемый файл netlog.sh.
Открыв его на редактирование, пропишите в нём следующий скрипт(рис. [-@fig:006]).

![Изменения на клиенте](image/6.png){#fig:006 width=70%}

5. Для отработки созданных скриптов во время загрузки виртуальных машин server
и client в конфигурационном файле Vagrantfile необходимо добавить в соответ-
ствующих разделах конфигураций для сервера и клиента.

# Выводы

Мы приобрели навыки по работе с журналами системных событий.

# Ответы на контрольные вопросы:

1. `imjournal`.
2. `imuxsock`.
3. `$OmitLocalLogging on`.
4. `/etc/systemd/journald.conf`.
5. `ForwardToSyslog`.
6. `imfile`.
7. `ommysql`.
8. `module(load="imtcp")` и `input(type="imtcp" port="514")`.
9. `sudo firewall-cmd --permanent --add-port=514/tcp` и `sudo firewall-cmd --reload`.
