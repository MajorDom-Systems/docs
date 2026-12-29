# ESPHome Components

[MajorDom-Systems/esphome-components](https://github.com/MajorDom-Systems/esphome-components) holds the [ESPHome](https://esphome.io) external components MajorDom devices are built with. They add what ESPHome does not have (yet); each is meant to go upstream, and is kept here until it does.

| Component                                                                                | What it does                                                                                   |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| [`thread_provisioning`](https://docs.majordom.io/esphome/thread-provisioning/index.md)   | Gives a Thread node its network over BLE at runtime, so one image ships without one.           |
| [`esp32_improv`](https://docs.majordom.io/esphome/ble-provisioning/index.md)             | ESPHome's own `esp32_improv`, plus setup code authentication. Gives a node its Wi-Fi over BLE. |
| [`ble_link_security`](https://docs.majordom.io/esphome/ble-provisioning/#encrypted-link) | Accepts secrets over BLE only on an encrypted link.                                            |
| [`setup_code`](https://docs.majordom.io/esphome/ble-provisioning/#setup-code)            | The 8-digit setup code. A library for the two provisioning components.                         |

## Use

The quickest way is a network package: it brings the components with the rest of the device's network part. See [Hello world](https://docs.majordom.io/esphome/#hello-world).

| Package                                                                                                                      | For                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [`wifi-provision.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/master/packages/wifi-provision.yaml)     | Wi-Fi provisioned over Bluetooth by the Hub or the app, any ESP32         |
| [`thread-provision.yaml`](https://github.com/MajorDom-Systems/esphome-components/blob/master/packages/thread-provision.yaml) | Thread provisioned over Bluetooth by the Hub or the app, ESP32-C6, C5, H2 |

To use the components on their own, add the repository as an [external component source](https://esphome.io/components/external_components/):

```yaml
external_components:
  - source: github://MajorDom-Systems/esphome-components@master
    components: [esp32_improv, ble_link_security, setup_code]  # Wi-Fi; Thread: thread_provisioning in place of esp32_improv
```

The configs in these docs use `@develop` until the next release: the only tag, `v0.1.0`, has `thread_provisioning` alone, without the encrypted link and the setup code.

The repository's CI compiles every change against the ESPHome version pinned in its `requirements.txt` (`2026.9.1` today), and checks that the packages build with and without a setup code. Newer ESPHome releases are picked up by Dependabot and compile-checked before they are merged.

ESPHome 2026.11 renamed `esp32_improv` to `improv_ble`, which this repository's `esp32_improv` doesn't override yet: build Wi-Fi devices with ESPHome 2026.9.1 until it does.
