[Главная](Home) - установка

# Установка

*ВНИМАНИЕ!!!*
Пока что это черновик документа. С каждым новым развёртыванием дописываю и упрощаю его.
Используйте этот текст как ориентир, не как чёткое руководство к действию.

## Ось

### Raspberry Pi
На Raspberry ставим Raspbian отсюда: https://www.raspberrypi.org/downloads/raspbian/

### Orange Pi
На апельсина ставим Armbian отсюда: https://www.armbian.com/download/ (выбери свою плату)

### Tinkerboard / S
На этом мини-компе так же ставим Armbian отсюда: https://www.armbian.com/tinkerboard/

## Софт

Использую INDI, хоть не все его любят. Потому как это правильно - использовать абстракцию для общения с любой камерой

1. armbian на Tinkerboard / S и Orange Pi
- Первый вход root / 1234
- Предлагает создать пользователя. Лучше создать. Просто так не отстанет :)

2. Обновить и установить нужные пакеты из армбианной кучи
- apt update
- apt upgrade

- apt install mc supervisor fontconfig-config fonts-dejavu-core libcairo2 libcfitsio5 libfontconfig1 libfreetype6 libgsl2 libjpeg62-turbo libnova-0.16-0 libogg0 libpixman-1-0 libtheora0 libusb-1.0-0-dev libx11-6 libx11-data libxau6 libxcb-render0 libxcb-shm0 libxcb1 libxdmcp6 libxext6 libxrender1 python3-pip python3-dev python3-setuptools libopencv-dev swig libnova-dev libcfitsio-dev mariadb-server php-mysql i2c-tools python3-mysql.connector python3-pil apache2 ntpdate python3-numpy python3-astropy php gearman ffmpeg indi-bin

Armbian 19.11.3 поругался, что у него в apt нет python3-mysql.connector. Так что установил его через pip3 install mysql-connector-python

3. Скачать и установить INDI сервер и драйвер камеры

В п.2. уже поставили indi-bin через apt install. Однако, если нужного драйвера (например, starlight = sx) не оказалось, то (для raspberry) придётся ставить его из Raspberry INDI репо: https://indilib.org/download/raspberry-pi/category/6-raspberry-pi.html
- wget -O - https://www.astroberry.io/repo/key | apt add -
- echo 'deb https://www.astroberry.io/repo/ buster main' > /etc/apt/sources.list.d/astroberry.list
- apt update
- apt install indi-sx

Для Orange только из исходников: https://indilib.org/forum/general/210-howto-building-latest-libindi-ekos.html

4. Установить нужные для python модули (библиотеки)
- python3 -m pip install pyindi-client opencv-python

5. Скачать код проекта
- cd /opt
- git clone https://github.com/oleg-milantiev/allsky.py.git
- cd allsky.py
- chown www-data config.py.json

6. Запустить INDI сервер с нужной камерой
- cp /opt/allsky.py/etc/init.d/indi /etc/init.d
- ln -s /etc/init.d/indi /etc/rc2.d/S90indi
- редактировать /etc/init.d/indi, строка 11 - вписать свою камеру (indi_asi_ccd - любая ZWO ASI, indi_qhy_ccd - любая QHY, ...)
- /etc/init.d/indi start

6. Запустить Apache, MySQL и создать структуру базы
- systemctl enable apache2
- systemctl start apache2
- cp -r /opt/allsky.py/var-www-html/* /var/www/html
- rm -f /var/www/html/index.html

- корректная timezone (armbian)
  - apt install git dialog
  - mkdir /root/install
  - cd /root/install
  - git clone https://github.com/armbian/config.git
  - cd config
  - ./debian-config -> personal -> timezone -> Europe -> Moscow
  - systemctl restart apache2

- systemctl enable mariadb
- systemctl start mariadb
- mysqladmin password master
- mysql -pmaster < /opt/allsky.py/db.sql

7. Запустить allsky.py демона под управлением супердемона! :)
- cp /opt/allsky.py/etc/supervisor/conf.d/* /etc/supervisor/conf.d/
- systemctl enable supervisor
- systemctl start supervisor

8. Запустить INDI-сервер камеры.
- cp /opt/allsky.py/etc/init.d/indi /etc/init.d/
- ln -s /etc/init.d/indi /etc/rc2.d/S90indi

- отредактировать /etc/init.d/indi - вписать название драйвера своей камеры в 11 строку. Пример строки:
  - для ZWO: SCRIPT="indiserver -v indi_asi_ccd"
  - для QHY: SCRIPT="indiserver -v indi_qhy_ccd"
  - для Starlight: SCRIPT="indiserver -v indi_sx_ccd"

- /etc/init.d/indi start

9. Настройка BME280
- cat /opt/allsky.py/etc/modules >> /etc/modules
- cat /opt/allsky.py/etc/crontab >> /etc/crontab
- raspi-config , Interfacing Options, I2C, Enable
- перезагрузка (reboot)
- проверка i2cdetect -y 1 - должна показывать 76 или 77 в числе остальных прочерков

10. Настройка АЦП ADS1115
- cd /opt/allsky.py
- pip3 install Adafruit_ADS1x15 Adafruit_Python_PureIO.git Adafruit_Python_GPIO.git. Но иногда может не прокатить. Поэтому я добавил эти три библиотеки в /opt/allsky.py/ads1115

11. Синхронизация времени
- systemctl stop ntp
- systemctl disable ntp
- ntpdate pool.ntp.org
- ещё в кроне ntpdate уже (скопировано в п.9.)

Возможно, не понадобится, если используется chrony

12. Настройка реле (в т.ч. обогрева)
- cat /etc/rc.local | grep -v "exit 0" > /etc/rc.local.new
- cat /opt/allsky.py/etc/rc.local >> /etc/rc.local.new
- cat /etc/rc.local.new > /etc/rc.local
- rm -f /etc/rc.local.new
- usermod -a -G gpio www-data
- ls -n /etc/rc.local /etc/rc2.d/S99local

13. OpenCV-python3
Большая заморчока, но к питону 3 не во всех дистрибутивах есть готовый пакет opencv-python. Поэтому:
- качаем сырцы релиза: https://github.com/opencv/opencv/releases
- собираем и ставим по похожему описанию: https://www.pyimagesearch.com/2015/07/20/install-opencv-3-0-and-python-3-4-on-ubuntu/
  - apt install build-essential cmake git pkg-config libjpeg-dev libtiff5-dev libpng-dev
  - cd /root/install
  - wget https://github.com/opencv/opencv/archive/4.1.0.tar.gz
  - tar xzf 4.1.0.tar.gz
  - rm -f 4.1.0.tar.gz
  - cd opencv-xxxxx
  - mkdir build; cd build
  - cmake ..
  - make -j4
  - make install

14. Генерация видео по запросу
- запускаем германа и в автозапуск его:
  - systemctl enable gearman-job-server
  - systemctl start gearman-job-server
- запуск воркера из-под супервизора. Уже, копированием etc/supervisor/conf.d/video.conf в /etc...