![New logo - black](https://github.com/FPV-Combat/Main_board_v2/assets/29753593/cea5628b-de00-4469-af91-385ba9526e21)
Instructions how to flash firmware and even steps to restore the boot loader, if it ever happen to be damaged.  

All instructions are for the latest `HW 2.6` and `Windows PowerShell` by default. Linux/Mac commands differ slightly.  

Note: Replace `COM1` in commands below with actual COM port your board (or boot loader flasher) is connected to.  
Note: You'll need [avrdude](https://github.com/avrdudes/avrdude/releases) executable, for all tasks below.

_The commands here are to fall back to when everything else fails._

Please check your local conditions regarding `COM` port number and path to your hex file as well as maybe needed adjustments to the filename that you want to flash - here in the example we used `COM1` and the hex file placed in the same directory as `avrdude.exe`

<img width="4000" height="90" alt="Untitled" src="https://github.com/user-attachments/assets/d9b80630-2b1b-4d1b-adc4-bb64cef94657" />

Some older board's versions require and hardware modification, it is mandadory otherwise the system will not work properly!
Boards starting from  version 2.6 don't require any action for the other controllers all information are available [here](https://github.com/FPV-Combat/Main_board_v2/wiki/HW-modification).
The firmware can be updated EXCLUSIVELY with board physically connected to the PC, it is not possible to update FW wirelessly using HC-12 transceiver modules!
<img width="3229" height="40" alt="Note - line " src="https://github.com/user-attachments/assets/7c51614b-9d4c-48ec-96f5-cf5330e793f4" />

<img width="4000" height="90" alt="Untitled" src="https://github.com/user-attachments/assets/d9b80630-2b1b-4d1b-adc4-bb64cef94657" />

It is highly recommended (and occasionally required) to perform a [factory reset](Factory-reset) after FW upgrade, that will ensure that all settings are reset to their defaults especially in cases when the system behaves strangely.
<img width="3229" height="40" alt="Note - line " src="https://github.com/user-attachments/assets/7c51614b-9d4c-48ec-96f5-cf5330e793f4" />

## Wiring connection for V2.6
1. Unplug the "GUNs"
2. Install [drivers](https://www.wch-ic.com/downloads/CH341SER_ZIP.html) for serial adapter (first time only) 
3. Connect the board using standard micro USB cable


## Wiring connection V2.4, V2.5 and MICRO
![Standard V2 4 - FW update procedure](https://github.com/FPV-Combat/Main_board_v2/assets/29753593/c1a35ccd-15c6-4f26-942e-28a2c4930c17)


## Flashing the firmware

### ...using the GUI (FPV Combat configurator)
This is the simplest way to update the firmware on your board, it works with the embedded USB port and also when using a Serial adapter (as described later in this page).

1. Download the latest [FPVC GUI](https://github.com/FPV-Combat/FPVC-GUI/releases) available
2. Download the [latest firmware](https://github.com/FPV-Combat/Main_board_v2/releases) for your FPV Combat's controller
3. Run the FPVC GUI and navigate to the tab `Firmware updater`
4. Connect the board (either via USB or serial adapter)
5. Select the proper serial port (`Port COM x`)
6. Select the proper file for the specific version of your board
7. Select the Board's version (the number is printed on the board e.g. 2.4, 2.5...)
8. Click on `Upload Firmware` and wait for process to complete

<img width="915" height="715" alt="FW update FPVC GUI" src="https://github.com/user-attachments/assets/21fd2b37-44d8-41bc-a53a-418108f7f5bb" />

### ...manually (for advanced users)

1. Download latest [avrdude](https://github.com/avrdudes/avrdude/releases) release, unzip
2. Download latest [FPV Combat firmware](https://github.com/FPV-Combat/Main_board_v2/releases) `.hex` file for your board
3. Put `.hex` file into the same folder there `avrdude.exe` file is
4. [Open PowerShell in that same folder](https://youtu.be/mDth3LxaODY?si=ylzXFSTXiUGEw-lX)
5. Copy-paste and run (press Enter) one of commands below
6. ???
7. DONE! You are awesome!



### Flash firmware on HW 2.6 board

```
.\avrdude.exe -v -patmega328pb -carduino -P COM1 -b115200 -D -Uflash:w:.\FPVCombat_HW26_V2.8.0.hex:i
```

### Flash firmware on HW 2.5 board

```
.\avrdude.exe -v -patmega328p -carduino -P COM1 -b115200 -D -Uflash:w:.\FPVCombat_HW25_V2.8.0.hex:i
```

### Flash firmware on HW 2.4 board

```
.\avrdude.exe -v -patmega328p -carduino -P COM1 -b57600 -D -Uflash:w:.\FPVCombat_HW25_V2.8.0.hex:i
```

### Flash "Fix" firmware on HW 2.5 board
```
.\avrdude.exe -v -patmega328p -carduino -P COM1 -b115200 -D -Uflash:w:.\FPVCombat_HW25_V2.6.0_Fix.hex:i
```

### Flash "Fix" firmware on HW 2.4 board
```
.\avrdude.exe -v -patmega328p -carduino -P COM1 -b57600 -D -Uflash:w:.\FPVCombat_HW25_V2.6.0_Fix.hex:i
```

### Flash firmware on [FPV Combat Target](https://github.com/ysoldak/fpvc-target/releases) (2.5 Hardware)

```
.\avrdude.exe -v -patmega328p -carduino -P COM1 -b115200 -D -Uflash:w:.\FPVCombatTarget-HW25-V1.2.0.hex:i
```


## Unbrick board (Restore boot loader)

Board is said to be "bricked" when it does not work and can't be flashed with combat firmware either with help of GUI tools or following steps above. A tiny helper program (boot loader) may become corrupted on the flash memory of the combat board in very rare cases.

_Not much can be done however if there are signs of physical or electrical damage (missing components, burn marks) on your board._

You can try and restore "bricked" board following steps below.  

### Prepare for restore

- You'll need Arduino UNO or Nano board for this task.  
- Install Arduino IDE and flash "Arduino ISP" example to your Arduino board.
- Solder wires to the back side of the combat board, to the little pads marked `SCK`, `MISO`, `MOSI` and `RST`.
- Connect those wires to Arduino pins `13`, `12`, `11` and `10` respectively.
- Fit a little capacitor between pins `RST` and `GND` of the Arduino board.
- Finally, connect Arduino's `5v` and `GND` to combat board's `HC-12 5v` and `HC-12 G` respectively.
- Execute commands listed below.

### Restore HW 2.6 board
```
.\avrdude.exe -v -patmega328pb -cstk500v1 -P COM1 -b19200 -e -Ulock:w:0xFF:m -Uefuse:w:0xFD:m -Uhfuse:w:0xDA:m -Ulfuse:w:0xFF:m
.\avrdude.exe -v -patmega328pb -cstk500v1 -P COM1 -b19200 -Uflash:w:.\optiboot_m328pb.hex:i -Ulock:w:0xCF:m
```

### Restore HW 2.5 board
```
.\avrdude.exe -v -patmega328p -cstk500v1 -P COM1 -b19200 -e -Ulock:w:0xFF:m -Uefuse:w:0xFD:m -Uhfuse:w:0xDA:m -Ulfuse:w:0xFF:m
.\avrdude.exe -v -patmega328p -cstk500v1 -P COM1 -b19200 -Uflash:w:.\optiboot_m328p.hex:i -Ulock:w:0xCF:m
```

## Bonus, read flash and fuses, may be requested by the dev team for debugging tricky cases

Read out flash and EEPROM
```
.\avrdude.exe -patmega328pb -cstk500v1 -P COM1 -b19200 -D -V -Uflash:r:.\FPVC_flash.hex:i -Ueeprom:r:.\FPVC_eeprom.eep:i
```
Read out fuses
```
.\avrdude.exe -v -patmega328pb -cstk500v1 -P COM1 -b19200 -D -U lock:r:-:h -U efuse:r:-:h -U hfuse:r:-:h -U lfuse:r:-:h
```