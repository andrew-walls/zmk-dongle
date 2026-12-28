# Hillside52 with beekeeb Prospector

ZMK v0.3. The XIAO nRF52840 is the central and runs the keymap. Both nice!nano v2 halves run as peripherals with nice!View displays. Keep the dongle connected while using the keyboard. The kit has no ambient sensor, so brightness is fixed at 80%.

## First installation

1. Save your working standalone firmware first. Download the firmware ZIP from a successful Actions run for this revision and extract it.
2. Resetting clears stored bonds and settings. Double-tap reset to enter the bootloader and copy the matching settings_reset UF2 onto each device. Use nice_nano_v2 for both halves and seeeduino_xiao_ble for the dongle. Allow each reset image to run. Power off both halves.
3. Enter the XIAO bootloader again and copy the hshs52_dongle + prospector_adapter UF2. Leave the dongle connected by USB.
4. Flash the hshs52_left UF2 to the left nano. Wait for the first connection on the Prospector before powering and flashing the right nano with hshs52_right. The display assigns battery positions in pairing order.
5. Test both halves, all 52 positions, layer names and displays. Both nice!Views now show peripheral status. If pairing fails, reset all three and repeat in order.

For normal keymap edits, update config/hshs52.keymap and reflash the dongle. To return to standalone operation, disconnect the dongle, reset both halves and reinstall the original standalone pair.

## References

- [Original HSHS52 wiring and keymap](https://github.com/andrew-walls/zmk-config-hshs)
- [ZMK dongle guide](https://zmk.dev/docs/hardware-integration/dongle)
- [Prospector module](https://github.com/carrefinho/prospector-zmk-module)
- [beekeeb assembly guide](https://docs.beekeeb.com/build-guide/prospector-zmk-dongle-photo-build-log-and-firmware)

## Optional USB Studio firmware

Choose one dongle UF2 from the firmware ZIP. The original dongle build remains the default. For [ZMK Studio](https://zmk.studio/), use only `hshs52_dongle-prospector-studio.uf2` on the XIAO. If your halves already work with the dongle, double-tap the XIAO reset and copy this file. Leave both halves alone and skip settings_reset to preserve bonds.

Connect Studio by USB to the dongle. Hold NAV and SYM and tap the QWERTY X position to unlock. The diagram uses approximate spacing and follows the 52 switch positions in keymap order. Keep the unlock key accessible. Studio saves edits on the dongle and does not update GitHub. To return to standard firmware, flash the original non-Studio dongle UF2.
