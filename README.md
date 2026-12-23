<div align="center">

<img src="docs/assets/hero.svg" width="180" alt="Flipper Zero Lab"/>

# Flipper Zero Lab

**Firmware forks, apps, databases and notes for Flipper Zero research**

<p>
  <img src="https://img.shields.io/badge/Hardware-Flipper%20Zero-FF8C00?style=flat-square" alt="Hardware"/>
  <img src="https://img.shields.io/badge/Firmware-Momentum-9333EA?style=flat-square" alt="Firmware"/>
  <img src="https://img.shields.io/badge/Submodules-14-success?style=flat-square" alt="Submodules"/>
  <img src="https://img.shields.io/badge/Bands-125kHz%20%7C%20Sub--GHz%20%7C%20BLE%20%7C%2013.56MHz-blue?style=flat-square" alt="Bands"/>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="License"/>
</p>

<p>
  <code>Sub-GHz</code> · <code>NFC</code> · <code>RFID</code> · <code>Infrared</code> · <code>iButton</code> · <code>BadUSB</code> · <code>BLE</code> · <code>SDR</code> · <code>RKE</code> · <code>PKES</code>
</p>

</div>

---

## What's here

Flipper Zero firmware forks, app collections and protocol databases as 14 git submodules, each pinned to one commit, and notes in [`docs/`](docs/) on RF protocols, smart keys, the SD card layout and the differences between the firmwares.

This is personal research material, not a product. It is for backing up and recovering your own Flipper Zero, for looking into RF devices you own (key fobs, garage remotes, RFID and iButton keys) and for learning about wireless security.

## Quickstart with agents

```sh
claude "Set up https://github.com/hletrd/flipperzero by following its docs/agent-quickstart.md"
```

Codex and other coding agents take the same text.

## Slowstart for humans

You need git, make, curl and Python 3. The scripts for the SD card and the device status are written for macOS.

```bash
git clone https://github.com/hletrd/flipperzero.git
cd flipperzero
make help                                            # all targets
git submodule update --init --recursive forks/momentum    # only the Momentum firmware
make build-momentum                                  # build it, no Flipper needed
```

The build needs about 3 GB of disk and took 25 minutes with 8 threads. The finished update package is in `forks/momentum/dist/f7-C/`.

With the Flipper connected over USB:

```bash
make flipper-status      # is it there?
make flash-momentum      # build and flash Momentum, replaces the firmware on the Flipper
```

To fill an SD card with apps and databases, fetch all 14 submodules first (`make submodules`, several GB), put the card in a reader and run `make sd-deploy`.

## Repo layout

```
.
├── forks/                      Custom firmware forks (submodules)
│   ├── upstream-firmware/      flipperdevices/flipperzero-firmware (stock OFW)
│   ├── momentum/               Next-Flip/Momentum-Firmware
│   ├── momentum-apps/          Next-Flip/Momentum-Apps
│   ├── unleashed/              DarkFlippers/unleashed-firmware
│   ├── roguemaster/            RogueMaster/flipperzero-firmware-wPlugins
│   ├── syberxspace-firmware/   SyberxSpace/flipperzero-firmware-wPlugins-noG
│   ├── evilcrowrf/             h-RAT/EvilCrowRF_Custom_Firmware_CC1101_FlipperZero
│   ├── awesome-flipperzero/    djsime1/awesome-flipperzero (index of all things)
│   ├── uberguidoz-flipper/     UberGuidoZ/Flipper (apps + Sub-GHz/NFC/IR/BadUSB DBs)
│   ├── flipper-irdb/           logickworkshop/Flipper-IRDB (community IR database)
│   ├── flipperzero-goodies/    wetox-team/flipperzero-goodies (intercom keys)
│   └── flipper-starnew/        glutesha/Flipper-Starnew (iButton/RFID key collection)
├── apps/                       Standalone apps (submodules)
│   ├── tpms/                   wosk/flipperzero-tpms
│   └── bruteforce/             tobiabocchi/flipperzero-bruteforce (sub-file generator)
└── docs/                       Notes
```

## Scripts & Makefile

| Target | Purpose |
|---|---|
| `make submodules` | init + pull all 14 submodules |
| `make flash-momentum` | build + flash Momentum firmware |
| `make flash-stock` | build + flash stock OFW |
| `make build-apps` | build the custom apps against the Momentum SDK, from `forks/momentum-apps/` if they are there, otherwise from `apps/`; needs `ufbt` (set `UFBT=` to its path) |
| `make sd-deploy` | one-shot SD card init (Momentum DBs + UberGuidoZ + IRDB + bruteforce + keys) |
| `make sd-clean` | strip macOS metadata (AppleDouble, .DS_Store, Spotlight) |
| `make sd-backup` | back up user captures from SD to `~/flipperzero-sd-backup/<timestamp>/` |
| `make flipper-status` | detect Flipper / DFU presence |

Override SD path: `make sd-deploy SD="/Volumes/My Card"`

## Documentation

The notes are in [`docs/`](docs/):

- [`docs/firmware/comparison.md`](docs/firmware/comparison.md): which firmware for which use
- [`docs/firmware/installation.md`](docs/firmware/installation.md): install with fbt, qFlipper or the web updater
- [`docs/firmware/recovery.md`](docs/firmware/recovery.md): recovery over DFU
- [`docs/research/`](docs/research/): Sub-GHz, NFC, RFID, IR, iButton, BadUSB and BLE
- [`docs/cars/`](docs/cars/): car key fobs (RKE, PKES, smart keys)
- [`docs/sd-card/`](docs/sd-card/): SD card layout, deployment and problems with macOS on FAT
- [`docs/hardware/`](docs/hardware/): Flipper Zero, Proxmark3 RDV4 and other tools
- [`docs/legal/`](docs/legal/): ethics and regulations

## Hardware references

| Device | Role |
|---|---|
| **Flipper Zero** (STM32WB55, CC1101 + ST25R3916 + RFM69-style LF) | Main target, all firmware |
| **Proxmark3 RDV4** | LF/HF RFID and NFC analysis that the Flipper cannot do |
| **microSD reader** | Bulk data deployment to Flipper SD card (USB CDC is too slow) |

## License

This meta-repo's own contents (docs, README, hero, build glue) are MIT. Each submodule keeps its own license.

---

<div align="center">
<sub>Personal research repo. Use Flipper Zero responsibly. See <a href="docs/legal/">docs/legal</a>.</sub>
</div>
