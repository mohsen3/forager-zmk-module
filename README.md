# Forager ZMK Module

This is the ZMK module for [the Forager keyboard](https://github.com/carrefinho/forager).

[ZMK Studio](https://zmk.dev/docs/features/studio) is supported and enabled by default.

Featuring the awesome [zmk-rgbled-widget by caksoylar](https://github.com/caksoylar/zmk-rgbled-widget).

# Building This Repository

GitHub Actions builds the firmware. Open **Actions → Build ZMK firmware** (use **Run workflow** to start a build manually), then open the latest run and download the `firmware` artifact. It contains these `.uf2` files:

| File | Use |
| --- | --- |
| `forager_left.uf2` | Left half, without dongle (central) |
| `forager_right.uf2` | Right half, without dongle or with dongle (peripheral) |
| `forager_dongle.uf2` | Dongle (central, USB to host) |
| `forager_left_dongle.uf2` | Left half, with dongle (peripheral) |
| `settings_reset.uf2` | Clears stored Bluetooth bonds |

Keymap and layout live in `config/`:

- `config/forager.keymap`: keymap
- `config/forager.json`: physical layout for the keymap editor

## Dongle

With a dongle, the keymap runs on the dongle and both halves act as BLE peripherals. Flash:

- Dongle: `forager_dongle.uf2`
- Left half: `forager_left_dongle.uf2`
- Right half: `forager_right.uf2`

Without a dongle, flash `forager_left.uf2` and `forager_right.uf2` instead. If the halves don't pair, flash `settings_reset.uf2` to the dongle or halves to clear bonds, then flash the firmware again.

## Keymap Editor

Edit the keymap visually with the [ZMK Keymap Editor](https://nickcoutsos.github.io/keymap-editor/):

- **GitHub:** connect this repository. The editor picks up `config/forager.keymap` and `config/forager.json` automatically.
- **Clipboard:** paste the contents of `config/forager.keymap`, and use the contents of `config/forager.json` as custom metadata.

Commit the updated `config/forager.keymap` and push to rebuild.

# Usage

Add these lines to `config/west.yml` in your `zmk-config` repository:

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: carrefinho                            # <---
      url-base: https://github.com/carrefinho     # <---
    - name: caksoylar                             # <---
      url-base: https://github.com/caksoylar      # <---
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: main
      import: app/west.yml
    - name: forager-zmk-module                    # <---
      remote: carrefinho                          # <---
      revision: main                              # <---
    - name: zmk-rgbled-widget                     # <---
      remote: caksoylar                           # <---
      revision: main                              # <---
  self:
    path: config
```

Then add `forager_left`, `forager_right`, and optionally `forager_dongle` shields to your `build.yaml`:

```yaml
---
include:
  - board: xiao_ble//zmk
    shield: forager_left rgbled_adapter
    snippet: studio-rpc-usb-uart
  - board: xiao_ble//zmk
    shield: forager_right rgbled_adapter
  - board: xiao_ble//zmk
    shield: forager_dongle
    snippet: studio-rpc-usb-uart
```

For dongle builds, add `-DCONFIG_ZMK_SPLIT_ROLE_CENTRAL=n` to the `cmake-args` of the left half so it builds as a peripheral.

For more information on ZMK Modules and building locally, see [the ZMK docs page on modules.](https://zmk.dev/docs/features/modules)

To customize behavior of the RGB LED, see [rgbled-widget documentation.](https://github.com/caksoylar/zmk-rgbled-widget)
