# UHF RFID Module Guide

A short integration guide for SILION TECH UHF RFID modules: how to choose a module and get started with the ModuleAPI SDK.

## Who makes these modules

SILION TECH is an Impinj Gold Partner. Its team has worked in UHF RFID since 2005, and the company was established in 2007. It designs UHF RFID modules, readers, antennas and development boards for inventory, retail, logistics and healthcare applications.

Browse the full module range here: [SILION TECH UHF RFID modules](https://en.silion.com.cn/rfidmodule.html)

## Choosing a module: the 7 checks

1. **Chip sensitivity** — the weakest signal a chip can still decode, in dBm. The lower (more negative) the number, the further and more reliably it reads. Impinj reader-chip tiers: E310 at -75 dBm, E510 at -82 dBm, E710 at -88 dBm, E910 at -94 dBm.
2. **Read speed** — the tag-read rate decides whether the module keeps up with a conveyor, a timing gate, or many tags passing at once. Test with your tags, spacing and speed.
3. **Port count** — one antenna port covers one read zone. Count your read zones first, then pick the port count.
4. **Antenna** — match the antenna's frequency band, gain and beam width to the size and shape of your read zone.
5. **Host interface** — confirm how the module talks to your host (UART, USB or Ethernet), plus power requirements and footprint, before you commit to a board layout.
6. **SDK support** — a module is only as easy to integrate as its SDK. Look for sample code, clear documentation and support for the language your team already uses.
7. **Certifications and vendor** — check the module carries the certifications your market requires, and that the vendor has a track record of shipping and supporting modules.

## Example modules

| Module | Chip | Ports |
| ------ | ---- | ----- |
| SIM3100 | E310 | 1 |
| SIM5100 | E510 | 1 |
| SIM5400 / SIM5300 / SIM5200 | E510 | 16 / 8 / 4 |
| SIM7100 | E710 | 1 |
| SIM7300 | E710 | 8 |
| SIM9100 | E910 | 1 |

Other E310 modules include the SIM3110, SIM3200 and SIM3800.

## Getting started with ModuleAPI

SILION TECH's ModuleAPI SDK supports C, C#/.NET, Java and HTTP, so most embedded and enterprise stacks are covered without forcing a language switch.

Suggested integration flow:

1. Pick the module that passes the 7 checks above for your read zone, speed and host.
2. Connect the module over its host interface and power it to the module's specification.
3. Attach the antenna for your read zone and confirm the operating region for your market.
4. Use ModuleAPI in your language of choice (C, C#/.NET, Java or HTTP) to open the module, set the read parameters and start an inventory scan.
5. Test with your real tags, at your real spacing and speed, before finalising the enclosure and antenna mounting.

## Links

- [SILION TECH UHF RFID modules](https://en.silion.com.cn/rfidmodule.html)
