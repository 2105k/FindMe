<h1 align="center">Find Me (Early Preview)</h1>

<p align="center">Location simulation, redefined.</p>

<p align="center"><img src="Docs/Screenshots/Banner.png" width="100%" alt="Find Me" /></p>

## Features

- One-tap location teleport using map selection or place search.
- Interactive Apple Maps integration.
- Virtual joystick for controlling simulated movement.
- Customizable movement speeds.
- Walk, drive, and other supported route simulation modes.
- Real-road route generation using MapKit.
- Custom route drawing directly on the map.
- Route progress tracking and navigation controls.
- Saved places and favorite locations.
- Device pairing through Apple's Remote Pairing infrastructure.
- Integrated WireGuard-based communication.
- First-run setup walkthrough.
- Native SwiftUI interface with Liquid Glass styling.
- Local storage for saved places and configuration.

## How it works

Find Me combines Apple's developer location simulation infrastructure with a custom device communication architecture.

**Location simulation**

Find Me communicates with Apple's developer location simulation service through the connected device's developer tunnel. This allows supported iOS applications to receive simulated location coordinates through the system location services.

**Device pairing**

- **iOS 27+:** Supports the on-device pairing workflow through the Pair on this iPhone feature, where available.
- **iOS 18–26:** Supports importing an existing RPPairing file.

**WireGuard**

Find Me integrates a custom Go-based WireGuard implementation to establish its local encrypted communication channel.

The WireGuard component includes per-installation keys, peer management, localhost UDP communication, and connection lifecycle handling.

## GPS Simulation

Find Me provides multiple ways to control simulated location:

- **Teleport:** Select a point on the map and update the simulated location.
- **Search:** Find an address or place and teleport to its coordinates.
- **Joystick:** Move interactively in different directions.
- **Routes:** Generate a route and simulate movement along it.
- **Custom paths:** Draw your own route directly on the map.

Route simulation includes speed preferences, progress tracking, pause and resume controls, and destination detection.

## Privacy & Security

Find Me is designed around local device communication.

- Pairing information is stored locally.
- Cryptographic private keys are stored in the iOS Keychain.
- WireGuard communication is restricted to localhost.
- Saved places are stored locally.
- No cloud account is required by the application's described architecture.

Never share pairing files or private cryptographic keys publicly.
