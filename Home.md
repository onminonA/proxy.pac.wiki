# RU - [EN](https://github.com/onminonA/proxy.pac/wiki#en---ru)

## Как использовать PAC-файл.

<br>

### Firefox:

Должен быть установлен локальный прокcи (127.0.0.1 порт 1080).

* **"Настройки"** -> пункт **"Приватность и защита"** -> прокрутить вниз до **"Безопасность подключения и ПО"** -> **"Настройки прокси"** -> выбрать параметр **"URL автоматической настройки прокси"** -> вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (с проксированием видеопотока YouTube) или https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"OK"**.

<br>

![Firefox_ru](https://github.com/user-attachments/assets/e6ee7479-7e2b-4f3a-b137-ac4fd640c768)
<br>

Это работает.

>Запуск браузера, первичная загрузка/принудительное обновление PAC-файла, в редких случаях может **временно нарушить доступность всех сайтов в браузере до нескольких минут** (из-за большого объёма данных).

<br>
<br>
<br>

### Системный прокси Windows:
Должен быть установлен локальный прокcи (127.0.0.1 порт 1080).
> Маршрутизация трафика по каналам применяется для всей системы и установленных программ (если в настройках программ не указан иной прокси).

#### Для Windows 10 ([для Windows 11](https://github.com/onminonA/proxy.pac/wiki#%D0%B4%D0%BB%D1%8F-windows-11-%D0%B4%D0%BB%D1%8F-windows-10)):

* **"Параметры"** -> **"Сеть и Интернет"** -> **"Прокси-сервер"** -> _**включить**_ параметр **"Использовать сценарий настройки"** -> в поле **"Адрес сценария"** вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (с проксированием видеопотока YouTube) или https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"Сохранить"**. 

<br>

![MS_System_Proxy](https://github.com/user-attachments/assets/e5ef9bb7-693e-47c5-8749-61875154c020)
<br>

Это работает.

<br>
<br>

#### Для Windows 11 ([для Windows 10](https://github.com/onminonA/proxy.pac/wiki#%D0%B4%D0%BB%D1%8F-windows-10-%D0%B4%D0%BB%D1%8F-windows-11)):

* **"Параметры"** -> **"Сеть и Интернет"** -> **"Прокси-сервер"** -> в пункте **"Использовать сценарий настройки"** выбрать **"Настройка"** -> _**включить**_ параметр **"Использовать сценарий настройки"** -> в поле **"Адрес сценария"** вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (с проксированием видеопотока YouTube) или https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"Сохранить"**.

<br>

![Win11ru](https://github.com/user-attachments/assets/de8087e9-14c3-41ce-be47-e03010377751)
<br>

Это работает.

<br>
<br>
<br>

### Shadowsocks:

* В трее нажать правой кнопкой мыши на Shadowsocks -> **"Сценарий настройки (PAC)"** -> выбрать **"Удаленный PAC"**.

![Shadowsocks](https://github.com/onminonA/proxy.pac/assets/162370565/999fe3aa-c014-4373-83a0-f93bfb1b7302)

<br>

* В трее нажать правой кнопкой мыши на Shadowsocks -> **"Сценарий настройки (PAC)"** -> выбрать **"Редактировать URL удаленного PAC..."** -> вставить URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (с проксированием видеопотока YouTube) или https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"OK"**.

![Shadowsocks2](https://github.com/user-attachments/assets/d8c60a3a-c983-43d1-8243-16396b0978c9)

<br>

* В трее нажать правой кнопкой мыши на Shadowsocks -> **"Системный прокси-сервер"** -> выбрать **"Сценарий настройки (PAC)"**.

![Shadowsocks3](https://github.com/onminonA/proxy.pac/assets/162370565/7931da15-5a62-4ca7-a8da-abfb6248bd0d)
<br>

Это работает.

<br>

---

<br>
<br>
<br>



# EN - [RU](https://github.com/onminonA/proxy.pac/wiki#ru---en)

## How to use PAC file.

<br>

### Firefox:

Need installed local proxy (127.0.0.1 port 1080).

* **"Settings"** -> **"Privacy and security"** section -> scroll down to **"Connection and software security"** -> **"Proxy settings"** -> choose the parameter **"Automatic proxy configuration URL"** -> paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (for proxying the YouTube video stream) or https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"OK"**.

<br>

![Firefox_en](https://github.com/user-attachments/assets/de162dee-b23f-4263-97c9-4a8b9be65aec)
<br>

It works.

>Launching the browser, the initial download/forced update of the PAC file, in rare cases can **temporarily disrupt the availability of all sites in the browser for up to few minutes** (due to the large amount of data).

<br>
<br>
<br>

### System Proxy Windows:
Need installed local proxy (127.0.0.1 port 1080).
> Routing traffic by channels is used for the entire system and installed applications (unless another proxy is specified in the application settings).

#### For Windows 10 ([for Windows 11](https://github.com/onminonA/proxy.pac/wiki#for-windows-11-for-windows-10)):

* **"Settings"** -> **"Network & Internet"** -> **"Proxy"** -> **"Use setup script"** parameter _**On**_ -> to the line **"Script address"** paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (for proxying the YouTube video stream) or https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"Save"**. 

<br>

![MS_System_Proxy2](https://github.com/user-attachments/assets/2e3399af-2e07-40a4-bb26-19fb3f848d69)
<br>

It works.

<br>
<br>


#### For Windows 11 ([for Windows 10](https://github.com/onminonA/proxy.pac/wiki#for-windows-10-for-windows-11)):

* **"Settings"** -> **"Network & Internet"** -> **"Proxy"** -> in item **"Use setup script"** choose **"Set up"** -> **"Use setup script"** parameter _**On**_ -> to the line **"Script address"** paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (for proxying the YouTube video stream) or https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"Save"**.

<br>

![Win11en](https://github.com/user-attachments/assets/745ec876-d2af-4a2c-9ba2-6c3421991482)
<br>

It works.

<br>
<br>
<br>

### Shadowsocks:

* In tray click right button mouse on Shadowsocks -> **"PAC"** -> choose **"Online PAC"**.

![Shadowsocks4](https://github.com/onminonA/proxy.pac/assets/162370565/33a0abf9-8dd8-4b2f-b207-22b0fb512fc5)

<br>

* In tray click right button mouse on Shadowsocks -> **"PAC"** -> choose **"Edit Online PAC URL..."** -> paste URL: https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy_yt.pac (for proxying the YouTube video stream) or https://raw.githubusercontent.com/onminonA/proxy.pac/main/proxy.pac -> **"OK"**.

![Shadowsocks5](https://github.com/user-attachments/assets/5fa550f7-04b2-41b8-b24a-e8e3c3c5386d)

<br>

* In tray click right button mouse on Shadowsocks -> **"System Proxy"** -> choose **"PAC"**.

![Shadowsocks6](https://github.com/onminonA/proxy.pac/assets/162370565/66a697c9-4451-460d-899e-b5093c7540b4)
<br>

It works.

<br>

---

<br>
