### a)Limited access to the GPIO and Camera
We reserved all the GPIO slot on raspberry pi for users, to keep the possibility for RasPad. And you will just need to prepare a GPIO break out board for the expansion. For the breakout cables, the usual 40-pin rainbow cable will be fine.Since we consider the camera as an extension, it is currently not support to fix the camera on the Raspad.

### b)Ethernet does not work
Normally, this situation should rarely occur, as we have tested several of our existing sample machines, and each of their Ethernet port seems work well, and also will not cause the Raspberry Pi WIFI to be turned off. 
Meanwhile, we have recorded this feedback and will inspect it carefully in the final production stage to ensure that the Ethernet port will not become a problem factor that hinders the use of raspad.

### c)Fan is incredibly noisy
 In the recent A/B tests, we appropriately lower the fan speed (to reduce noise) while ensuring the cooling performance of the fan. With the indoor-temperature is 25℃, and the CPU is 100% occupied, the temperature is 68℃ when the fan is almost silent status, and 65℃ when the fan is running at full speed.

### d)External display disable touchscreen
For the touch screen, as the touch driver Raspberry Pi OS provided treated the dual display as one long display. So half of the touch sensor will control the RasPad, and other half control the others. Makes it not possible to use. But we will try to find a better solution.

### e)Battery life is less than quoted
5h battery life is tested under standby. Which it only turns on, and stays there. It’s almost not possible to boost video playback time to 5h as battery pack is already 3000mAh, 33wh, it will cost too much.