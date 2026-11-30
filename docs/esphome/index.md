# ESPHome 101

[ESPHome](https://esphome.io) turns an ESP32 into a smart device from a short YAML file. MajorDom pairs ESPHome devices from the app and controls them like any other device. This page takes you from a blank board to a paired device.

You need:

- an ESP32 board and a USB cable
- a MajorDom Hub on the same network (Wi-Fi or Ethernet)
- a computer with Chrome or Edge, or Python, to flash the board

## 1. Write the config

An ESPHome device is described by a YAML file. This one makes an ESP32 with one switch:

```yaml
esphome:
  name: my-node

esp32:
  board: esp32dev
  framework:
    type: esp-idf

logger:

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_key

switch:
  - platform: template
    name: "Test Switch"
    optimistic: true
```

- Pick the `board` that matches yours. The [ESPHome device list](https://devices.esphome.io) has most boards.
- **`api:` is required.** MajorDom talks to the device over the ESPHome native API. A device without `api:` (a web server only, for example) cannot be paired.
- `api: encryption:` is optional but recommended. Without it, anyone on your network can control the device, and the Hub logs a warning.
- Make a key with `openssl rand -base64 32` and keep it in `secrets.yaml`.

Write the file in the ESPHome dashboard (`pip install esphome`, then `esphome dashboard config/`), or by hand in any editor. The [ESPHome getting started guide](https://esphome.io/guides/getting_started_command_line/) covers both.

## 2. Flash the board

First flash is always over USB.

1. Compile the config and download the firmware. In the Device Builder, use **Install** then **Manual download**. On the command line, run `esphome compile my-node.yaml`.
2. Open [web.esphome.io](https://web.esphome.io) in Chrome or Edge, plug in the board, and choose **Connect**.
3. Choose **Install** and select the firmware file.

With the command line you can compile and flash in one step: `esphome run my-node.yaml`.

Later updates go over Wi-Fi: ESPHome flashes the device over the network with the same command.

## 3. Add it to MajorDom

The Hub finds ESPHome devices on its own. It listens for them over mDNS (`_esphomelib._tcp`), so the device only has to be on the same network as the Hub.

1. Power the device. Give it a minute to join Wi-Fi.
2. Open the MajorDom app and start adding a device. The ESPHome device appears in the list of discovered devices, under its `friendly_name` or its node name.
3. Select it and pair.
4. If the config has `encryption: key:`, the app asks for the API encryption key. Paste the key from your `secrets.yaml`.

If the config has `encryption: {}` (no key), the app asks for nothing. The Hub makes a key of its own and sets it on the device, so you never type one. From then on the device accepts only that key. If you reflash it with a key of your own, enter that key when you pair it again.

Once paired, the device shows its entities in the app: light, switch, sensor, binary sensor, text sensor, number, select, button, cover, fan and climate. Other entity types are mapped from what the device reports. Cameras and events are skipped.

The Hub reconnects by itself after a restart, and when the device goes offline and comes back.

## Thread instead of Wi-Fi

An ESP32-C6 or ESP32-H2 can join a Thread network instead of Wi-Fi. Use ESPHome's [`openthread`](https://esphome.io/components/openthread/) component. The Hub needs a Thread border router to reach it. The device is found over mDNS and paired as in step 3.

`openthread` takes the network only at build time, so each network needs its own firmware. For one firmware that gets its network at runtime, see [Thread Provisioning](thread-provisioning.md) below.

## Set up over Bluetooth (advanced)

A device does not have to know your Wi-Fi when you flash it. The Hub can give it its network over Bluetooth. This is useful when you ship the same firmware to many people.

### Wi-Fi

Build the device with ESPHome's [`esp32_improv`](https://esphome.io/components/esp32_improv/) and a `wifi:` block with no networks. The device advertises over Bluetooth. The Hub lists it as a new device, named after its node name. When you pair it, the Hub gives it its own Wi-Fi network, waits for the device to appear on the network, and pairs it as in step 3. The Hub needs a Wi-Fi network configured for this.

The Hub sends the Wi-Fi password only over an encrypted Bluetooth link. ESPHome's stock `esp32_improv` does not set one up. For a device built with it, turn on **Unencrypted Bluetooth setup** in the ESPHome integration settings, for as short a time as you can. Anyone in Bluetooth range could read the password while it is on.

### Authorize the Hub

Anyone near an unprovisioned device could try to set it up. Two ways to stop that:

- **A button.** Set `authorizer:` to a button. The device accepts the network for a minute after the button is pressed. The app tells you to press it.
- **A setup code.** The device has an 8-digit code printed on it. The app asks for it, and the Hub proves it knows the code before anything is sent. This needs the MajorDom components.

### MajorDom components

The [MajorDom ESPHome components](components.md) add the secure parts:

- [`esp32_improv`](ble-provisioning.md): ESPHome's component with setup code authentication.
- [`ble_link_security`](ble-provisioning.md#encrypted-link): makes the device accept Wi-Fi passwords and Thread keys only over an encrypted link.
- [`setup_code`](ble-provisioning.md#setup-code): the 8-digit code.
- [`thread_provisioning`](thread-provisioning.md): gives a Thread node its network over Bluetooth.

Add them to your config:

```yaml
external_components:
  - source: github://MajorDom-Systems/esphome-components@develop
    components: [esp32_improv, ble_link_security, setup_code]
```

`@develop` is the branch. These components are not in a tagged release yet.

Compile each device with its own random code, and print it on the device:

```sh
esphome -s setup_code 1234-5678 compile my-node.yaml
```

Full working configs are in the repository: [`esp32c3_improv_secure.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/develop/examples/esp32c3_improv_secure.yaml) (Wi-Fi) and [`xiao-esp32c6.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/develop/examples/xiao-esp32c6.yaml) (Thread).

## Start over

To forget Wi-Fi, Thread and the API key, add a factory reset button. The device goes back to unprovisioned.

```yaml
button:
  - platform: factory_reset
    name: "Factory Reset"
```

## Troubleshooting

- **The device is not listed.** Check it is on the same network as the Hub, and that the config has `api:`. mDNS must not be blocked between them.
- **Pairing asks for a key and rejects it.** The key must be the one in the flashed firmware. Reflash, or paste the right key.
- **"The device did not answer over Bluetooth".** Move it closer to the Hub and try again.
- **"The setup code is wrong".** Check the code printed on the device. After too many wrong codes, wait a minute.
- **The device could not join the Wi-Fi.** Most ESP32 chips support only 2.4 GHz networks. Check the network is one of those and in range.

## Reference

- [Components](components.md): the list of MajorDom components and how to add them.
- [BLE Provisioning](ble-provisioning.md): `esp32_improv`, the encrypted link and the setup code.
- [Thread Provisioning](thread-provisioning.md): a Thread node's network over Bluetooth.
- [Integration details](https://github.com/MajorDom-Systems/integration-esphome#readme): how the Hub integration maps ESPHome entities.
