Addressable RGB LED strips (WS2812 and WS2812b) can be used on combat models for lives, ammo and team indication.  
The size and spread of LEDs on a strip does not matter as long as they are compatible with WS2812 protocol.

## Configure LEDs

In OSD menu, navigate to **INTERFACE** submenu to adjust LEDs.

There are two types of LEDs: **Info** and **Team**.  

**Info LEDs** split equally (the number is always even, up to 50) between lives (green) and ammo (blue).

**Team LEDs** are just single color LEDs appended to the strip after Info LEDs; color of Team LEDs depends on the team you choose, from A to E.

**The total number** of LEDs of your strip is sum of Info and Team LEDs.

## Additional functions 
All LEDs in strip flash briefly when the model being hit (flash red) or model scores a kill (flash white).  
After the last life is lost, the whole strip shows red and the buzzer is constantly on.

