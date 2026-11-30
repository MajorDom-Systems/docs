# ESPHome

[ESPHome](https://esphome.io) turns an ESP32 into a smart device from a short YAML file. MajorDom pairs ESPHome devices from the app and controls them like any other device. New to ESPHome? Visit [esphome.io](https://esphome.io/guides/getting_started_command_line/) for the basics: YAML, boards, sensors. This page covers only what MajorDom adds and does differently.

## What is different in MajorDom

- **No secrets in the firmware.** A device ships without a network and without an API key. The Hub gives it its Wi-Fi or Thread network over Bluetooth, and sets its API key when it pairs. There is no `secrets.yaml`.
- **The MajorDom components are always there.** Every config adds [esphome-components](components.md): they keep the network handover encrypted and tied to the device's setup code.
- **A setup code per device.** An 8-digit code is built into each device and printed on it. The app asks for it, and only a Hub that knows it can set the device up. The code is passed at build time, never written in the YAML.
- **`api:` is required.** The Hub talks to the device over the ESPHome native API only. `encryption: {}` leaves the key to the Hub. A key of your own (`encryption: key:`) works too: the app then asks for it.
- **Discovery is automatic.** The Hub finds new devices over Bluetooth, and devices already on its network over mDNS.
- **Factory reset = unprovisioned.** A [`factory_reset`](https://esphome.io/components/button/factory_reset/) button erases the network and the key, and the device can be set up again.

Supported entities: light, switch, sensor, binary sensor, text sensor, number, select, button, cover, fan and climate. Cameras and events are skipped.

## Choose a network

| Network | Boards | Component | The Hub needs |
|---|---|---|---|
| Wi-Fi | any ESP32 | [`esp32_improv`](ble-provisioning.md) | a Wi-Fi network in its settings |
| Thread | ESP32-C6, C5, H2 | [`thread_provisioning`](thread-provisioning.md) | its Thread border router |
| Ethernet | boards with an Ethernet port | ESPHome's [`ethernet`](https://esphome.io/components/ethernet/) | the same LAN, nothing to hand over |

## Hello world

The simplest way to a working device: one switch, set up over Wi-Fi. You need an ESP32 with a USB cable, and Python 3.11 or newer.

1. Install ESPHome: `pip install esphome`.
2. Save this as `hello.yaml`. Set `board` to [yours](https://registry.platformio.org/platforms/platformio/espressif32/boards).

    ```yaml
    esphome:
      name: hello-majordom

    esp32:
      board: esp32-c3-devkitm-1
      framework:
        type: esp-idf

    external_components:
      - source: github://MajorDom-Systems/esphome-components@develop
        components: [esp32_improv, ble_link_security, setup_code]

    logger:

    wifi:  # no networks: the Hub sends its own over Bluetooth

    esp32_improv:
      authorizer: none
      setup_code: ${setup_code}  # passed at build time

    esp32_ble:  # an encrypted Bluetooth link for the handover
      auth_req_mode: sc_only
      min_key_size: 16
      max_key_size: 16

    ble_link_security:
      characteristics:
        - service: 00467768-6228-2272-4663-277478268000  # Improv
          characteristic: 00467768-6228-2272-4663-277478268003  # carries the Wi-Fi password

    api:
      encryption: {}  # no key: the Hub sets one when it pairs

    switch:
      - platform: template
        name: "Hello Switch"
        optimistic: true

    button:
      - platform: factory_reset
        name: "Factory Reset"
    ```

3. Make a setup code and write it on the board:

    ```sh
    python3 -c "import secrets; c = f'{secrets.randbelow(10**8):08d}'; print(c[:4] + '-' + c[4:])"
    ```

4. Plug the board in over USB, then build and flash it with your code. Pick the USB port when asked.

    ```sh
    esphome -s setup_code 1234-5678 run hello.yaml
    ```

5. In the MajorDom app, add a device. `hello-majordom` appears; select it and enter the setup code. The Hub gives it Wi-Fi and pairs it.

Later updates go over the network with the same command and the same code.

### Thread instead of Wi-Fi

On an ESP32-C6, C5 or H2, replace the `wifi:`, `esp32_improv:` and `ble_link_security:` blocks:

```yaml
external_components:
  - source: github://MajorDom-Systems/esphome-components@develop
    components: [thread_provisioning, ble_link_security, setup_code]

network:
  enable_ipv6: true

openthread:
  network_key: 0xa300cb8d731d79235840c890f3926d74  # a placeholder

thread_provisioning:
  authorizer: none
  setup_code: ${setup_code}
```

Keep `esp32_ble:` as it is. [Thread Provisioning](thread-provisioning.md) explains the placeholder.

## Let an AI assistant write the config

Give an AI assistant this page and describe your device:

```text
Write an ESPHome config for a MajorDom device.
Follow https://docs.majordom.io/esphome/index.md and the pages it links.
Board: <your board>. Network: <Wi-Fi or Thread>.
It should: <what the device does, on which pins>.
```

## Troubleshooting

- **The device is not listed.** Bring it within Bluetooth range of the Hub. Once it is on the network, check that mDNS is not blocked between it and the Hub.
- **"The setup code is wrong".** Check the code you built it with. After too many wrong codes, wait a minute.
- **The device could not join the Wi-Fi.** Most ESP32 chips support only 2.4 GHz networks.
- **Pairing asks for a key and rejects it.** The config has a key of its own: enter that key, or reflash with `encryption: {}`.
