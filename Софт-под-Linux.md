Кабель PL2303 определяется ядром, и видется в `lsusb` как 

> ID 067b:2303 Prolific Technology, Inc. PL2303 Serial Port / Mobile Phone Data Cable

и становится доступен как COM-порт в /dev/ttyUSB0

wine автоматически создаёт симлинки в ~/wine/.dosdevices. Чтобы найти нужный COM-port, выполните `ls -l ~/.wine/dosdevices|grep ttyUSB`
Можно задать конкретный порт, создав ключ например `COM1` со значением `/dev/ttyUSB0`

<img alt="Вот этот клю нужно создать в wine regedit:  HKEY_LOCAL_MACHINE\Software\Wine\Ports COM1 /dev/ttyUSB0" src="https://github.com/user-attachments/assets/3ff0aa6b-011c-484e-ad3f-f833ab8302ba" />

[Web-Tools](https://siepatch.dev/web-tools/) работает с PL2303 для снятия скриншотов и дампов памяти.

В случае ошибки проверьте права на /dev/ttyUSB0. Возможно необходимо сделать `sudo chmod 666 /dev/ttyUSB0`. Чтобы работало постоянно, добавить пользователя в группу uucp и перелогиниться `sudo usermod -a -G uucp username`.


PapuaUtils работает в wine:
<img alt="Скриншот PapuaUtils" src="https://github.com/user-attachments/assets/15c47dd8-4b98-4175-affb-95c8ade26120" />
Joker работает в wine:
<img alt="Joker в wine" src="https://github.com/user-attachments/assets/ffad9962-a10b-49f3-86e0-654daf542744" />
V_Klay работает в wine:
<img alt="V_Klay running in wine" src="https://github.com/user-attachments/assets/d245f348-126e-48c2-9a6b-9b8e157bb702" />
WinSwup работает в wine:
<img alt="image" src="https://github.com/user-attachments/assets/66f7a7cf-8021-4068-aba9-4ab5bdc40861" />

SiMoCo и VSFE работают в wine