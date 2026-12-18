# ESPHome

[ESPHome](https://esphome.io) turns an ESP32 into a smart device from a short YAML file. MajorDom's ESPHome is a superset of it: every ESPHome config works as it is, and MajorDom adds encrypted pairing and secure provisioning on top.

## Let an AI assistant write the config

Give an AI assistant this prompt; the link is every ESPHome page of these docs in one file:

```text
Write an ESPHome config for a MajorDom device.
Follow https://docs.majordom.io/esphome/llms.txt: use the MajorDom components, and the entity options for the app.
Board: <your board>. Network: <Wi-Fi provisioned over Bluetooth, Wi-Fi from secrets.yaml, or Thread>.
It should: <what the device does, on which pins>.
```

## What MajorDom adds

- **Encrypted pairing and secure provisioning.** The Hub finds a new device over Bluetooth, pairs over an encrypted link, and hands it its Wi-Fi or Thread network, then sets the device's API key. The network credentials and the API key never need to be in the firmware. This is an option, not a rule: Wi-Fi from your `secrets.yaml` works as usual.
- **A setup code, optional.** An 8-digit code built into the device. With one, the app asks for it, and only a Hub that knows it can set the device up; the code never crosses the air. Without one, the handover is still encrypted, but any Hub in Bluetooth range can take the device, unless an `authorizer` button guards it. The code is passed at build time, never written in the YAML.
- **Thread provisioning.** An ESP32-C6, C5 or H2 joins the Hub's Thread network, handed over the same way as Wi-Fi.
- **Discovery.** The Hub finds new devices over Bluetooth, and devices already on its network over mDNS.

These come from the [MajorDom components](https://docs.majordom.io/esphome/components/index.md).

## What is different

- **`api:` is required.** The Hub talks to the device over the ESPHome native API only. `encryption: {}` leaves the key to the Hub. A key of your own (`encryption: key:`) works too: the app then asks for it.
- **Factory reset returns the device to setup.** A [`factory_reset`](https://esphome.io/components/button/factory_reset/) button erases the network and the key, and the device can be set up again.
- **Almost every entity is supported by MajorDom:** lights, switches, sensors, covers, fans, climate, locks, valves, water heaters, alarm panels, numbers, selects, text, dates and times, buttons and more. Firmware updates are hidden from the device screen. The others, such as cameras and images, sound and streams, events, raw infrared and radio frames, keep working on the device; MajorDom just doesn't recognize them yet.

## Choose a network

| Network                            | Boards                       | What to add                                                                                                                                                                                                                         | The Hub needs                          |
| ---------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| Wi-Fi, provisioned over Bluetooth  | any ESP32                    | package [`wifi-provision.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/master/packages/wifi-provision.yaml), [`esp32_improv`](https://docs.majordom.io/esphome/ble-provisioning/index.md) inside               | a Wi-Fi network in its settings        |
| Wi-Fi, from `secrets.yaml`         | any ESP32                    | ESPHome's [`wifi`](https://esphome.io/components/wifi/)                                                                                                                                                                             | the same network, nothing to hand over |
| Thread, provisioned over Bluetooth | ESP32-C6, C5, H2             | package [`thread-provision.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/master/packages/thread-provision.yaml), [`thread_provisioning`](https://docs.majordom.io/esphome/thread-provisioning/index.md) inside | its Thread border router               |
| Ethernet                           | boards with an Ethernet port | ESPHome's [`ethernet`](https://esphome.io/components/ethernet/)                                                                                                                                                                     | the same LAN, nothing to hand over     |

## Hello world

The simplest way to a working device: one switch. You need an ESP32 with a USB cable, and Python 3.11 or newer.

1. Install ESPHome 2026.9.1, the version the MajorDom components are built for:

   ```sh
   pip install esphome==2026.9.1
   ```

   2. Save this as `hello.yaml`. Set `board` to [yours](https://registry.platformio.org/platforms/platformio/espressif32/boards).

   ```yaml
   esphome:
     name: hello-majordom

   esp32:
     board: esp32-c3-devkitm-1
     framework:
       type: esp-idf

   packages:  # the network: keep one
     wifi-provision: github://MajorDom-Systems/esphome-components/packages/wifi-provision.yaml@master
     # thread-provision: github://MajorDom-Systems/esphome-components/packages/thread-provision.yaml@master  # ESP32-C6, C5, H2

   switch:
     - platform: template
       name: "Hello Switch"
       optimistic: true

   button:
     - platform: factory_reset
       name: "Factory Reset"
   ```

   The package is the network part of the device: the MajorDom components, `api:` with the key left to the Hub, and the Bluetooth handover. See [`wifi-provision.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/master/packages/wifi-provision.yaml) and [`thread-provision.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/master/packages/thread-provision.yaml). Anything you set in your own file overrides it, for example `logger: level: DEBUG`.

1. Plug the board in over USB, then build and flash it. Pick the USB port when asked.

   Without a setup code, any Hub in Bluetooth range can set the device up:

   ```sh
   esphome run hello.yaml
   ```

   With a setup code, only a Hub that knows it can. Make one, write it on the board, and build with it:

   ```sh
   python3 -c "import secrets; c = f'{secrets.randbelow(10**8):08d}'; print(c[:4] + '-' + c[4:])"
   esphome -s setup_code <your code> run hello.yaml
   ```

1. In the MajorDom app, add a device. `hello-majordom` appears; select it and enter the setup code if it has one. The Hub hands it the network, and then pairs it.

Later updates go over the network with the same command.

## Reflashing

A reflash, over the network or USB, keeps the device paired: the network the Hub handed over, the API key it set, and the device's place in the app, even after you edit the YAML or rename the device. Pairing is lost only when:

- **The flash is erased**, for example by a web flasher's "erase" option. It's the same as a factory reset: remove the device in the app, then set it up again.
- **The API key changes:** a key of your own replaces `encryption: {}`, or your key is edited. The app asks for the new key.
- **The network changes:** Wi-Fi provisioned over Bluetooth, from `secrets.yaml`, or Thread. Remove the device in the app and set it up again.

Renaming an entity keeps the pairing, but creates a new parameter: automations using the old one stop working.

For more components, other ways to flash, and the finer details of the YAML, see the [ESPHome docs](https://esphome.io/components/).

## Entities that look right in the app

Each entity becomes a parameter of the device. These options decide where it shows and how it behaves:

| ESPHome option                                                               | In the app                                                                                                                                                                  |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                       | The parameter's name. Its id comes from the name, so a rename creates a new parameter and breaks the automations using the old one.                                         |
| `entity_category: config` or `diagnostic`                                    | Under the device's **Settings**, off the main screen. For calibration, intervals, restart buttons, signal strength, uptime.                                                 |
| `disabled_by_default: true`                                                  | Hidden.                                                                                                                                                                     |
| `internal: true`                                                             | Not sent to the Hub at all. For helpers that only other entities use.                                                                                                       |
| `unit_of_measurement`                                                        | The unit: `°C`, `K`, `%`, `Pa`, `lx`, `W`, `kWh`, `J`, `A`, `V`, `Hz`, `ppm`, `µg/m³`, `m`, `m/s`, `s`, `kg` or `rpm`. Any other unit, `°F` included, shows a plain number. |
| `device_class`                                                               | The unit, when `unit_of_measurement` is not set.                                                                                                                            |
| `min_value`, `max_value`, `step` (number)                                    | The slider's range and step.                                                                                                                                                |
| `options` (select)                                                           | The choices.                                                                                                                                                                |
| `visual:` `min_temperature`, `max_temperature`, `temperature_step` (climate) | The target temperature's range and step.                                                                                                                                    |

```yaml
switch:
  - platform: gpio
    pin: GPIO5
    name: "Relay"  # the everyday control, on the main screen
  - platform: template
    name: "Child Lock"
    entity_category: config  # under Settings
    optimistic: true

sensor:
  - platform: dht
    pin: GPIO4
    temperature:
      name: "Temperature"  # a reading on the main screen, in °C
    humidity:
      name: "Humidity"
  - platform: wifi_signal
    name: "Wi-Fi Signal"
    entity_category: diagnostic  # under Settings

number:
  - platform: template
    name: "Report Interval"
    entity_category: config
    unit_of_measurement: s
    min_value: 10
    max_value: 600
    step: 10
    optimistic: true
```

Pro tip

A tap on the device's tile runs one everyday control: a switch, light, fan, button or select. Keep only one of them on the main screen, so the tap does what you expect, and move the rest under `entity_category: config`. Above, a tap toggles the relay.

See [Parameter UX](https://docs.majordom.io/integrations/parameter-ux/index.md) for how the app places parameters.

## Troubleshooting

- **The device is not listed.** Bring it within Bluetooth range of the Hub. Once it is on the network, check that mDNS is not blocked between it and the Hub.
- **"The setup code is wrong".** Check the code you built it with. After too many wrong codes, wait a minute.
- **The device could not join the Wi-Fi.** Most ESP32 chips support only 2.4 GHz networks.
- **Pairing asks for a key and rejects it.** The config has a key of its own: enter that key, or reflash with `encryption: {}`.
