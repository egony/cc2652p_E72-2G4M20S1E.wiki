# Hardware and firmware development for Ebyte E72-2G4M20S1E module

ZigBee координатор на базе чипа cc2652p ([модуль Ebyte E72-2G4M20S1E](https://aliexpress.ru/item/1005001265532720.html)).

## Плата в форм-факторе [стика v3](https://github.com/egony/MODKAM-STICK-V3/wiki).

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E.jpg)

Контуры плат и посадочные места разьемов аналогичны оригинальному стику v3 (т.е. корпус от v3 подходит).

Для работы со внешней антенной предполагается перерезание дорожек встроенной антенны и подпаивание к ним кабеля для соединения с SMA разьемом.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_sch.png)

Использован USB-UART чип CH340C (именно "C" в конце!). Резисторы и керамические конденсаторы размера 0805, светодиоды 1206.

[Прошивка координатора](https://github.com/egony/cc2652p_E72-2G4M20S1E/tree/master/firmware/coordinator) на основе патчей от [Koenkk](https://github.com/Koenkk), скорректированная для работы с генератором и RF-Switch модуля E72_20200921.

Прошивается через jtag [аналогично чипу cc2538](https://modkam.ru/?p=1188), но следует выбрать чип CC1352P1F. После первой прошивки через jtag возможно прошивать без использования программатора через backdoor bootloader ([примерно так](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/v3_cc2538_uart_flash_windows.zip)).

[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/Gerber_cc2652_E72-2G4M20S1E_rev1.0.zip) этой платы.
