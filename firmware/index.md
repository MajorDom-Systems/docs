# Peripherals Firmware

[MajorDom-Systems/firmware](https://github.com/MajorDom-Systems/firmware) holds the firmware for MajorDom peripherals and the third-party devices MajorDom supports: what each board is, which firmware it can run, and the builds themselves. CI builds every package from source and publishes it as a GitHub Release; a signed channel on GitHub Pages lists them for the Hub, the SDK and any other client.

## Browse the builds

[Open the firmware page ↗](https://majordom-systems.github.io/firmware/)

Pre-releases, prototype boards and what develop changes are hidden until **Dev** is switched on. How builds are made and released is in the [README](https://github.com/MajorDom-Systems/firmware#releases).

## Boards and packages

A **board** is a piece of hardware (a MajorDom PCB or a supported stick) with one or more **slots** for firmware. A **package** is one firmware build for one chip, and each slot lists the packages it can run. Every package declares the **protocol** it speaks (`ezsp`, `spinel`, `silabs-cpc`, `zwave-serial-api`), so the SDK can pick the driver. The repository README describes the [layout](https://github.com/MajorDom-Systems/firmware#layout), [package naming](https://github.com/MajorDom-Systems/firmware#package-naming) and [board naming](https://github.com/MajorDom-Systems/firmware#board-naming).

## The channel

| Feed                                                                           | Built from | What it holds                                                                                                 |
| ------------------------------------------------------------------------------ | ---------- | ------------------------------------------------------------------------------------------------------------- |
| [`v1/stable.json`](https://majordom-systems.github.io/firmware/v1/stable.json) | `master`   | Full releases, and master's boards and containers                                                             |
| [`v1/dev.json`](https://majordom-systems.github.io/firmware/v1/dev.json)       | `develop`  | Full releases and pre-releases, and develop's boards (prototypes included) and containers; downgrades allowed |

Each feed is self-contained: its firmware, its boards and the containers a hub runs next to its radios, pinned by digest. A hub reads one feed. Both carry a [minisign](https://jedisct1.github.io/minisign/) signature next to them (`.minisig`) and expire after 90 days unless re-signed, so a stale or tampered copy is refused. Each entry gives the file URL, its size and sha256, the protocol and the serial settings. Verify by hand:

```bash
curl -sO https://majordom-systems.github.io/firmware/v1/stable.json
curl -sO https://majordom-systems.github.io/firmware/v1/stable.json.minisig
minisign -V -P RWTsJmUaNF5r45iUoM5IH5iytacQ0dF7Je13wg8L8dOdRuU8znTbNW7d -m stable.json
```

## How MajorDom uses it

The radios become peripherals: an integration asks for a capability such as `zigbee/ezsp`, and the Hub hands over whichever stick or soldered radio runs firmware speaking that protocol. See [Peripherals](https://docs.majordom.io/integrations/peripherals/#radios).

The integration SDK bundles a copy of both feeds as an offline fallback and, on start, replaces it with the live feeds when their signatures verify. The hub's feed is `stable` unless `MAJORDOM_FIRMWARE_CHANNEL=dev`. With it the SDK recognises a plugged-in stick by its USB IDs, picks its driver by protocol, knows which firmware it can be flashed with, and runs the containers at the listed digests.

A board wired inside the hub can't announce itself, so the OS image names it: `/etc/majordom/fixed-boards` lists one board per line, a board id (`majordom/hub1-cm4/r1`) or the path of a local `board.toml` for a hand-wired kit. The SDK takes each board's slots from the feed and runs them with their default firmware's driver, serial settings and reset line. Boards can be combined, as long as they don't share a pin.

## Flashing by hand

Silicon Labs radios take the `.gbl` file over their serial port with [universal-silabs-flasher](https://github.com/NabuCasa/universal-silabs-flasher). Stop whatever holds the port first, then:

```bash
universal-silabs-flasher --device /dev/ttyUSB0 flash --firmware mg26-multipan-pa04-pa05_1.0.0.gbl
```

Check the sha256 against the channel entry before flashing. Z-Wave controllers are updated through zwave-js (`firmware_update_otw`).

## Licensing

Silicon Labs firmware is under the Silicon Labs MSLA, and its SDK and tools are never redistributed. See [Silicon Labs licensing](https://github.com/MajorDom-Systems/firmware#silicon-labs-licensing) in the README.
