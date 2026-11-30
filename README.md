# PicoOS releases

Compiled PicoOS firmware and apps for the ClockworkPi PicoCalc with a standard Raspberry Pi Pico 2 W. [Download a release](https://github.com/TheProfessorNQ/PicoOS-Releases/releases). Releases marked **Pre-release** are hardware-test candidates. Stable is published after on-device acceptance.

## First installation

1. Back up your SD card and retain the last working UF2.
2. Put the Pico 2 W in USB BOOTSEL mode and copy **first-install-pico2w.uf2** to the RP2350 drive.
3. For a fresh FAT32 card, extract **sd-apps.zip** to its root. The firmware includes System Update. When updating an existing card by hand, replace packages at their current locations to avoid duplicate IDs. Keep your `/data` directory.
4. Boot the Calc, connect a network, and set or synchronize the clock.

## Updating from the Calc

On Preview 11 or newer, open **F5 → System Update**. F2 selects the release channel. F3 selects PicoOS or the keyboard controller. Press Enter to check and again to download an available release. After verification, press Enter at **Install and restart?**, or Escape to keep the download for later. Leave the card inserted and power connected until the launcher returns.

**Upgrading from an earlier build.** On builds 7–9 open the existing System Updater app, select Preview with F2, and press Enter to check and download. When it reports Ready, press Escape and open F5 → Update Status. Enter twice confirms installation. On build 10 use F5 → System Update with the existing helper installed. If needed, the legacy downloader is available in the [Preview 10 release assets](https://github.com/TheProfessorNQ/PicoOS-Releases/releases/tag/os-10).

If power is interrupted during installation, restore power with the same card in place. If the card is unreadable, restore the signed **picoos.pup** to `/picoos/armed.pup` on a readable FAT32 card and cold-start the Calc, or use your USB rescue image. A normal update includes the PicoOS system and apps. The keyboard controller has a separate update procedure.

Each release includes third-party license notices. No GitHub account is needed on the device.

## App Store

On build 3 or later, open **App Store** from the launcher. Press F2 to choose All, Updates or New, then select a title and press Enter to see its available and installed versions. Press Enter again to install or update. An app update keeps its current SD location. You can refresh the catalog with F1. The Calc downloads compiled packages anonymously.

The catalog contains signed releases from enrolled PicoOS app developers. Contributors with the private development checkout can follow its `docs/APP_STORE.md` publishing instructions. App releases can be published independently of firmware releases.

## Keyboard controller

[Download controller firmware, source and installation instructions](controllers/README.md).
