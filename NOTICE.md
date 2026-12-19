# Third-party notices

The MiniRCandMore robot firmware is built with open-source components. They
stay under their own licenses, and nothing in this repository's LICENSE changes
that.

| Component | Used for | License |
|---|---|---|
| Arduino-ESP32 core (Espressif) | Wi-Fi, web server, update, storage | LGPL-2.1 and Apache-2.0 (per component) |
| U8g2 (olikraus) | OLED display | BSD 2-Clause |
| Mbed TLS | Secure download and update signature check | Apache-2.0 |

Full license texts are available from each project's own repository.

Compiled firmware that contains LGPL components: the owner of a robot may ask
for the information needed to relink those components, as the LGPL requires.
Use the contact in README.md.
