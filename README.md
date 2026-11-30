[README.md](https://github.com/user-attachments/files/35591684/README.md)
# Siemens + Waveshare ESP32 Station Dashboard

An ESP32-S3-based monitoring dashboard for a Siemens S7-1200 station.
The firmware serves a local web interface, reads configured PLC and
Modbus signals, monitors digital I/O, calculates process metrics, and
can publish selected telemetry to TagoIO or an MQTT broker.

> **Hardware target:** Waveshare ESP32-S3-POE-ETH-8DI-8DO\
> **PLC interface:** Siemens S7 over ISO-on-TCP (port 102), read-only\
> **Web interface:** Served locally by the ESP32

## Contents

-   [Features](#features)
-   [Hardware and interfaces](#hardware-and-interfaces)
-   [Software requirements](#software-requirements)
-   [Build and upload](#build-and-upload)
-   [Initial configuration](#initial-configuration)
-   [Telemetry and process metrics](#telemetry-and-process-metrics)
-   [Repository layout](#repository-layout)
-   [Security and deployment notes](#security-and-deployment-notes)
-   [Limitations](#limitations)

## Features

-   Local browser dashboard with live station status and process
    metrics.
-   Siemens S7-1200 tag polling and configuration. The S7 implementation
    is read-only.
-   Eight digital inputs and eight digital outputs, including
    configurable output rules.
-   Modbus RTU over RS485 and Modbus TCP polling, using a configurable
    register list. The firmware allows one of these Modbus transports to
    be active at a time.
-   Runtime, idle time, downtime, cycle/part and reject tracking;
    configurable KPI signal roles and a custom efficiency formula.
-   Optional TagoIO publishing with selectable Siemens tags, digital
    I/O, calculated KPIs, and per-register Modbus publishing selections.
-   MQTT telemetry for local/cloud broker configurations.
-   Optional SD-card logging, Telegram notifications/control, and local
    user login.
-   Network configuration for Wi-Fi and Ethernet.

Feature availability depends on the configuration, connected hardware,
and credentials supplied by the operator.

## Hardware and interfaces

-   Waveshare ESP32-S3-POE-ETH-8DI-8DO board.
-   Siemens S7-1200 PLC reachable over the network.
-   Optional Modbus TCP server/device reachable over Ethernet or Wi-Fi.
-   Optional Modbus RTU device connected to the RS485 interface.
-   Optional SD card and configured network access for cloud services.

The firmware uses the board's W5500 Ethernet interface for the PLC-side
network. Wi-Fi is used for internet/cloud connectivity. Check that IP
addresses, subnet masks, gateways, and device addresses match your
installation and do not conflict with other equipment.

## Software requirements

Build with the Arduino IDE or a compatible Arduino build environment
configured for the ESP32-S3 board.

The source includes these libraries or platform components:

-   ESP32 Arduino core (the source comments specify ESP32-S3 Ethernet
    support for Settimino).
-   Settimino 2.1.0.
-   ArduinoJson.
-   WebSocketsClient.
-   PubSubClient.
-   ModbusMaster.
-   UniversalTelegramBot.
-   The ESP32 core's Wi-Fi, Ethernet, SPI, Wire, WebServer, Preferences,
    LittleFS, SD_MMC, HTTPClient, and secure-client components.

Use compatible versions of the libraries and board core. The source ZIP
does not pin every dependency version; if you publish or distribute the
project, consider recording the exact versions that you build and test
successfully.

## Build and upload

1.  Download or clone this repository.
2.  Open `ESP32_GUI.ino` in the Arduino IDE.
3.  Install/configure the required ESP32 board package and libraries.
4.  Create `secrets.h` as described below.
5.  Review the network and device settings in `data/config.json` before
    deploying.
6.  Build for the target ESP32-S3 Waveshare board and resolve any
    dependency/version issues for your environment.
7.  Upload the firmware to the board.
8.  Upload the contents of the `data/` directory to the board's LittleFS
    filesystem using your ESP32 filesystem upload workflow.
9.  Open the board's IP address in a browser and sign in using the
    account configured for the device.

**Back up the board's current LittleFS files before uploading a
filesystem image.** A filesystem upload can replace files already stored
on the device, including its live configuration and logs.

## Initial configuration

### Wi-Fi credentials

Copy `secrets.example.h` to `secrets.h` in the same directory as the
sketch, then replace the placeholder values:

``` cpp
#pragma once
#define WIFI_SSID     "your-wifi-name"
#define WIFI_PASSWORD "your-wifi-password"
```

The firmware can also save Wi-Fi credentials through the local Network
Configuration page. Saved credentials are stored in ESP32
NVS/Preferences and take precedence over the compile-time fallback
values. Keep `secrets.h` as a fallback unless you deliberately change
the firmware's credential handling.

### Device and PLC configuration

Review `data/config.json` for the Siemens PLC address, enabled tags,
Ethernet settings, Modbus TCP settings, RS485 settings, and I/O topic
names. These values are installation-specific; replace the example
values with those appropriate for your station.

The local dashboard includes pages for PLC configuration, network
configuration, Modbus, signals, KPIs, TagoIO, SD-card logging, and
Telegram settings. Use the UI to configure supported settings where
possible.

### KPI signal mapping

KPI calculations depend on the configured signal roles (start, stop,
emergency, cycle start/end, and reject). Confirm that each role points
to the correct input, Siemens tag, or supported Modbus signal and that
its active/inactive polarity matches the actual station wiring and PLC
logic. Validate the resulting metrics against known station behavior
before relying on them.

## Telemetry and process metrics

TagoIO publishing is optional. Configure the device token and
region/endpoint in the local TagoIO settings, then select the variables
to publish. Do not commit a real token.

The project can publish configured Siemens tags, digital I/O states,
selected Modbus registers, and supported calculated metrics. The TagoIO
device's data records are the source for dashboards built in TagoIO. For
reusable dashboards, use the platform's dashboard distribution/template
features and have each recipient connect their own device.

MQTT settings are configurable in the local interface. The firmware
supports the configured broker/transport mode; ensure the broker
endpoint, authentication, and network route are appropriate for your
deployment.

## Repository layout

``` text
.
├── ESP32_GUI.ino          # ESP32 firmware
├── secrets.example.h      # Wi-Fi credential template; copy to secrets.h
└── data/
    ├── config.json        # Default/sample configuration
    ├── index.html         # Main dashboard
    ├── iot.html            # I/O and IoT configuration
    ├── kpi.html            # KPI configuration
    ├── modbus.html         # Modbus configuration
    ├── signals.html       # Signal configuration
    ├── tagoio.html        # TagoIO configuration
    ├── sdcard.html        # SD-card logging interface
    ├── telegram.html      # Telegram configuration
    ├── style.css          # Shared styles
    └── ...                # Supporting assets and configuration files
```

## Security and deployment notes

-   Never commit `secrets.h`, Wi-Fi passwords, TagoIO device tokens,
    Telegram bot tokens, or other credentials.
-   Before publishing, inspect `data/config.json`, `data/telegram.json`,
    `data/users.json`, and any local logs for site-specific IP
    addresses, usernames, passwords, tokens, or operational information.
    Commit sanitized examples rather than live configuration.
-   Use a unique password for the local dashboard and change any
    example/default account credentials before connecting the device to
    a shared network.
-   Keep the Siemens interface read-only unless you intentionally modify
    and validate the firmware for a different use case.
-   Do not expose the dashboard or PLC network directly to the public
    internet. Use appropriate network segmentation and secure
    remote-access methods.
-   Verify output polarity and safety interlocks at the machine before
    enabling any digital-output automation.

## Limitations

-   Siemens S7 reads are limited to the process-image input/output bytes
    implemented in this firmware; the source currently defines a
    two-byte I/Q process-image reader.
-   Modbus communication requires the target device's register map,
    correct function codes, addresses, data types, scaling, and
    serial/network settings. It does not discover device variables
    automatically.
-   RS485 and Modbus TCP share the configured register list and are
    mutually exclusive in the current firmware.
-   KPI values depend on correct signal mapping, polarity, and station
    behavior. They are monitoring metrics, not a safety-rated control
    system.
-   This repository does not include credentials for your Wi-Fi, TagoIO,
    Telegram, or MQTT services.

