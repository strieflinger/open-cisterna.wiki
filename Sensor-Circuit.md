The sensor circuit is available as a [Fritzing project](https://github.com/slotbaer/open-cisterna/blob/master/fritzing/sensor.fzz). The circuit uses components from the [Adafruit Fritzing library](https://github.com/adafruit/Fritzing-Library) and the [ENC28J60 Ethernet breakout part](http://www.homautomation.org/fritzing-parts/) part from http://www.homautomation.org/. Note that while the recommended ultrasonic sensor is actually a weatherproof model, the pinout is identical.

# Circuit Schematic

![](https://github.com/slotbaer/open-cisterna/blob/master/fritzing/sensor_schem.png)

## Connections

| From                     | Too           |
| ------------------------ | ------------- |
| RPI Pin 1 (3V3 Power)    | ENC28J60 3.3  |
| RPI Pin 2 (5V Power)     | microB VBUS   |
| RPI Pin 6 (5V Power)     | microB GND    |
| RPI Pin 10 (BCM 15 RXD)  | Maxbotix TX   |
| RPI Pin 15 (BCM 22)      | Maxbotix RX   |
| RPI Pin 19 (BCM 10 MOSI) | ENC28J60 SI   |
| RPI Pin 21 (BCM 9 MISO)  | ENC28J60 SO   |
| RPI Pin 22 (BCM 25)      | ENC28J60 INT  |
| RPI Pin 23 (BCM 11 SCLK) | ENC28J60 SCK  |
| RPI Pin 24 (BCM 8 CE0)   | ENC28J60 CS   |
| ENC28J60 GND             | microB GND    |
| microB VBUS              | Maxbotix +5V  |
| microB GND               | Maxbotix GND  |

# Circuit Breadboard View

![](https://github.com/slotbaer/open-cisterna/blob/master/fritzing/sensor_bb.png)