
[Web-Tools](https://siepatch.dev/web-tools/) работает с PL2303 для снятия скриншотов и дампов памяти. PL2303 определяется как /dev/ttyUSB0. 

В случае ошибки проверьте права на /dev/ttyUSB0. Возможно необходимо сделать `sudo chmod 666 /dev/ttyUSB0` и/или `sudo usermod -a -G uucp username`.