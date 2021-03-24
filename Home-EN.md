# ZigBee stick v4 (Ebyte E72-2G4M20S1E module)

### PCBs and firmware for boards based on Ebyte E72-2G4M20S1E module (cc2652p chip)
_____
The entire family of coordinators based on cc1352p/cc2652p chips was given the general name **ZigBee stick v4**, because it based on and inherits the [v3 stick](https://github.com/egony/MODKAM-STICK-V3).

Ebyte module ([E72-2G4M20S1E](https://aliexpress.ru/item/1005001265532720.html)) - was first cheap and available DIY module based on new cc2652p chip. 

Before that, Ebyte released modules on cc1352p ([E79-400DM2005S](https://github.com/egony/MODKAM-STICK-V3/wiki#%D0%91%D0%BE%D0%BD%D1%83%D1%81-%D0%A1%D1%82%D0%B8%D0%BA-%D0%BD%D0%B0-cc1352-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-ebyte-e79) и E79-900DM2005S), but the amplifier was NOT connected to the 2.4GHz path in those modules. In addition, the 2.4GHz path only worked with the internal (pcb) antenna, which was poorly positioned for DIY devices.

The E72-2G4M20S1E module also uses PCB antenna, but you can solder an SMA connector to this antenna by cutting off some of the antenna tracks. Also you can use bottom pads on module for antenna connection.

One of the features of this module is that it uses generator and RF-Switch settings that are not compatible with [Koen's](https://github.com/Koenkk) Launchpad firmware. I had to do some reasearch and write my own [coordinator firmware](https://github.com/egony/cc2652p_E72-2G4M20S1E/tree/master/firmware/coordinator) based on [Koen's](https://github.com/Koenkk) patches. It is strongly recommend to read the description of the firmware!

[Koenkk](https://github.com/Koenkk) now also supports this module in [their firmwares](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_3.x.0/bin). The firmware for **Zigbeer E72 by Egony** should be used. On March 2021, Koen's firmware does not support LEDs.

Devices can be flashedvia jtag [like cc2538 chip](https://modkam.ru/?p=1188), but the CC1352P1F chip should be selected. 

After the first flashing via jtag, it is possible to flash without using a programmer via a backdoor bootloader (via USB, if we are talking about sticks). Notes for the firmware in [this archive](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/Flashing_v4.zip).

Below you can see devices (ZigBee coordinators) based on these modules.
 
The sizes and types of components are the same as in the v3 stick:
- C1,2 - b-case.
- C3,4 - 0805 
- R1-3 - 0805
- LED1 - green, LED2 - red.
- Buttons 3*4mm.
- PCB thickness - 1.6mm.

## Board for soldering SMA directly to the module.

To work with an external antenna, you must cut the traces of the built-in antenna and solder the SMA connector directly to them. You can skip the SMA and use the built-in antenna, but in this case it is better to cut the board by the line that divides the SMA part.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.5.jpg)
![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.5_sch.png)
![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/E72_Antenna_Cut.jpg)

The traces marked red must to be removed and the soldering spots for the antenna connector must be cleaned.

Both USB-A and Micro-USB can be used.

The device uses a CH340C USB-UART chip (exactly "C" at the end!). Because of this, the port in the zigbee2mqtt config will NOT be ttyAMA0 or ttyACM0!

It will be something like this:

    serial:
      port: /dev/ttyUSB0 # <--- specify which port appeared in the system when the stick was plugged in

    advanced:
      baudrate: 115200
      rtscts: false

[Gerber files](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/cc2652_E72_coordinator_rev1.5_sma.zip) of this board.

Case for printing for this board by [ArtBrayko](https://t.me/ArtBrayko) can be [available here](https://www.thingiverse.com/thing:4695634).

## Board with [v3](https://github.com/egony/MODKAM-STICK-V3/wiki) dimensions.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E.jpg)

The outlines of the board, the sizes of the elements and the footprints of the connectors are similar to the [v3 stick](https://github.com/egony/MODKAM-STICK-V3/wiki) (so the case for v3 is suitable).

To work with an external antenna, it you must to cut the tracks of the built-in antenna and solder a cable to them to connect to the SMA connector. But, of course, you can just use the built-in antenna.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_sch.png)

[Gerber files](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_rev1.0.zip) of this board.

## Shield for single board computers.

Shield for single board computers like Raspberry Pi, Orange Pi and others GPIO compatible. Must to be installed on the edge of the GPIO pins (for Raspbery Pi 2..4, there are pins 1-10).

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_PiShield_rev.1.1.jpg)

Pay attention to the connection of the antenna contact of the module to the board - you need to precisely align the contact with the hole in the board and solder. The antenna traces on the module must be cut.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_PiShield_sch.png)

You must not solder R2 and R3. 

You should know that the use of USB3 can negatively affect the performance of the shield (however, this is also true for USB sticks).

It is strongly recommend to read the notes for basic information to [configuring single board devices](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_pi_shield.txt).

[Gerber files](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_Pi_Shield_rev1.1.zip) of this board.

***

## Board for the factory case.

Board for the factory case [VG-S48](https://aliexpress.ru/item/33004560005.html)/[AK-N-12](https://aliexpress.ru/item/32764195967.html)

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.7.jpg)

The circuit is completely similar to the first board. To work with an external antenna, it must to cut the traces of the built-in antenna and solder the SMA connector directly to them. The built-in antenna is not intended to be used. The case in the area of ​​the antenna connector will have to be slightly cut.

Both USB-A and Micro-USB can be used.

LEDs are soldered on both sides of the board.

[Gerber files](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_rev1.7.zip) of this board.


