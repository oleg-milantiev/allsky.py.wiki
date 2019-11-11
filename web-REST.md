[Главная](Home) - REST интерфейс

# REST интерфейс проекта

Для расширения возможностей существующего веб-интерфейса создан и развивается REST интерфейс. Он позволяет получать данные с комплекса в машиночитаемом виде. Сейчас реализован вывод в JSON по нескольким endpoint.

Все endpoint расположены в http://сайт/REST/ .
Ответы всех endpoint укладываются в два шаблона.
Удачный ответ: {"success":true,"data":....}
Ошибка: {"success":false,"message":"Описание ошибки"}

## Сенсоры
### GET http://сайт/REST/sensor/
**Список доступных сенсоров.**

_Пример ответа:_ {"success":true,"data":{"temperature":[0,1],"humidity":[0,1],"pressure":[0,1],"ccd-exposure":[0],"ccd-average":[0]}}

### GET http://сайт/REST/sensor/last.php?type=temperature&channel=0
**Последние (скорее всего, текущие) данные по конкретному сенсору.**

_Пример ответа:_ {"success":true,"data":{"date":"1573482423","value":"12.32917"}}

_Пример ошибки:_ {"success":false,"message":"Нет данных по заданному типу и каналу"}

### GET http://сайт/REST/sensor/last.php
**Последние (скорее всего, текущие) данные по всем доступным сенсорам.**

_Пример ответа:_ {"success":true,"data":[{"type":"temperature","channel":0,"date":1573482722,"val":11.541718},{"type":"temperature","channel":1,"date":1573482724,"val":7.609766},{"type":"humidity","channel":0,"date":1573482722,"val":43.384306},{"type":"humidity","channel":1,"date":1573482724,"val":89.268981},{"type":"pressure","channel":0,"date":1573482722,"val":743.16527},{"type":"pressure","channel":1,"date":1573482724,"val":745.467174},{"type":"ccd-exposure","channel":0,"date":1573482723,"val":0.699032},{"type":"ccd-average","channel":0,"date":1573482723,"val":85.094488}]}

Перечисляются все сенсоры и все каналы. По каждому даётся дата/время в виде unix timestamp. Значение (double).