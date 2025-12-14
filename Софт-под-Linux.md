Кабель PL2303 определяется ядром, и видется в `lsusb` как 

> ID 067b:2303 Prolific Technology, Inc. PL2303 Serial Port / Mobile Phone Data Cable

и становится доступен как COM-порт в /dev/ttyUSB0

[Web-Tools](https://siepatch.dev/web-tools/) работает с PL2303 для снятия скриншотов и дампов памяти.

В случае ошибки проверьте права на /dev/ttyUSB0. Возможно необходимо сделать `sudo chmod 666 /dev/ttyUSB0` и/или `sudo usermod -a -G uucp username`.


PapuaUtils работает в wine. wine автоматически создаёт симлинки в ~/wine/.dosdevices. Чтобы найти нужный COM-port, выполните `ls -l ~/.wine/dosdevices|grep ttyUSB`

<img width="960" height="582" alt="image" src="https://github.com/user-attachments/assets/15c47dd8-4b98-4175-affb-95c8ade26120" />
