
![newt-diagram_png_md-xl](https://user-images.githubusercontent.com/21129686/190871967-e2f52c99-cf4c-466b-80be-7aa9c418cf26.jpg)


#### Microcontroller

- Espressif ESP32-S2-WROVER Module with 4 MB flash and 2 MB PSRAM
- Wi-Fi capable
- Supports Arduino, MicroPython, CircuitPython, and ESP-IDF
- Deep sleep current as low as 25 uA

#### Display

- 2.7-inch, 240 x 400 pixel MiP LCD
- Capable of delivering high-contrast, high-resolution, low-latency content with ultra-low power consumption
- Reflective mode leverages ambient light to eliminate the need for a backlight

#### Time Keeping, Timers, and Alarms

- Micro Crystal RV-3028-C7 RTC
- Optimized for extreme low-power consumption (45 nA)
- Able to simultaneously manage a periodic timer, a countdown timer, and an alarm
- Hardware interrupt for timers and alarms
- 43 bytes of non-volatile user memory, 2 bytes of user RAM
- Separate UNIX time counter

#### Buzzer

- Speaker/buzzer with mini class-D amplifier on DAC output A0 can play tones or lo-fi audio clips

#### User Input

- Power switch
- Two programmable tactile buttons for Reset and Boot
- 10 capacitive touch pads

#### Power

Newt is designed to operate for one to two months between charges using a 500 mAH LiPo battery. The exact run time varies. (Heavy Wi-Fi use, in particular, will reduce battery charge more quickly.)

- USB Type-C connector for programming, power, and charging
- Low-quiescence voltage regulator (TOREX XC6220) that can output 1 A of current and operate as low as 8 uA.
- JST connector for a Lithium-Ion battery
- Battery-charging circuity (MCP73831)
- Low-battery indicator (1 uA quiescence current)

#### Dimensions

- 91 x 61 x 9 mm
