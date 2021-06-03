## Power
Nice helpful PDF from TI: https://www.ti.com/lit/an/slva959a/slva959a.pdf
1mm traces should carry ~2.5A. Good enough for now.

### Via
To carry the power, the drill size needs to be the same as the trace width. And the overall diameter needs to be 2X the drill size


## ESD?


## ESP32 Programming
Use external USB serial programmer for now. Installing drivers is annoying on Windows though. Just google
  * Tried using other ESP32 board's serial, but it refused to connect even though I was in bootloader mode and could read the serial just fine.

For whatever reason 
  * pip install esptool
> esptool.py -b 921600 write_flash 0x10000 .\blink.ino.esp32.bin

TODO: 
  * Need to mirror the EN and IO0 pins from an ESP32 dev board. Pogo pins to pads on bottom? Would like to avoid them, but they are hard to beat. 
  * How to disable the ESP32 of the non-programmed board? (the original board) (hold down EN pin)
 Or we just use the external programmer thing so we don't have to cut a trace. 
    * Ahhh! Use an ESP8266, which has a reset pin! Somehow I got it working before...but don't want to wear out the flash of the programmer ESP8266


## USB 
Just plug it in directly. Don't need to do resistors or anything on D+/D- lines, since ports are supposed to provide 500mA "dumb" current by default, and most provide more anyways. https://electronics.stackexchange.com/a/253011

### Pull Up Resistors
Only needed for long lines. However, testing with 10m long coiled cable, even extended, on 3.3V driver there were no issues. Weird.

### Level Shifting Mosfets
The LED strips are no more resistant of injected voltage from an audio jack, even with 10K and 270 ohm pull up resistors on either side. Weird. Skipping them.

