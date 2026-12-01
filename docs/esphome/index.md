# ESPHome

[ESPHome](https://esphome.io) turns an ESP32 into a smart device from a short YAML file. MajorDom's ESPHome is a superset of it: every ESPHome config works as it is, and MajorDom adds encrypted pairing and secure provisioning on top. New to ESPHome? Visit [esphome.io](https://esphome.io/guides/getting_started_command_line/) for the basics: YAML, boards, sensors. This page covers only what MajorDom adds and does differently.

## Let an AI assistant write the config

Give an AI assistant this prompt; the link is every ESPHome page of these docs in one file:

```text
Write an ESPHome config for a MajorDom device.
Follow https://docs.majordom.io/esphome/llms.txt: use the MajorDom components, and the entity options for the app.
Board: <your board>. Network: <Wi-Fi from the Hub, Wi-Fi from secrets.yaml, or Thread>.
It should: <what the device does, on which pins>.
```

## What MajorDom adds

- **Encrypted pairing and secure provisioning.** The Hub finds a new device over Bluetooth, pairs over an encrypted link, and hands it its Wi-Fi or Thread network, then sets the device's API key. The network credentials and the API key never need to be in the firmware. This is an option, not a rule: Wi-Fi from your `secrets.yaml` works as usual. Other secrets, such as an OTA password or a web server login, still come from your YAML.
- **A setup code, optional.** An 8-digit code built into the device and printed on it. With one, the app asks for it, and only a Hub that knows it can set the device up; the code never crosses the air. Without one, the handover is still encrypted, but any Hub in Bluetooth range can take the device, unless an `authorizer` button guards it. The code is passed at build time, never written in the YAML.
- **Thread provisioning.** An ESP32-C6, C5 or H2 joins the Hub's Thread network, handed over the same way as Wi-Fi.
- **Discovery.** The Hub finds new devices over Bluetooth, and devices already on its network over mDNS.

These come from the [MajorDom components](components.md).

## What is different

- **`api:` is required.** The Hub talks to the device over the ESPHome native API only. `encryption: {}` leaves the key to the Hub. A key of your own (`encryption: key:`) works too: the app then asks for it.
- **Factory reset returns the device to setup.** A [`factory_reset`](https://esphome.io/components/button/factory_reset/) button erases the network and the key, and the device can be set up again.
- **Almost every entity is supported:** lights, switches, sensors, covers, fans, climate, locks, valves, water heaters, alarm panels, numbers, selects, text, dates and times, buttons and more. Firmware updates are hidden from the device screen. Not yet: cameras and images, sound and streams, events, raw infrared and radio frames.

## Choose a network

| Network | Boards | Component | The Hub needs |
|---|---|---|---|
| Wi-Fi, from the Hub | any ESP32 | [`esp32_improv`](ble-provisioning.md) | a Wi-Fi network in its settings |
| Wi-Fi, from `secrets.yaml` | any ESP32 | ESPHome's [`wifi`](https://esphome.io/components/wifi/) | the same network, nothing to hand over |
| Thread | ESP32-C6, C5, H2 | [`thread_provisioning`](thread-provisioning.md) | its Thread border router |
| Ethernet | boards with an Ethernet port | ESPHome's [`ethernet`](https://esphome.io/components/ethernet/) | the same LAN, nothing to hand over |

## Hello world

The simplest way to a working device: one switch. You need an ESP32 with a USB cable, and Python 3.11 or newer.

1. Install ESPHome: `pip install esphome`.
2. Save this template as `hello.yaml`. Set `board` to [yours](https://registry.platformio.org/platforms/platformio/espressif32/boards). Keep one network block: A is on, B and C are commented out. Each block stands alone, so deleting one never breaks another.

    ```yaml
    # ===================== Base: every device =====================
    esphome:
      name: hello-majordom

    esp32:
      board: esp32-c3-devkitm-1
      framework:
        type: esp-idf

    logger:

    api:
      encryption: {}  # no key: the Hub sets one when it pairs

    # ===================== Network: keep one block =====================

    # --- A. Wi-Fi from the Hub, over Bluetooth (any ESP32) ---
    external_components:
      - source: github://MajorDom-Systems/esphome-components@develop
        components: [esp32_improv, ble_link_security, setup_code]

    wifi:  # no networks: the Hub sends its own

    esp32_improv:
      authorizer: none
      setup_code: ${setup_code}  # passed at build time; delete this line to go without a code

    esp32_ble:  # an encrypted Bluetooth link for the handover
      auth_req_mode: sc_only
      min_key_size: 16
      max_key_size: 16

    ble_link_security:
      characteristics:
        - service: 00467768-6228-2272-4663-277478268000  # Improv
          characteristic: 00467768-6228-2272-4663-277478268003  # carries the Wi-Fi password
    # --- end of A ---

    # --- B. Wi-Fi from your secrets.yaml (nothing to hand over) ---
    # wifi:
    #   ssid: !secret wifi_ssid
    #   password: !secret wifi_password
    # --- end of B ---

    # --- C. Thread from the Hub, over Bluetooth (ESP32-C6, C5, H2) ---
    # external_components:
    #   - source: github://MajorDom-Systems/esphome-components@develop
    #     components: [thread_provisioning, ble_link_security, setup_code]
    #
    # network:
    #   enable_ipv6: true
    #
    # openthread:
    #   network_key: 0xa300cb8d731d79235840c890f3926d74  # a placeholder: the Hub sends its own
    #
    # thread_provisioning:
    #   authorizer: none
    #   setup_code: ${setup_code}  # delete this line to go without a code
    #
    # esp32_ble:
    #   auth_req_mode: sc_only
    #   min_key_size: 16
    #   max_key_size: 16
    # --- end of C ---

    # ===================== Your device =====================
    switch:
      - platform: template
        name: "Hello Switch"
        optimistic: true

    button:
      - platform: factory_reset
        name: "Factory Reset"
    ```

3. With block A or C, make a setup code and write it on the board (skip this without a code, or with block B):

    ```sh
    python3 -c "import secrets; c = f'{secrets.randbelow(10**8):08d}'; print(c[:4] + '-' + c[4:])"
    ```

4. Plug the board in over USB, then build and flash it. Pick the USB port when asked.

    ```sh
    esphome -s setup_code 1234-5678 run hello.yaml
    ```

    Without a setup code: `esphome run hello.yaml`.

5. In the MajorDom app, add a device. `hello-majordom` appears; select it and enter the setup code if it has one. With A or C the Hub hands it the network, and then pairs it.

Later updates go over the network with the same command.

[Thread Provisioning](thread-provisioning.md) explains the placeholder network key in block C.

## Entities that look right in the app

Each entity becomes a parameter of the device. These options decide where it shows and how it behaves:

| ESPHome option | In the app |
|---|---|
| `name` | The parameter's name. Its id comes from the name, so a rename creates a new parameter and breaks the automations using the old one. |
| `entity_category: config` or `diagnostic` | Under the device's **Settings**, off the main screen. For calibration, intervals, restart buttons, signal strength, uptime. |
| `disabled_by_default: true` | Hidden. |
| `internal: true` | Not sent to the Hub at all. For helpers that only other entities use. |
| `unit_of_measurement` | The unit: `°C`, `K`, `%`, `Pa`, `lx`, `W`, `kWh`, `J`, `A`, `V`, `Hz`, `ppm`, `µg/m³`, `m`, `m/s`, `s`, `kg` or `rpm`. Any other unit, `°F` included, shows a plain number. |
| `device_class` | The unit, when `unit_of_measurement` is not set. |
| `min_value`, `max_value`, `step` (number) | The slider's range and step. |
| `options` (select) | The choices. |
| `visual:` `min_temperature`, `max_temperature`, `temperature_step` (climate) | The target temperature's range and step. |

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

!!! tip "Pro tip"
    A tap on the device's tile runs one everyday control: a switch, light, fan, button or select. Keep only one of them on the main screen, so the tap does what you expect, and move the rest under `entity_category: config`. Above, a tap toggles the relay.

See [Parameter UX](../integrations/parameter-ux.md) for how the app places parameters.

## Troubleshooting

- **The device is not listed.** Bring it within Bluetooth range of the Hub. Once it is on the network, check that mDNS is not blocked between it and the Hub.
- **"The setup code is wrong".** Check the code you built it with. After too many wrong codes, wait a minute.
- **The device could not join the Wi-Fi.** Most ESP32 chips support only 2.4 GHz networks.
- **Pairing asks for a key and rejects it.** The config has a key of its own: enter that key, or reflash with `encryption: {}`.
