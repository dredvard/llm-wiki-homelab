# OpenBeken / OpenBK7231T_App

Source: https://github.com/openshwprojects/OpenBK7231T_App
Date: 2026-04-08

## Introduction

OpenBK7231T/OpenBeken is a Tasmota/ESPHome alternative for modern Tuya-based modules, offering MQTT and Home Assistant compatibility.

Although this repository is named `OpenBK7231T_App`, it has evolved into a multi-platform application, supporting builds for multiple chipsets from various vendors, including ESWIN, Transa Semi, Lightning Semi, Espressif, Beken, WinnerMicro, Xradiotech/Allwinner, Realtek, and Bouffalo Lab.

## Supported Chipsets

### Beken chips
- BK7231T (eg WB3S, WB2S, WB2L)
- BK7231N (eg CB2S, CB2L, WB2L_M1)
- BK7231M (non-Tuya version of BK7231N with 00000000 keys, sometimes labelled as Belon BL2028)
- T34 (flash as if standard BK7231N)
- BL2028N (Belon version of BK7231N)
- BK7238 (eg XH-CB3S)
- BK7231S/BK7231U - BK7231S is the original non-Tuya version of BK7231T. BK7231U is a version intended for cameras/displays. Usually comes with 00000000 keys.

### Xradiotech/Allwinner
- XR809 (eg XR3)
- XR806 (eg T103C-HL, WXU, Allwinner Dev Board)
- XR872/XF16 (in development)

### Bouffalo Lab
- BL602 (eg SM-028_V1.3, BW2L)
- LF686 (LeapFive BL602. Flash as if standard BL602)
- TG7100C (T-Mall BL602. Flash as if standard BL602)
- BL616/BL618 (eg Ai-M62-12F, Ai-M61-32S)

### WinnerMicro
- W800, W801, W803
- W600, W601 (WIS600, ESP-01W, TW-02, TW-03, etc)
- T6605 - Flash as WinnerMicro W600

### Lightning Semi
- LN882H by Lightning Semi

### Realtek
- RTL8711AM (Ameba1 family, with SDRAM only)
- RTL8710B (AmebaZ family) (eg T102_V1.0, W302/T102_V1.0, T112_V1.1, WR2, WR3E, BW14)
- RTL8710C/RTL8720C (AmebaZ2 family) (eg BW15, W701, W701H, W701M, W701P, WBR2, WBR3, CR3L, CRG1)
- RTL8720D (AmebaD family) (eg BW16, BW16E, W701D, W701DH, WBR3D, WBR3T)
- RTL872xCSM/RTL8720CS (AmebaCS family, firmware compatible with RTL8720D) (eg WBRG1, WBR3N, WBR3S)
- RTL87x1DA (AmebaDplus family, not compatible with AmebaD/RTL8720D) (eg BW20, WR11-U, WR11-2S)
- RTL87x0E (AmebaLite family) (eg PKM8710ECF)

### Espressif
- ESP32 (original), ESP32-S2, ESP32-S3, ESP32-C2, ESP32-C3, ESP32-C6 (working well)
- ESP8266/ESP8285 (1MB variant without OTA, 2MB or more with OTA)

### Transa Semi
- TR6260 (eg HLK-M20, XY-WE2S-A V1.1)
- ECR6600 (eg AXYU, AXY2S, WG236, DSM-036, CDI-WX56600A-00, BL-M6600XT1, HF-LPT6200)
- TXW81X (eg TXW817-810)
- RDA5981 (eg RDA5981AM, RDA5981BM, WRD2L, TYWRD3S, HLK-M50)
- LN8825B (eg SCW-T503)

### In Development
- XR872/XF16 (eg A9 camera)
- BK7252U (eg Tuya doorbell, A9 camera PCB)
- BK7252N (eg A9 camera)

## TXW81X Camera Sensor Support

OpenTXW81x camera sensor support is defined at build time.

Supported sensors (enabled in the current config):
- GalaxyCore: GC0308, GC0309, GC0311, GC0312, GC0328, GC0329
- OmniVision: OV2640, OV7660, OV7670, OV7725
- BYD: BF3A03, BF30A2, BF2013, BF3703, BF3720
- Hynix: HI704
- SuperPix: SP0A19, SP0828, SP0A20, SP0718
- Other: XC7011_GC1054, XC7011_H63, XC7016_H63, XCG532

## Features

OpenBeken features:

- Tasmota-like setup, configuration and experience on all supported platforms (supports common Tasmota JSON over http and MQTT, etc)
- OTA firmware upgrade system (except XR809); to use OTA, drag and drop proper OTA file on OTA field on new Web App Javascript Console
- Online builds for all platforms via Github, configurable per-user build system, also supports Docker builds
- MQTT compatibility with Home Assistant (with both Yaml generator and HA Discovery)
- Support for multiple relays, buttons, leds, inputs and PWMs, everything fully scriptable
- Driver system for custom peripherals, including TuyaMCU, I2C bus and BL0942, BL0937 power metering chips, Motor Driver Bridge
- Hardware and software I2C support. For example AHT30, CHT8305, BME680, TC74 temperature and humidity sensors, MCP23017 port expander, PCF8574T LCD 2x16.
- Hardware and software SPI support. For example BL0942SPI.
- NTP time from network (can be used with TH06 and other TuyaMCU devices), can run any script on selected weekday hour:minute:second
- Dedicated TuyaMCU support with extra TuyaMCU analyzer tool for decoding new devices
- Support for TuyaMCU Battery Powered devices protocol (TuyaMCU enables WiFi module only to report the state, eg. for door sensors, water sensors)
- RGBCW LED lighting control compatible with Home Assistant (including PWM LEDs, and SM2135, BP5758, SM15155)
- LittleFS integration for scripts and large files (you can write scripts there, you can host a page there with REST interface control of device)
- Command line system for starting and configuring drivers, for controlling channels, etc
- Short startup command (up to 512 characters) storage in flash config, so you can easily init your drivers (eg. BL0942) without LittleFS
- Advanced scripting and events system (allows you to mirror Tasmota rules, for example catch button click, double click, hold)
- Easily configurable via commands
- Thanks to keeping Tasmota standard, OBK has basic compatibility with ioBroker and similar systems through TELE/STAT/CMND MQTT packets, Tasmota Control app is also supported
- DDP lighting protocol support ("startDriver DDP" in autoexec.bat/short startup command), works with xLights
- Can be scripted to even work with shutters, see also second shutters script
- Password-protected Web security
- Advanced deep sleep with GPIO/timer wakeup and hybrid power save systems, fully scriptable, can be configured to last longer than Tuya
- Supports automatic GPIO setup with Tuya GPIO extraction, cloudcutter templates, can also import/export OpenBeken templates, you can also use GPIODoctor to find out GPIO roles quickly
- Advanced and custom drivers like synchronized PWM groups with configurable dead time
- WS2812B support, see scripting tutorial
- LFS and REST API allows you to create and host a custom HTML+CSS+JS page on device with a custom GUI/display of channels/TuyaMCU dpIDs
- can control 'smart lab organiser drawers' with a custom drawers driver, see full presentation
- Sensors: DHT11, DHT12, DHT21, DHT22, AHT10, AHT2X, AHT3X, SHT3X, CHT83XX, DS18B20, BMP280, BME280, BME680
- Can draw customizable charts directly on device, see tutorial
- Berry scripting option (not enabled by default)
- Can run on Windows with device simulator/schematic drawer, see tutorial
- Per-platform code build self-checks
- Full conversion for Tuya Matter devices
- and much more

## Supported Devices/Templates List

Now with 800+ entries!

We have our own interactive devices database that is maintained by users. The database is also accessible from inside our firmware (but requires internet connection to fetch).

Have device not yet listed? HELP US, submit a teardown and get free SD card and gadgets set!

## Building

OpenBeken supports online builds for all platforms (BK7231T, BK7231N, BK7238, XR809, BL602, W600, W800, ESP32, RTL8710A, RTL8710B, RTL87X0C, RTL8720D/CS, TR6260, ECR6600, LN882H), but if you want to compile it yourself, see BUILDING.md.

## Flashing

See GUI easy flash tool for BK7231N, BK7231T, BK7231M, BK7238, BK7252N, BK7252U, BL2028N, T34, BL602, ECR6600, LN882H, RDA5981, RTL8710B, RTL8710C, RTL8720D / RTL8720CS, W800, and W600 (write-only). Also see FLASHING.md.

Repository of flash tools for all other supported platforms.

TXW81X requires either CK-Link or STM32F103 (64kb flash or more).

## Links

- GitHub: https://github.com/openshwprojects/OpenBK7231T_App
- Supported Devices List: https://openbekeniot.github.io/webapp/devicesList.html
- Elektroda forum: https://www.elektroda.com/
- Youtube Channel: https://www.youtube.com/@elektrodacom
- Flash Tool: https://github.com/openshwprojects/BK7231GUIFlashTool
- TuyaMCU Analyzer: https://github.com/openshwprojects/TuyaMCUAnalyzer
