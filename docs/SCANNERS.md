# Android scanner compatibility

Choose an ELM327-compatible scanner that supports your vehicle’s OBD-II protocol. Check the scanner’s exact hardware revision. A CAN-only adapter will miss older vehicles that use ISO 9141-2 or ISO 14230-4.

**Hardware testing is pending.** These are connection options to try. No scanner model has been verified on a vehicle with this build.

| Android connection | How to select it | Features |
| --- | --- | --- |
| Bluetooth Classic serial (SPP) | Pair in Android settings, then choose **Bluetooth Classic · Paired** | Manual scans and optional stereo-triggered trips |
| Bluetooth Low Energy (BLE) | Choose **Bluetooth LE · Nearby** and pick the scanner in the app | Read-only manual scans with the app open |

Both modes can request live readings, readiness, codes, VIN and freeze frames where available. BLE cannot clear codes or start automatic trips. Wi-Fi and proprietary scanner protocols are unsupported.

## Adapter examples

- **Classic** — [OBDLink LX](https://www.obdlink.com/products/obdlink-lx/) and [MX+](https://www.obdlink.com/products/obdlink-mxp/) use this option on Android.
- **BLE** — The [OBDLink CX serial service](https://support.obdlink.com/support/solutions/articles/43000746707-obdlink-cx-adapter-notes) is a candidate for testing. The app recognizes FFF0, FFE0 shared or split, 18F0, E7810A71, Nordic UART and BEEF with one identifiable receive and transmit pair. A matching layout alone cannot confirm compatibility.

## Troubleshooting

1. **No device listed** — Check scanner power and Bluetooth, then close competing scanner apps. Check [Android permissions](PRIVACY.md#android-permissions), including the location switch for BLE discovery on Android 9–11.
2. **Connection fails** — Check the connection mode in the table above and complete any pairing steps in the scanner instructions.
3. **No vehicle response** — Confirm ignition and protocol support. If VIN reading stalls, verify the active vehicle manually and retry with **Read VIN and check active vehicle** unchecked.
4. **Missing readings** — Review **Diagnostics → Adapter check**. Some vehicles supply only a subset of sensors. Standard emissions diagnostics do not cover every control module.

[Return to the parked connection steps](SETUP.md#connect-a-scanner-while-parked)
