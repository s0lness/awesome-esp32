# Devices

It can be difficult knowing which device to get, so every entry in the [README](README.md) names the device it runs on and this file spells
each name and links where to buy it.

A device gets a section the first time one project uses it. Projects that run on a bare ESP32 plus parts, or on dozens of boards, name no device and are listed at the bottom.

## Waveshare ESP32-S3-Touch-AMOLED-1.8

ESP32-S3, 368x448 touch AMOLED, IMU, ES8311 audio codec, battery support. Shipped with
two panel controllers (SH8601 on V1, CO5300 on V2) that firmware must be built against;
the bus is write-only, so the board cannot report which one it has.
[Product page](https://www.waveshare.com/product/esp32-related/boards-kits/esp32-s3/esp32-s3-touch-amoled-1.8.htm) ·
[field guide](guides/waveshare-amoled-18.md)

## Waveshare ESP32-S3-Touch-AMOLED-1.75

ESP32-S3R8, 466x466 round touch AMOLED, QMI8658 6-axis IMU, PCF85063 RTC, AXP2101 PMIC,
dual microphones, battery support.
[Product page](https://www.waveshare.com/esp32-s3-touch-amoled-1.75.htm)

## Waveshare ESP32-S3-Touch-AMOLED-1.75C

ESP32-S3R8, 466x466 round touch AMOLED in a milled aluminium case, QMI8658 6-axis IMU,
AXP2101 PMIC, dual microphones, speaker, 32 MB flash, battery support. The trailing C is
not a revision of the 1.75: no RTC and no microSD slot, and 32 MB of flash instead of 16,
so partition tables and timekeeping do not carry over between them.
[Product page](https://www.waveshare.com/esp32-s3-touch-amoled-1.75c.htm)

## Waveshare ESP32-S3-Touch-AMOLED-2.06

ESP32-S3R8, 410x502 touch AMOLED, QMI8658 6-axis IMU, battery support. Larger sibling of
the 1.8 and a different device: pin map, panel and drivers do not carry over.
[Product page](https://www.waveshare.com/esp32-s3-touch-amoled-2.06.htm)

## Waveshare ESP32-C6-Touch-AMOLED-2.16

ESP32-C6, 480x480 CO5300 touch AMOLED on QSPI, CST9217 touch, QMI8658 6-axis
IMU, AXP2101 PMIC, battery support. The PMIC gates the panel rails and its
ALDO3 doubles as the panel reset, so power-up ordering matters; Waveshare's
own ESP-IDF example gives LCD_CS as GPIO5, which is wrong for this board.
[Product page](https://www.waveshare.com/esp32-c6-touch-amoled-2.16.htm)

## Waveshare ESP32-S3-Touch-LCD-3.49B

ESP32-S3R8, 172x640 capacitive touch LCD, audio codecs, microphones, speaker output,
QMI8658 6-axis IMU, PCF85063 RTC and lithium polymer battery support.
[Product page](https://www.waveshare.com/esp32-s3-touch-lcd-3.49.htm)

## Waveshare ESP32-S3-RLCD-4.2

ESP32-S3 (WROOM-1-N16R8), 4.2-inch 400x300 reflective LCD (ST7305), ES8311 audio codec,
temperature and humidity sensor, battery support.
[Product page](https://www.waveshare.com/esp32-s3-rlcd-4.2.htm)

## Waveshare ESP32-S3-ePaper-1.54G

ESP32-S3 with a 1.54-inch 4-color e-paper panel (200×200, red/yellow/black/white), button, battery support, and USB-C.
[Product page](https://www.waveshare.com/esp32-s3-epaper-1.54g.htm)

## Waveshare RP2350-Touch-AMOLED-1.8

The same 368x448 touch AMOLED shell as the ESP32-S3 board, on an RP2350 instead. Present
here because projects port across the two rather than living on one.
[Product page](https://www.waveshare.com/rp2350-touch-amoled-1.8.htm)

## Waveshare ESP32-P4-ETH

ESP32-P4 with wired Ethernet and an ESP32-C6 radio co-processor.
[Product page](https://www.waveshare.com/esp32-p4-eth.htm)

## Waveshare ESP32-P4-Module-DEV-KIT

ESP32-P4 dev kit driving a 7-inch DSI touch panel.
[Product page](https://www.waveshare.com/esp32-p4-module-dev-kit.htm)

## Waveshare ESP32-C6-LCD-1.47

ESP32-C6, 1.47-inch 172x320 ST7789 LCD, RGB LED, microSD slot.
[Product page](https://www.waveshare.com/esp32-c6-lcd-1.47.htm)

## Waveshare ESP32-C5-Touch-LCD-2.8

ESP32-C5 in an ESP32-C5-WROOM-1-N32R8 module (32 MB flash, 8 MB PSRAM), 2.8-inch 240x320
ST7789V2 SPI LCD with CST3530 touch, ES8311 audio codec and speaker, PCF85063A RTC,
QMI8658 IMU, microSD slot.
[Product page](https://www.waveshare.com/esp32-c5-touch-lcd-2.8.htm)

## Waveshare ESP32-S3-Touch-LCD-2.8C

ESP32-S3R8 (16 MB flash, 8 MB PSRAM), round 2.8-inch 480x480 IPS LCD on an RGB bus (ST7701)
with GT911 capacitive touch, LiPo battery connector and TCA9554 GPIO expander. A different
board from the ESP32-S3-Touch-LCD-2.8 and 2.8B, so firmware for those will not run on it.
[Product page](https://www.waveshare.com/esp32-s3-touch-lcd-2.8c.htm)

## M5StickS3

ESP32-S3 stick with a small display, IMU, microphone and battery.
[Product page](https://shop.m5stack.com/products/m5sticks3-esp32s3-mini-iot-dev-kit)

## M5Stack StopWatch

ESP32-S3R8 round 1.75" 466x466 AMOLED touch, two buttons, vibration motor, ES8311 audio, BMI270 IMU, 450mAh battery.
[Product page](https://shop.m5stack.com/products/m5stack-stopwatch-dev-kit-esp32-s3)

## M5Stack CoreS3

ESP32-S3 in the stackable Core case: 320x240 touch screen, IMU, camera, microphone,
speaker, battery base.
[Product page](https://shop.m5stack.com/products/m5stack-cores3-esp32s3-lotdevelopment-kit)

## M5Stamp Pico

ESP32-PICO stamp-sized module meant to be soldered into a build rather than sit on a desk.
[Product page](https://shop.m5stack.com/products/m5stamp-pico-diy-kit)

## M5Stack AtomS3R-CAM

ESP32-S3 with 8MB PSRAM and a GC0308 camera in the Atom footprint, roughly a 24mm cube.
[Product page](https://shop.m5stack.com/products/atoms3r-camera-kit)

## M5Stack Atom JoyStick

Two analogue sticks and buttons in a battery-powered base, shipped with an M5AtomS3 in it.
[Product page](https://shop.m5stack.com/products/atom-joystick-with-m5atoms3)

## M5Stack Core2

ESP32 in the stackable Core case: 320x240 touch screen, IMU, speaker, battery base.
Discontinued by M5Stack, and the CoreS3 above is its successor in the same case, so check
what you can still get before buying a project that names it.
[Product page](https://shop.m5stack.com/products/m5stack-core2-esp32-iot-development-kit-v1-1)

## M5Stack Tab5

ESP32-P4 with an ESP32-C6 radio co-processor for Wi-Fi 6, a 5-inch 1280x720 MIPI-DSI
touch screen, a 2MP MIPI-CSI camera, ES8388 audio codec with dual microphones and a
speaker, and a removable NP-F550 battery.
[Product page](https://shop.m5stack.com/products/m5stack-tab5-iot-development-kit-esp32-p4)

## M5Stack Cardputer

Card-sized keyboard computer: M5StampS3 (ESP32-S3FN8, 8 MB flash, no PSRAM), 1.14-inch
240x135 LCD, 56-key keyboard, microphone, speaker, IR transmitter and a microSD slot.
[Product page](https://docs.m5stack.com/en/core/Cardputer)

## M5Stack Cardputer-Adv

Revision of the Cardputer on an M5StampS3A (ESP32-S3FN8, no PSRAM) with the same 240x135
screen, a TCA8418 keyboard controller and an ES8311 audio codec: keyboard and audio drivers
do not carry over from the original.
[Product page](https://docs.m5stack.com/en/core/Cardputer-Adv)

## Ulanzi Smart Pixel Clock TC001

A shipped consumer clock built on an ESP32 driving a 32x8 addressable LED matrix, with
light and temperature sensors, buttons and a battery.
[Product page](https://www.ulanzi.com/products/ulanzi-pixel-smart-clock-2882)

## TRMNL

A shipped ESP32-C3 e-ink dashboard, sold assembled, with a plugin ecosystem behind it.
[Product page](https://trmnl.com)

## Narya board

Open hardware built for Family mruby Retro: an ESP32-S3 paired with an ESP32-WROVER that
drives NTSC composite video and I2S audio, so the board plugs into a TV, with a USB host
port for a keyboard and mouse, an SD card slot and an RTC. Sold assembled in small
batches, and the KiCAD sources are published.
[Product page](https://booth.pm/ja/items/8128031) ·
[design files](https://github.com/family-mruby/narya-board)

## Seeed Studio XIAO ESP32-C3

ESP32-C3 RISC-V development board with Wi-Fi, Bluetooth LE, native USB and battery support in Seeed Studio's compact XIAO form factor.
[Product page](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html)

## SenseCAP Watcher W1-B

ESP32-S3 with 8 MB PSRAM plus a Himax WiseEye2 HX6538 AI chip, 1.45" 412x412 round touchscreen, OV5647 camera, microphone, speaker, scroll knob and backup battery, in Seeed Studio's white enclosure.
[Product page](https://www.seeedstudio.com/SenseCAP-Watcher-W1-B-p-5980.html)

## Seeed Studio XIAO ESP32S3

ESP32-S3 development board in Seeed Studio's compact XIAO form factor, with Wi-Fi and native USB on its USB-C port.
[Getting started](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)

## ESP32-C3-DevKitM-1

Espressif development board based on ESP32-C3-MINI-1 or ESP32-C3-MINI-1U modules, with Wi-Fi, Bluetooth LE, and GPIO headers.
[Product page](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c3/esp32-c3-devkitm-1/user_guide.html)

## ESP32-S31-Korvo-1

Espressif multimedia board on an ESP32-S31-WROOM-3 module, with an ES8389 audio codec and
two speaker amplifiers, microSD slot, DVP camera and USB-A host. The kit's screen is the
ESP32-S3-LCD-EV-Board-SUB3, a 4.3-inch 800x480 RGB panel with GT1151 touch, whose
backlight cannot be dimmed.
[User guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s31/esp32-s31-korvo-1/user_guide.html)

## Sunton ESP32-2432S028R

The "Cheap Yellow Display": an ESP32-WROOM-32 with a 2.8-inch 320x240 resistive touch LCD, microSD slot, LED and CH340 USB-serial on one board. Most units use an ILI9341 panel controller, some ship with an ST7789, and firmware has to be built for the one fitted.
[Product page](https://www.makerfabs.com/sunton-esp32-2-8-inch-tft-with-touch.html) ·
[community documentation](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display)

## LCDWIKI E32R28T

ESP32-WROOM-32E with a 2.8-inch 320x240 resistive touch LCD (ILI9341 panel, XPT2046 touch),
4 MB flash and no PSRAM, one USB-C socket, microSD slot, RGB LED, speaker connector and a
two-pin battery connector with onboard charging. One of the "Cheap Yellow Display" family;
the dual-USB ESP32-2432S028 looks almost identical, so count the USB sockets.
[Product page](https://www.lcdwiki.com/2.8inch_ESP32-32E_Display)

## GeekMagic SmallTV Pro

Classic ESP32 with 8 MB flash behind a 1.54-inch 240x240 ST7789 IPS screen, a capacitive touch pad on top of the case, and USB-C for power only (no USB data), so firmware goes on over the stock firmware's Wi-Fi update page.
[Product page](https://geekmagic.com/products/geekmagic-ultra)

## VibeBuddy

ESP32-S3 (ATK-MWS3S N16R8 module), 16 MB flash, 8 MB PSRAM, LCD, speaker, microphone,
three buttons and a TF card slot in a small box; one USB-C cable powers it, flashes it and
carries events. Sold assembled and flashed by Second State; the project's hardware notes
cover building one yourself.
[Product page](https://vibekeys.dev/vibebuddy.html)

## VibeKeys Max

ESP32-S3 with octal PSRAM, SPI LCD, I2S microphone, custom keys and a rotary knob in a
wireless desk keypad; Wi-Fi for remote mode and OTA updates, settings written over Web
Bluetooth.
[Product page](https://vibekeys.dev/vibekeys-max.html)

## GUITION JC1060P470C_I_W

ESP32-P4 and a separate ESP32-C6 radio module on a yellow PCB without a case, behind a
7-inch 1024x600 MIPI DSI IPS touch screen (JD9165 panel, GT911 touch), with an ES8311
audio codec, RX8025T RTC and microSD slot. GUITION sells more than one board as
JC1060P470: the black-cased JC1060P470C_I_W_Y has a different module and pinout, and
screens shipped from 2026 (marked V2) need a different panel init sequence.
[Maker's downloads](https://www.guition.com/-download) ·
[board notes, in Chinese](https://github.com/zhing2006/esp-gbx/blob/main/docs/boards/jc1060p470.md)

## OSPTEK ESP32-P4C5-Module Dev Board

Carrier board for OSPTEK's ESP32-P4C5 core module, an ESP32-P4 with an ESP32-C5 radio,
16 MB flash and 32 MB PSRAM, with MIPI DSI and CSI connectors, ES8311 audio codec,
microSD slot and USB-A host. Screens are sold separately, such as OSPTEK's 4.3-inch
480x800 MIPI DSI touch screen.
[Board repository](https://github.com/osptek/esp32-p4c5-module-dev-board)

## Sila P4

ESP32-P4 module with an ESP32-C6 radio, 720x720 MIPI DSI touch screen (ST7703 panel,
GT911 touch), ES8311 audio codec, two microphones, microSD slot. No product page found.
[Board notes, in Chinese](https://github.com/zhing2006/esp-gbx/blob/main/docs/boards/sila_p4.md)

## Sila P4X AIBox

ESP32-P4 with an ESP32-C5 radio, 32 MB flash and 32 MB PSRAM, a 6.2-inch 452x1280 MIPI
DSI module whose AXS15260D drives both display and touch, ES8389 audio codec with two
speakers, AXP2101 PMIC, microSD slot. No product page found.
[Board notes, in Chinese](https://github.com/zhing2006/esp-gbx/blob/main/docs/boards/sila_p4x.md) ·
[upstream firmware](https://gitee.com/Ergou-/esp32-p4xc5-aibox)

## Waiken-Smart ESP32-S31 CB

ESP32-S31-WROOM-3 core board (16 MB flash, 16 MB PSRAM) with a 40-pin RGB LCD connector,
ES8389 audio codec, microSD slot and USB-A host, used with the same maker's 4.3-inch
800x480 RGB touch screen WKS43WV067-WCT. No product page found.
[Board notes, in Chinese](https://github.com/zhing2006/esp-gbx/blob/main/docs/boards/wks_s31_cb.md)

## ESP32-S3-HMI-DevKit

ESP32-S3 at 240 MHz with 8 MB octal PSRAM and 16 MB flash, four MEMS microphones through
an ES7210 codec, ES8311 audio output and a WS2812 LED chain.
[Board repository](https://github.com/mfkiwl/ESP32-S3-HMI-DevKit)

## SmartArduino ESPP4-A dev board

ESP32-P4 with dual-band (2.4 and 5 GHz) Wi-Fi and BLE inside the ESPP4-A module, a 480x854
MIPI-DSI touch screen, a GC4023 MIPI-CSI camera, ES8311 audio and a microSD slot.
[Product page](https://www.doiting.com/product/esp32-p4-development-board-with-espp4-a-module-dual-core-risc-v-dual-band-wi-fi-6-bluetooth-5-4-mipi/)

## UNIHIKER K10

DFRobot board built on the ESP32-S3 (16 MB flash, 8 MB PSRAM) with a 2.8-inch 240x320
display, 2 MP camera, microphone, speaker, RGB LEDs, and temperature, humidity,
light, and accelerometer sensors.
[Product page](https://www.dfrobot.com/product-2904.html)

## CLOCTECK HoloCubic

ESP32-S3, 8 MB PSRAM, 320x240 display viewed through an optical prism, microSD slot and Bluetooth gamepad support.
[Product page](https://clocteck.com/products/clocteck-holographic-smart-display)

## No single device

These projects name no device, and inventing one would misrepresent them. What each takes
instead:

- **InkSight**: an ESP32-C3 development board and a 4.2-inch e-paper panel, wired by you.
  The project publishes its own purchasing guide and a browser flasher.
- **OpenEPaperLink**: second-hand electronic shelf labels, many models of them, plus an
  ESP32 acting as the access point that drives the tags over radio.
- **squeezelite-esp32**: a bare ESP32, usually with an I2S DAC board when you want sound
  out of the device rather than streamed on to another endpoint.
- **esp32_basic_synth**: a bare ESP32 and a DAC, nothing else.
- **The Lantern Project**: two boards you wire yourself, an ESP32 as the remote and an ESP8266 as the receiver, plus an addressable RGB strip. Circuit diagrams for both sides are in the repo.
- **HomePoint**: any ESP32 carrying a screen; it ships prebuilt binaries for a generic
  module and for an M5Stack.
- **esp32-lvgl-watchface**: any board with a 240x240 display that LVGL can drive.
- **Midbar**: versions exist for a dozen microcontrollers including the ESP32, each with
  its own parts list and its own build.
- **tempmeter**: an ESP32-C3 SuperMini, a BME280 breakout and a TM1637 4-digit
  display, wired by you, in a 3D-printed case. The README gives the pin map and the
  transmit-power setting the SuperMini needs to keep its access point up.
- **ESP32-Calculator**: an ESP32 development board, an SSD1306 128x64 OLED display, and a 7x5 matrix keypad, wired by you.
- **IRis**: a 30-pin ESP32-WROOM-32 development board, a 1.3-inch SSD1306 or SH1106 OLED, a TSOP38238 receiver, two IR LEDs on a 2N2222, five tactile switches, an SPI microSD module and an 18650 cell with a charger and a boost converter, wired by you on perfboard. The repository has the parts list, the wiring and the printable case.
- **OpenProfalux**: an ESP32 development board and a CC1101 sub-GHz radio module, wired by you; the README gives the wiring and lists the boards it builds for, and an open board carrying both radios exists.
- **OpenXtraflame**: either the stove's own Extraflame Black Label Wi-Fi module, reflashed, or an ESP32 development board wired to the stove's Micronova bus through an optocoupler interface.
- **Cloud-Agentic-IoT**: two ESP32-WROOM-32 38-pin development boards, a DHT11 with a 10 kΩ pull-up and two SG90 servos, wired by you, in 3D-printed cases. The repository has the parts list, the wiring and the printable cases; the cloud side needs an AWS account and a Salesforce Developer org.
- **Tasmota, WLED, Meshtastic, ESPHome, xiaozhi-esp32**: firmware ecosystems running on
  hundreds to thousands of boards. Each publishes the compatibility list; no short answer
  here would be true.
- **Rotating Flower**: an ESP32-C3 SuperMini, a 5 V 28BYJ-48 stepper motor (1:16 gearbox), a ULN2003 driver board and a KY-016 RGB LED module, all wired by hand for a 3D-printed daisy.
- **AI State Dock**: an ESP32-P4 board wired to a separate DSI touchscreen, with a Windows PC rendering the room. The filmed build pairs a HWAYEH ESP32-P4-WIFI6 with a [Waveshare 4.3-DSI-TOUCH-A](https://docs.waveshare.com/4.3-DSI-TOUCH-A).
