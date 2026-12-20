# tk46v6b

ZMK firmware configuration for the **tk46v6b** — a 46-key column-staggered split
keyboard built from two [Seeed XIAO nRF52840](https://wiki.seeedstudio.com/XIAO_BLE/)
boards, with a Japanese-oriented keymap.

It is the successor to [tk46v6a](https://github.com/tadakado/tk46v6a): the CH559
USB-mouse bridge is replaced by a **BLE mouse host**, so an external Bluetooth
mouse connects straight to the keyboard.

## Features

- **External BLE mouse host** ([zmk-ble-mouse-host](https://github.com/tadakado/zmk-ble-mouse-host)) —
  pair a Bluetooth mouse to the keyboard; its pointer rides the keyboard's active
  output, so switching the keyboard between USB / BLE profiles moves the mouse
  with it. Includes per-endpoint scroll-wheel inversion.
- **IR transmit + receive** ([zmk-ir](https://github.com/tadakado/zmk-ir)) —
  NEC IR codes are sent on output switching (to steer an IR device's input), and
  an IR receiver decodes remotes to the log.
- **Connection indicator** ([zmk-rgb-indicator](https://github.com/tadakado/zmk-rgb-indicator)) —
  overlays the active USB/BLE-profile color on one WS2812 underglow pixel.
- **1200-baud bootloader entry** ([zmk-bootloader-1200](https://github.com/tadakado/zmk-bootloader-1200)) —
  enter the UF2 bootloader via an Arduino-style 1200-baud USB touch, no RESET
  double-tap needed.
- **BLE debug helpers** ([zmk-ble-debug](https://github.com/tadakado/zmk-ble-debug)) —
  a `&ble_dump` bond/profile dump and an opt-in host-link RSSI logger.

## Layout

Six layers: two base layers (US / JA), lower, JA lower (lower in JA mode),
raise, and adjust (lower + raise via a conditional/tri-layer).

![tk46v6b keymap](docs/keymap.svg)

The chart above is generated from `tk46v6.keymap` and the physical layout in
`tk46v6.dtsi` (see [Keymap data](#keymap-data)).
Compact printable chart: [docs/tk46v6_keymap_compact.pdf](docs/tk46v6_keymap_compact.pdf)
(source: `docs/tk46v6_keymap_compact.pages`).

### Base layers: US and JA (kana input)

The thumb Ctrl keys switch the IME and the base layer together
(hold = Ctrl as before):

| Key | Tap |
| --- | --- |
| Left thumb Ctrl | LANG2 (英数) + US layer |
| Right thumb Ctrl | LANG1 (かな) + JA layer |

The JA layer is for **JIS kana input** (かな入力; set the IME's input method to
kana). Letter keys type kana directly, so the JA layer is the US layer with
these changes:

| Position | US | JA (sends) |
| --- | --- | --- |
| Home row, right end | `@` | ー (`¥` key) |
| Bottom row, right end | `¥` | ？ (Option+Shift+`/`) |
| Bottom row, left end | `_` | — (ろ is on JA lower) |
| Raise key, tap | — | Ctrl-M (commit; hold is still raise) |

？ relies on the macOS Japanese IME, which maps Option+Shift+め to ？ in kana
input; other IMEs (e.g. azooKey) may type something else (…).
Ctrl-M is sent as a real key stroke (Ctrl down, M, Ctrl up) so that the macOS
IME commits on the first press.

The layer is keyboard-side state: if the IME is switched another way, tap
英数 / かな once to resync.

### JA lower layer

The kana that sit on the number row and the symbol keys of a JIS keyboard.
It is a conditional layer (JA + lower) above lower, so its `&trans` keys fall
through to lower: holding lower in JA mode gives lower's digits as kana (1–9:
ぬふあうえおやゆよ) plus:

| Row | Keys |
| --- | --- |
| Top, right | わ (`0`) ほ (`-`) へ (`^`) |
| Home, right end | ゛ (`@`) ゜ (`[`) 「 (Shift+`[`) |
| Bottom, right | れ (`;`) け (`:`) む (`]`) ろ (`_`) 」 (Shift+`]`) |

In US mode lower is unchanged.

### Adjust layer

The adjust layer carries output selection
(`&sel_usb` / `&sel_ble0`–`4`), BLE `BT_CLR` / `BT_CLR_ALL`, a combined bond
dump (`&bond_dump_act`), mouse `&mouse_pair` / `&mouse_unpair` (Shift required,
to avoid accidental pairing changes), media keys, and RGB underglow controls.

### Output selection (adjust layer)

Each output key is a mod-morph on Shift:

| Key | Plain press | With Shift |
| --- | --- | --- |
| `&sel_usb` | USB output + IR CH4 + profile dump | USB output only |
| `&sel_ble0`–`2` | BLE profile 0–2 + IR CH1–CH3 + profile dump | BLE profile only |
| `&sel_ble3`–`4` | BLE profile 3–4 + profile dump (no IR code assigned) | BLE profile only |

Use Shift to move the keyboard (and the BLE mouse riding on it) to another host
without sending IR, i.e. without switching the IR-controlled device's input.
IR codes are defined in `config/boards/shields/common/ir_codes.h`.

## Keymap data

The physical layout is defined once, in
`config/boards/shields/tk46v6/tk46v6.dtsi` (`zmk,physical-layout`: key size,
position and rotation in 1/100 u). ZMK Studio and the keymap chart both use it.

[keymap-drawer](https://github.com/caksoylar/keymap-drawer) turns the keymap
into data:

| File | What it is |
| --- | --- |
| `keymap/config.yaml` | keymap-drawer settings: JIS legends for the US-named HID codes from `keycode_japanese.h`, display names for the custom behaviors |
| `keymap/gen.sh` | Generator script |
| `keymap/tk46v6b.yaml` | Generated: per-layer legends, in key-position order (`US`, `JA`, `Lower`, `JA_Lower`, `Raise`, `Adjust`) |
| `docs/keymap.svg` | Generated: the chart above |

```sh
pip install keymap-drawer
./keymap/gen.sh          # keymap/tk46v6b.yaml
./keymap/gen.sh --draw   # ...and docs/keymap.svg
```

The **Keymap data** workflow (`.github/workflows/keymap.yml`) runs the same
script on every push that touches the keymap, the dtsi or `keymap/`, and
commits the results. Changes under `keymap/` do not trigger a firmware build.

`keymap/tk46v6b.yaml` together with `tk46v6.dtsi` is what the typing practice
app reads to draw this keyboard and highlight the next key. Layer names are
kept equal to the layer-key legends (`Lower`, `Raise`) so the app can tell
which layer key to hold; `JA_Lower` is reached by holding `Lower` in JA mode. When adding a custom behavior, give it a
display name under `raw_binding_map` in `keymap/config.yaml`.

## Shields

| Shield | Role |
| --- | --- |
| `tk46v6_left` | Left / **central** half — BLE mouse host, IR TX/RX, ZMK Studio |
| `tk46v6_right` | Right / **peripheral** half |
| `devkit` | Single XIAO test board (non-split), same feature set |
| `settings_reset` | Built-in ZMK utility to clear BLE bonds |

## Building & flashing

Every push is built by GitHub Actions (**Actions** tab → latest run →
**Artifacts**). Download the `.uf2` for the half you want, then flash it:

1. Put the XIAO in bootloader mode — double-tap RESET, or (if already running
   this firmware) do a 1200-baud touch on its USB serial port; a `XIAO-BOOT`
   drive appears.
2. Copy the `.uf2` onto that drive. The board reboots automatically.

Flash `settings_reset` first if you need to clear stale BLE bonds, then flash
the real firmware.

## Modules

Pulled automatically by `config/west.yml` (no `ZMK_EXTRA_MODULES` needed):
[zmk-ble-mouse-host](https://github.com/tadakado/zmk-ble-mouse-host),
[zmk-ir](https://github.com/tadakado/zmk-ir),
[zmk-rgb-indicator](https://github.com/tadakado/zmk-rgb-indicator),
[zmk-ble-debug](https://github.com/tadakado/zmk-ble-debug),
[zmk-bootloader-1200](https://github.com/tadakado/zmk-bootloader-1200).

Built on [ZMK Firmware](https://zmk.dev).
