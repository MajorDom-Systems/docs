# ESPHome Components

[MajorDom-Systems/esphome-components](https://github.com/MajorDom-Systems/esphome-components) holds the [ESPHome](https://esphome.io) external components MajorDom devices are built with. They add what ESPHome does not have (yet); each is meant to go upstream, and is kept here until it does.

| Component | What it does |
|---|---|
| [`thread_provisioning`](thread-provisioning.md) | Gives a Thread node its network over BLE at runtime, so one image ships without one. |
| [`esp32_improv`](ble-provisioning.md) | ESPHome's own `esp32_improv`, plus setup code authentication. Gives a node its Wi-Fi over BLE. |
| [`ble_link_security`](ble-provisioning.md#encrypted-link) | Accepts secrets over BLE only on an encrypted link. |
| [`setup_code`](ble-provisioning.md#setup-code) | The 8-digit setup code. A library for the two provisioning components. |

## Use

Add the repository as an [external component source](https://esphome.io/components/external_components/):

```yaml
external_components:
  - source: github://MajorDom-Systems/esphome-components@develop
    components: [esp32_improv, ble_link_security, setup_code]  # Wi-Fi; Thread: thread_provisioning in place of esp32_improv
```

The configs in these docs use `@develop` until the next release: the only tag, `v0.1.0`, has `thread_provisioning` alone, without the encrypted link and the setup code.

The repository's CI compiles every change against the ESPHome version pinned in its `requirements.txt` (`2026.9.1` today). Newer ESPHome releases are picked up by Dependabot and compile-checked before they are merged.
