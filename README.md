# HeroPropsProtocol

> The "Cosmic Cube" of the Hero Props Ecosystem.

**HeroPropsProtocol** is a lightweight, robust communication layer designed for controlling animatronic props, droids, and swarm robots using ESP-NOW (ESP32). It provides a reliable, low-latency, connectionless protocol with safety features built-in.

## 🌟 Features
*   **ESP-NOW Core**: Connectionless, instant pairing, low latency.
*   **Safety First**: Built-in Watchdog Timer (1000ms), Instant E-Stop Broadcast.
*   **Swarm Ready**: Group IDs, Broadcast addressing, and specific Device ID targeting.
*   **Integrity**: CRC32 Checksums and Sequence Number validation to prevent replay attacks and corruption.
*   **Flexible Payloads**: Dedicated message types for Drive (Tank/Arcade), Actions, Configuration, and DMX Lighting.

## 📦 Installation (PlatformIO)

**Recommended**: Add to your `platformio.ini` to pull specific versions safely.

```ini
lib_deps =
    https://github.com/HeroPropsProtocol.git#v1.0.0
```

*Note: Replace URL with your actual GitHub repo URL once pushed.*

## 🚀 Usage

```cpp
#include "HeroPropsProtocol.h"

HeroPropsProtocol radio;

void setup() {
    // Initialize as Robot (ID 2, Group 1)
    radio.begin(2, 1, false);

    // Register Callback
    radio.onReceive([](const HpHeader& header, const uint8_t* data, size_t len) {
        if (header.msgType == HP_MSG_DRIVE) {
             const HpPayloadDrive* drive = (const HpPayloadDrive*)data;
             // Drive motors...
        }
    });
}

void loop() {
    radio.update(); // Handle Watchdogs
}
```

## 📜 License
Private / Hero Props Internal.
