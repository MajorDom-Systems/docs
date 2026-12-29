# BLE Provisioning

A node that ships without Wi-Fi gets its network from the MajorDom Hub over Bluetooth. The node side uses ESPHome's [Improv via BLE](https://www.improv-wifi.com/ble/). Three components in [esphome-components](https://github.com/MajorDom-Systems/esphome-components) make that exchange safe. For a Thread node, see [Thread Provisioning](https://docs.majordom.io/esphome/thread-provisioning/index.md), which uses the same two safety parts.

ESPHome's stock `esp32_improv` sends the Wi-Fi password over a plain link. The Hub refuses that unless **Unencrypted Bluetooth setup** is on in the ESPHome integration settings. Turn it on only for such a device, and only as long as the setup takes: anyone in Bluetooth range could read the password.

## esp32_improv

The component overrides ESPHome's built-in `esp32_improv` (a copy of the one in ESPHome 2026.9.1) and adds `setup_code`. Everything else works as in ESPHome. ESPHome 2026.11 renamed the built-in to `improv_ble`, which this one doesn't override yet: build with ESPHome 2026.9.1.

```yaml
external_components:
  - source: github://MajorDom-Systems/esphome-components@master
    components: [esp32_improv, ble_link_security, setup_code]

wifi:  # no networks: the Hub sets them over Improv

esp32_improv:
  authorizer: none  # or the id of a binary sensor, e.g. boot_button
  setup_code: ${setup_code}  # optional
  on_provisioned:
    - delay: 10s  # lets the Hub read the result first: removing a bond drops its link
    - ble_link_security.clear_bonds:

esp32_ble:
  auth_req_mode: sc_only
  min_key_size: 16
  max_key_size: 16

ble_link_security:
  characteristics:
    - service: 00467768-6228-2272-4663-277478268000  # Improv
      characteristic: 00467768-6228-2272-4663-277478268003  # RPC command: carries the Wi-Fi password

api:
  encryption: {}
```

- **authorizer** (*Required*, ID or `none`): A binary sensor, usually a button. When set, Wi-Fi settings are accepted only within `authorized_duration` after it turns on. With `none`, and without a `setup_code`, they are accepted at any time.
- **setup_code** (*Optional*, string): The 8-digit [setup code](#setup-code). An empty string is no code.
- **authorized_duration** (*Optional*, Time): How long a press authorizes. Defaults to `1min`.
- **identify_duration** (*Optional*, Time): How long the status indicator blinks after an Improv identify request. Defaults to `10s`.
- **wifi_timeout** (*Optional*, Time): How long the node tries a new network before it goes back to waiting. Defaults to `90s`.
- **status_indicator**, **on_start**, **on_state**, **on_provisioning**, **on_provisioned**, **on_stop**: as in ESPHome's [`esp32_improv`](https://esphome.io/components/esp32_improv/).

A complete example (ESP32-C3, also a Bluetooth proxy once on Wi-Fi) is in the repository: [`examples/esp32c3_improv_secure.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/master/examples/esp32c3_improv_secure.yaml).

## Encrypted link

`ble_link_security` makes the characteristics you list accept a write only over an encrypted link. The Hub pairs first, then writes, so the Wi-Fi password never crosses the air in clear text.

- **characteristics** (*Optional*, list): Each item has a `service` and a `characteristic`, both 128-bit UUIDs. `thread_provisioning` protects its own without being listed.

The build fails unless `esp32_ble:` sets `auth_req_mode` to `sc_only` or `sc_bond` and `min_key_size` to `16`.

Pairing is "Just Works": it stops passive sniffing, but it does not check who is on the other end. With `sc_only`, nothing is bonded, so no key is stored on either side. With `sc_bond`, bonds are dropped once the node is provisioned. The `ble_link_security.clear_bonds` action does it by hand.

## Setup code

A setup code is 8 digits, printed on the device. The Hub proves it knows the code, and then every command travels sealed by that session. This is the design proposed for Improv via BLE revision 2.5 ([improv-wifi/website#70](https://github.com/improv-wifi/website/pull/70)), using SPAKE2+ as Matter does. The code itself never crosses the air.

Give every device its own random code and print it on the device. Pass it at build time, so it is not in the YAML:

```yaml
esp32_improv:
  authorizer: none
  setup_code: ${setup_code}
```

```sh
esphome -s setup_code <your code> compile device.yaml
```

Without `-s setup_code`, the [network packages](https://docs.majordom.io/esphome/components/#use) build with no code: they default it to an empty string, which the command line overrides.

Only a verifier is compiled in (a random salt, the iteration count and two derived values), so the code cannot be read back from the firmware except by guessing. Codes that repeat a digit eight times, `12345678` and `87654321` are refused at build time.

With a `setup_code` and `authorizer: none`, only a client that knows the code can set the node up. The Hub asks for the code in the app when it pairs.
