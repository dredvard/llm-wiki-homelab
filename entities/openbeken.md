---
title: OpenBeken
created: 2026-04-08
updated: 2026-04-08
type: entity
tags: [openwrt, homelab, router, self-hosted, wireless]
sources: [raw/articles/openbeken-2026-04-08.md]
---

OpenBeken (also known as OpenBK7231T_App) is an open-source firmware alternative to Tasmota and ESPHome for modern Tuya-based IoT modules and devices. It provides MQTT and Home Assistant compatibility, making it popular for homelab automation and self-hosted device control.

## Overview

OpenBeken started as a firmware for BK7231T chips but has evolved into a multi-platform application supporting 30+ chipsets from multiple vendors including Espressif, Beken, Realtek, WinnerMicro, and Bouffalo Lab.

## Key Features

- Tasmota-like setup and configuration experience
- MQTT compatibility with [[openwrt]] and Home Assistant (including HA Discovery)
- OTA (Over-The-Air) firmware upgrade system
- Support for 800+ device templates in user-maintained database
- Advanced scripting and events system
- TuyaMCU protocol support for decoding proprietary Tuya devices
- Driver system for custom peripherals (I2C, SPI, sensors)
- RGBCW LED lighting control
- Power metering support (BL0942, BL0937 chips)
- REST API and LittleFS for custom web interfaces

## Supported Platforms

OpenBeken supports firmware builds for 30+ chipsets including:

**Espressif:** ESP32 (all variants), ESP8266/ESP8285
**Beken:** BK7231T, BK7231N, BK7231M, BK7238, BL2028N
**Realtek:** RTL8710B, RTL8710C, RTL8720D/CS, RTL87x0E
**WinnerMicro:** W600, W800, W803
**Bouffalo Lab:** BL602, BL616/BL618, TG7100C
**Xradiotech:** XR809, XR806
**Lightning Semi:** LN882H, LN8825B
**Transa Semi:** TR6260, ECR6600, RDA5981, TXW81X

## Device Flashing

OpenBeken provides GUI flash tools for most supported chipsets (BK7231N, BK7231T, BK7231M, BK7238, BL2028N, T34, BL602, ECR6600, LN882H, RDA5981, RTL8710B, RTL8710C, RTL8720D/CS, W800, W600). Additional flash tools available for other platforms.

TXW81X requires CK-Link or STM32F103 for flashing.

## Comparison to Alternatives

While not directly covered in current sources, OpenBeken competes with:
- Tasmota (similar experience, different chip support)
- ESPHome (Python-based configuration, Espressif-focused)
- [[openwrt]] (full router OS vs device firmware)
- Stock Tuya firmware (proprietary, cloud-dependent)

## Resources

- GitHub: https://github.com/openshwprojects/OpenBK7231T_App
- Device Database: https://openbekeniot.github.io/webapp/devicesList.html
- Flash Tool: https://github.com/openshwprojects/BK7231GUIFlashTool
- Forum: https://www.elektroda.com/
