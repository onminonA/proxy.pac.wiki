# RU - [EN](https://github.com/onminonA/proxy.pac/wiki/#en---ru)

## Как использовать PAC-файл.

<br>

### Firefox:

Должен быть установлен локальный прокcи (127.0.0.1 порт 1080).

* **"Настройки"** -> **"Основные"** -> прокрутить вниз до **"Настройки сети"** -> **"Настроить"** -> выбрать параметр **"URL автоматической настройки прокси"** -> вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"OK"**.

<br>

<img width="751" height="813" alt="firefox" src="https://github.com/user-attachments/assets/a784297b-23f2-41c5-a864-504ec4e1ca52" />
<br>
<br>

Это работает.

>Запуск браузера, первичная загрузка/принудительное обновление PAC-файла, в редких случаях может **временно нарушить доступность всех сайтов в браузере до нескольких минут** (из-за большого объёма данных).

<br>
<br>
<br>

### Системный прокси Windows:
Должен быть установлен локальный прокcи (127.0.0.1 порт 1080).
> Маршрутизация трафика по каналам применяется для всей системы и установленных программ (если в настройках программ не указан иной прокси).

#### Для Windows 10 ([для Windows 11](https://github.com/onminonA/proxy.pac/wiki/#%D0%B4%D0%BB%D1%8F-windows-11-%D0%B4%D0%BB%D1%8F-windows-10)):

* **"Параметры"** -> **"Сеть и Интернет"** -> **"Прокси-сервер"** -> _**включить**_ параметр **"Использовать сценарий настройки"** -> в поле **"Адрес сценария"** вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"Сохранить"**. 

<br>

![MS_System_Proxy](https://github.com/user-attachments/assets/e5ef9bb7-693e-47c5-8749-61875154c020)
<br>

Это работает.

<br>
<br>

#### Для Windows 11 ([для Windows 10](https://github.com/onminonA/proxy.pac/wiki/#%D0%B4%D0%BB%D1%8F-windows-10-%D0%B4%D0%BB%D1%8F-windows-11)):

* **"Параметры"** -> **"Сеть и Интернет"** -> **"Прокси-сервер"** -> в пункте **"Использовать сценарий настройки"** выбрать **"Настройка"** -> _**включить**_ параметр **"Использовать сценарий настройки"** -> в поле **"Адрес сценария"** вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"Сохранить"**.

<br>

<img width="804" height="712" alt="win11" src="https://github.com/user-attachments/assets/be814e5a-a824-4e38-b814-25c75aad8979" />
<br>
<br>

Это работает.

<br>
<br>
<br>

### Shadowsocks:

* В трее нажать правой кнопкой мыши на Shadowsocks -> **"Сценарий настройки (PAC)"** -> выбрать **"Удаленный PAC"**.

![Shadowsocks](https://github.com/onminonA/proxy.pac/assets/162370565/999fe3aa-c014-4373-83a0-f93bfb1b7302)

<br>

* В трее нажать правой кнопкой мыши на Shadowsocks -> **"Сценарий настройки (PAC)"** -> выбрать **"Редактировать URL удаленного PAC..."** -> вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"OK"**.

<img width="353" height="150" alt="shadowsocks2" src="https://github.com/user-attachments/assets/b261b6ea-0ac5-43f7-9c2f-9ef2f94c1428" />

<br>

* В трее нажать правой кнопкой мыши на Shadowsocks -> **"Системный прокси-сервер"** -> выбрать **"Сценарий настройки (PAC)"**.

![Shadowsocks3](https://github.com/onminonA/proxy.pac/assets/162370565/7931da15-5a62-4ca7-a8da-abfb6248bd0d)

Это работает.

<br>

---

<br>
<br>
<br>



# EN - [RU](https://github.com/onminonA/proxy.pac/wiki/#ru---en)

## How to use PAC file.

<br>

### Firefox:

Need installed local proxy (127.0.0.1 port 1080).

* **"Settings"** -> **"General"** -> scroll down to **"Network Settings"** -> **"Settings"** -> choose the parameter **"Automatic proxy configuration URL"** -> paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"OK"**.

<br>

<img width="751" height="813" alt="firefox_2" src="https://github.com/user-attachments/assets/60c7ecca-858b-40cf-aa7f-e06dfc811b01" />
<br>
<br>

It works.

>Launching the browser, the initial download/forced update of the PAC file, in rare cases can **temporarily disrupt the availability of all sites in the browser for up to few minutes** (due to the large amount of data).

<br>
<br>
<br>

### System Proxy Windows:
Need installed local proxy (127.0.0.1 port 1080).
> Routing traffic by channels is used for the entire system and installed applications (unless another proxy is specified in the application settings).

#### For Windows 10 ([for Windows 11](https://github.com/onminonA/proxy.pac/wiki/#for-windows-11-for-windows-10)):

* **"Settings"** -> **"Network & Internet"** -> **"Proxy"** -> **"Use setup script"** parameter _**On**_ -> to the line **"Script address"** paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"Save"**. 

<br>

![MS_System_Proxy2](https://github.com/user-attachments/assets/2e3399af-2e07-40a4-bb26-19fb3f848d69)
<br>

It works.

<br>


#### For Windows 11 ([for Windows 10](https://github.com/onminonA/proxy.pac/wiki/#for-windows-10-for-windows-11)):

* **"Settings"** -> **"Network & Internet"** -> **"Proxy"** -> in item **"Use setup script"** choose **"Set up"** -> **"Use setup script"** parameter _**On**_ -> to the line **"Script address"** paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"Save"**.

<br>

<img width="804" height="712" alt="win11_2" src="https://github.com/user-attachments/assets/7681e501-01b0-4c54-ae12-7081b91807fa" />
<br>
<br>

It works.

<br>
<br>
<br>

### Shadowsocks:

* In tray click right button mouse on Shadowsocks -> **"PAC"** -> choose **"Online PAC"**.

![Shadowsocks4](https://github.com/onminonA/proxy.pac/assets/162370565/33a0abf9-8dd8-4b2f-b207-22b0fb512fc5)

<br>

* In tray click right button mouse on Shadowsocks -> **"PAC"** -> choose **"Edit Online PAC URL..."** -> paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_without_domains.pac -> **"OK"**.

<img width="353" height="150" alt="shadowsocks5" src="https://github.com/user-attachments/assets/eef6fdeb-2d44-4867-b18f-c6fa1329db0b" />


<br>

* In tray click right button mouse on Shadowsocks -> **"System Proxy"** -> choose **"PAC"**.

![Shadowsocks6](https://github.com/onminonA/proxy.pac/assets/162370565/66a697c9-4451-460d-899e-b5093c7540b4)

It works.

<br>

---

<br>
