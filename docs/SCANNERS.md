# Scanner compatibility

Choose an adapter with an ELM327-compatible text interface and support for the vehicle’s OBD-II protocols. Some older vehicles need ISO 9141-2 or ISO 14230-4. A CAN-only adapter cannot cover every year. A Bluetooth label alone does not confirm compatibility.

| Connection | Android owner beta | iPhone preview |
| --- | --- | --- |
| Bluetooth Classic serial (SPP) | Paired manual scans and stereo-triggered automatic trips | Unavailable |
| Bluetooth Low Energy (BLE) | Foreground, read-only | Foreground, read-only |
| Proprietary protocols or Wi-Fi | Unavailable | Unavailable |

The iPhone preview is under development. No scanner model has been physically verified with this version.

## Which option should I try?

- Classic ELM327 serial adapters, OBDLink LX and MX+ on Android use the **Classic** option. The [MX+ manufacturer lists iOS support](https://www.obdlink.com/products/obdlink-mxp/), but that requires an integration outside this app’s BLE path.
- The [OBDLink CX serial service](https://support.obdlink.com/support/solutions/articles/43000746707-obdlink-cx-adapter-notes) is one target for **Bluetooth LE**. Other candidates include compatible Vgate, vLinker, Veepeak and generic ELM327 BLE variants. Check the exact hardware revision and vehicle protocol.
- Supported BLE layouts are FFF0, FFE0 shared, FFE0 split, 18F0, E7810A71, Nordic UART and BEEF with one unambiguous receive and transmit pair. Firmware, pairing and actual command support still matter.

BLE can request live readings, readiness, codes, VIN and freeze frames where available. BLE does not clear codes or trigger automatic trips. The scanner is selected by the owner each time.

## Troubleshooting

1. No device listed? Check scanner power, enable Bluetooth and close competing apps. Pair Classic in Android settings. For BLE, scan from inside the app. On Android 9–11 check location permission and the location switch.
2. No connection? Check whether the scanner is Classic or BLE. Select only your adapter. Complete any manufacturer pairing steps, then reconnect.
3. No response from the car? Confirm ignition, supported vehicle protocols and the selected vehicle. If VIN requests stall, verify the vehicle yourself and retry with VIN reading off.
4. Missing sensors? Save the **Adapter check** report and inspect it before sharing. Unsupported values are expected on some models. Generic emissions diagnostics do not cover every control module.

[Back to setup](SETUP.md)
