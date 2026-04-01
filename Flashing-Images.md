# Flashing Images

Use this page when you want to flash a released Mixtile Ubuntu image onto a supported board.

## What to Download

Download the board-specific `*.img.xz` image from the latest release of [mixtile-ubuntu-rockchip](https://github.com/mixtile-rockchip/mixtile-ubuntu-rockchip/releases), then extract it to a plain `*.img` file before flashing.

## Recommended Tool

The recommended flashing method is [rockchip-flash-tool](https://github.com/mixtile-rockchip/rockchip-flash-tool).

- Tool repository: [mixtile-rockchip/rockchip-flash-tool](https://github.com/mixtile-rockchip/rockchip-flash-tool)
- Tool releases: [rockchip-flash-tool releases](https://github.com/mixtile-rockchip/rockchip-flash-tool/releases)

## Flashing Workflow

1. Download the correct `*.img.xz` image for your board from the latest release.
2. Extract the archive and keep the resulting `*.img` file.
3. Install and open `rockchip-flash-tool` on your host computer.
4. Connect the board and put it into MaskROM mode using the board's hardware method.
5. Select the extracted `*.img` file in the tool and start flashing.
6. Wait for the flash process to complete, disconnect the board, and boot normally.

## Enter MaskROM Mode

- Mixtile Blade 3: connect the Type-C port near HDMI, then set position 4 of the four-position DIP switch to `ON` to enter MaskROM mode.
- Mixtile Edge 2: connect the OTG port to the host, then hold the `MASKROM` button while powering on the board.
- Mixtile Core 3588E: short `FCREC` and `GND`, then power on the board to enter MaskROM mode.

## Notes

- Use the hardware MaskROM method for flashing. Do not rely on `adb reboot loader`.
- If a board needs extra carrier-board or wiring detail in your setup, document that in the relevant board page and link back here for the general flashing flow.
