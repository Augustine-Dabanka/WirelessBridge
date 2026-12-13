# WirelessBridge

A cross-platform Flutter starter exploring Bluetooth and Wi-Fi based device-to-device connectivity and wireless bridging.

## Current status

This repository is being initialized from the WirelessBridge starter package. The initial prototype includes an Android Bluetooth discovery bridge using Flutter platform channels and a dashboard UI.

## Important limitations

Software cannot add NFC or wireless radio hardware to a device that physically lacks it. Bluetooth/Wi-Fi can provide alternative communication experiences between compatible devices, but they do not automatically enable real NFC tap-to-pay, card emulation, or hardware-specific features. iOS and Windows require their own platform implementations and permissions.

## Starter package

The initial source archive was prepared separately and should be unpacked into this repository before development continues. Flutter platform scaffolding and device testing are still required.

## Roadmap

- Generate full Flutter platform project scaffolding
- Integrate Android Bluetooth discovery and runtime permission handling
- Add safe, explicit device pairing and data transfer
- Add Wi-Fi local-network communication
- Implement and test iOS and Windows platform support where their APIs allow
- Add automated tests and CI checks

## Build

Install the Flutter SDK, generate platform scaffolding with `flutter create`, then integrate the starter source and run `flutter pub get`, `flutter analyze`, and platform builds.

