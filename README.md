# 9M2PJU STM32 APRS Tracker Firmware Release

Prebuilt firmware and the browser flasher for the 9M2PJU STM32 APRS Tracker.

Open **https://stm32aprs.hamradio.my/** to configure and flash a DFM-17, RS41 or RS41 RSM4x4.

## Firmware images

- `firmware/dfm17.bin` and `.hex`
- `firmware/rs41.bin` and `.hex`
- `firmware/rs41-rsm4x4.bin` and `.hex`
- `firmware/manifest.json` with sizes and SHA-256 checksums

The web flasher downloads the correct image for the selected board, verifies the checksum, and writes the runtime codeplug after flashing.

## License

Firmware is GPL-2.0. See `LICENSE` and `SOURCE.md`.
