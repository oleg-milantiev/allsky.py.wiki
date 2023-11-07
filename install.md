[Главная](Home) - установка

# Установка

Установка простая:
- ставим операционку. Подойдёт любой linux, 64 бит. Но установщик заточен (tbd и протестирован!) под Debian, Raspbian, Armbian, Ubuntu;
- качаем install.sh, например, командой
wget https://github.com/oleg-milantiev/allsky.py/raw/master/install.sh
- запускаем install.sh

На Raspberry ставим Raspbian отсюда: https://www.raspberrypi.org/downloads/raspbian/

На апельсина (orange pi) ставим Armbian отсюда: https://www.armbian.com/download/ (выбери свою плату)

TBD кино про установку через install.sh

Если интересно, установщик делает:
- обновляет репо командой apt update;
- ставит пару нужных ему (установщику) пакетов (git и dialog);
- удаляет установленный системный docker, ставит свежий из их репо;
- клонирует код из github в /opt/allsky.py;
- TBD определяет или даёт выбрать камеру, нужна ли YOLO;
- качает все нужные docker образы из hub.docker.com;
- TBD прописывает стартовый скрипт (настройка реле, в основном);
- запускает docker compose. В нём уже всё нужное.

## I2C, SPI датчики
Чтобы пользоваться I2C и / или SPI датчиками, необходимо включить эти шины в настройках операционки.

Малина, Raspbian - raspi-config -> Interface Options -> i2c*, spi*
Апельсин, Armbian - armbian-config -> System -> Hardware -> i2c*, spi*