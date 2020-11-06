# Hardware and firmware development for Ebyte E72-2G4M20S1E module

Модуль Ebyte ([E72-2G4M20S1E](https://aliexpress.ru/item/1005001265532720.html)) - первый доступный для DIY модуль на основе нового чипа cc2652p. 

До этого Ebyte выпускал модули на cc1352p ([E79-400DM2005S](https://github.com/egony/MODKAM-STICK-V3/wiki#%D0%91%D0%BE%D0%BD%D1%83%D1%81-%D0%A1%D1%82%D0%B8%D0%BA-%D0%BD%D0%B0-cc1352-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-ebyte-e79) и E79-900DM2005S), но в них усилитель был подключен НЕ к тракту 2.4ГГц. Кроме того, тракт 2.4ГГц работал только со внутренней (pcb) антенной, которая неудачно расположена.

Модуль E72-2G4M20S1E тоже использует антенну на плате, но к этой антенне можно подпаять SMA разьем, перерезав часть соединений.

Из особенностей этого модуля - он использует настройки генератора и RF-Switch, не совместимые с прошивками для Launchpad от [Koenkk](https://github.com/Koenkk). 

Ниже представлены устройства (ZigBee координаторы) на базе этих модулей.

Размеры и тип компонентов те же, что и в стике v3:
- C1,2 - b-case.
- C3,4 - 0805 
- R1-3 - 0805
- LED1 - green, LED2 - red.
- Buttons 3*4mm.
- Толщина PCB - 1.6mm.

## Плата в форм-факторе [стика v3](https://github.com/egony/MODKAM-STICK-V3/wiki).

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E.jpg)

Контуры плат, типоразмеры элементов и посадочные места разьемов аналогичны [стику v3](https://github.com/egony/MODKAM-STICK-V3/wiki) (т.е. корпус от v3 подходит).

Для работы со внешней антенной предполагается перерезание дорожек встроенной антенны и подпаивание к ним кабеля для соединения с SMA разьемом. Но, конечно, можно не распаивать SMA и использовать встроенную антенну.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_sch.png)

Возможно использование как USB-A, так и Micro-USB.

В устройстве использован USB-UART чип CH340C (именно "C" в конце!).

[Прошивка координатора](https://github.com/egony/cc2652p_E72-2G4M20S1E/tree/master/firmware/coordinator) на основе патчей от [Koenkk](https://github.com/Koenkk), скорректированная для работы с генератором и RF-Switch модуля E72-2G4M20S1E. Настоятельно рекомендую ознакомиться с описанием прошивки!

Прошивается через jtag [аналогично чипу cc2538](https://modkam.ru/?p=1188), но следует выбрать чип CC1352P1F. После первой прошивки через jtag возможно прошивать без использования программатора через backdoor bootloader ([примерно так](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/v3_cc2538_uart_flash_windows.zip)).

[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_rev1.0.zip) этой платы.

## Шилд для одноплатников.

Шилд для одноплатников типа Raspberry Pi, Orange Pi и совместимых по разьему GPIO. Устанавливается на край гребенки GPIO (для Raspbery Pi 2..4 это пины 1-10).

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_PiShield.jpg)
![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_PiShield_sch.png)

Прошивка та же самая, что и для предыдущей платы.

Следует помнить, что использование USB3 на одноплатнике может негативно влиять на работоспособность шилда (впрочем, это справедливо и для USB стиков).

Для получения базовой информации по конфигурированию одноплатников смотрите [памятку](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_pi_shield.txt).

[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_Pi_Shield_rev1.0.zip) этой платы.

## Мини плата для пайки SMA прямо на модуль.

Для работы со внешней антенной предполагается перерезание дорожек встроенной антенны и подпаивание SMA разьема непосредственно к ним. Можно не распаивать SMA и использовать встроенную антенну, но в этом случае лучше обрезать плату по линии отделяющей SMA часть.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.5.jpg)
![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.5_sch.png)

Детали и прошивка - те же самые, что и для платы в формате стика v3.

[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/cc2652_E72_coordinator_rev1.5_sma.zip) этой платы.


