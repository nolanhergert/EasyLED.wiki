## Chunky shifting
Some chunkiness is from truncation, but some other is from ColorFromPalette only accepting 8 bits. :/ Here's an attempt to extend it: https://wokwi.com/arduino/projects/285170662915441160


  * -O2 optimization doesn't change the chunkiness! Even for code right next to each other!
```
uint8_t noise = inoise16(real_x, real_y, real_z) >> 8;   // get the noise data and scale it down
uint8_t index = sin8(noise * 3);                         // map LED color based on noise data
```

Want the shift for noise 2 and 3 to match what is done for Pride 2015. Super slick slow mo instead of just chunky.

mode_noise16_2, mode_noise16_3, https://github.com/Aircoookie/WLED/blob/e04b9656593818694ec498e710d07660656bcc32/wled00/FX.cpp#L1915

Pride 2015: https://github.com/Aircoookie/WLED/blob/e04b9656593818694ec498e710d07660656bcc32/wled00/FX.cpp#L1658
  * SEGMENT.speed: Animation speed
  * SEGENV.step: ?? Environment step (ticks since start) (why does it increment it inside the effect?)
  * Where does fire/intensity go?

## Quirks
  * TXD0 is pin 1, and RXD0 is pin 3. Awesome!
  * Need to select checkboxes for all segments you want to "copy exact" and then click the settings you want for both segments. (reapplying them if you already did so)