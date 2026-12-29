# PinDeck Privacy Policy

Last updated: 29 December 2026
Publisher: nsivasamy

PinDeck is a Windows app for controlling the pins of single-board computers and microcontroller boards. It has no accounts, no advertising and no usage tracking, and the publisher does not receive your data.

## What stays on your computer

- your list of devices: names, addresses, user names, pin names, rules and settings
- passwords you choose to save, SSH keys' passphrases and the keys for control over WiFi, encrypted by Windows for your user account
- SSH keys that PinDeck makes for you, as ordinary files that are not encrypted
- log files of what you did in the app
- backups of the programs that were on your boards. The Microsoft Store version keeps them in "PinDeck backups" in your Documents folder. A backup is a full copy of the board's memory, so it can contain secrets that were stored there, such as a WiFi password.

## What is sent, and where

- **Raspberry Pi and BeagleBone.** PinDeck connects over SSH to the address you enter, signs in and runs the commands you ask for. If you let it set the board up, the board downloads the missing tools from its own software sources.
- **Boards on a USB cable.** PinDeck writes a helper program to the board and talks to it over the cable.
- **WiFi settings.** If you join a board to a network, the network's name and password go to the board over the USB cable or SSH and are saved on the board, not in PinDeck.
- **Control over WiFi.** If you turn it on, PinDeck talks to the board in your local network. The commands are signed with a secret key but not encrypted.
- **Camera.** The picture of a XIAO ESP32S3 Sense goes to your computer over the USB cable only. PinDeck keeps no pictures.
- **USB drivers.** PinDeck looks on your computer for USB chips without a driver. Windows Update, a Microsoft service, provides the drivers.

Nothing else is sent over the internet.

## Keeping and deleting your data

Data stays until you delete it. Removing a device in PinDeck deletes its settings and its backup. Uninstalling the Microsoft Store version deletes its settings, logs and SSH keys, but not the backups in your Documents folder. The helper program and WiFi settings stay on a board until you remove them or write another program to it.

## Changes

Changes to this policy are published on this page with a new date.

## Contact

spikynavin@gmail.com
