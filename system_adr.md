# System ADR

Diagrams: see [`readme.md`](readme.md).

### §1. The phone is the Bluetooth bridge
Health devices (scale, cuff) reach the system through the phone app, a privileged system app on our ROM. ESP32 BLE proxies are dev-only.
