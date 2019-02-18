Without any changes, this firmware and the provided hex-files work best with an Anycubic i3 Mega with 2 Z-axis endstops.

On every release, I provide three different hex files that change the motor type and direction. Any further changes require editing and compiling the firmware yourself.

## Getting started
- Download [Arduino IDE](https://www.arduino.cc/en/main/software)
- Clone or download this repo
- In the IDE, under `Tools -> Board` select `Genuino Mega or Mega 2560` and under `Processor`, select `ATmega2560`
- Start off by looking at line `559` to `566` and line `857` to `865` in `Configuration.h`, edit the file according to your stepper driver type and direction (see the comments)
- Generally, you can enable options by uncommenting them (remove `//`) or disable by commenting them out (add `//`)

#### Specific changes
##### Mega-S
- In `Configuration.h`, line `617`, adjust the E0 steps to 384 by editing the line as follows:  
`#define DEFAULT_AXIS_STEPS_PER_UNIT   { 80, 80, 400, 384 }`

##### PWM Settings
- To change or improve your custom fan's behaviour, look at line `1816` to `1828` in `Configuration.h`.
- You might have to try different options until you get good results:
  - Software PWM: Uncomment `#define FAN_SOFT_PWM` and try `#define SOFT_PWM_SCALE` values of 0 to 2.
  - Fast PWM: Uncomment `#define FAST_PWM_FAN`. To change the fast PWM frequency, change the value of `setPwmFrequency(FAN_PIN, 1);` in `temperature.cpp`, line 1132.
  - Do not use `FAST_PWM_FAN` and `FAN_SOFT_PWM` at the same time.

##### Single Z endstop
There is an old version of the i3 Mega that only has one Z endstop. To make this work:
- Disable `Z_DUAL_ENDSTOPS` by commenting it out in line `327` of `Configuration_adv.h`


## Compiling
- After saving your changes, open Marlin.ino in the Marlin directory of this repo
- Under `Sketch`, select `Export compiled binary`
- Look for the .hex file in the Marlin directory (only use the `Marlin.ino.hex`, not the `Marlin.ino.with_bootloader.hex`!)
