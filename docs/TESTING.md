# Android owner beta test checklist

Use the [setup guide](SETUP.md) for instructions. Keep the vehicle parked for scanner checks and leave trouble codes intact.

## Without a scanner

- [ ] Reopen the app and confirm the saved vehicle, paint, odometer and service history.
- [ ] Search **Manuals** for a part and a trouble code. Confirm the edition matches the selected vehicle.
- [ ] Confirm **Check now** displays a result and the daily check setting survives a restart.
- [ ] Save a garage backup privately and confirm the file exists.

## With a scanner

- [ ] Confirm the transport, protocol and sensor responses in **Diagnostics → Adapter check**.
- [ ] Read stored and pending codes. On BLE, check that **Clear codes** is disabled.
- [ ] Disconnect and confirm readings stop appearing as live data. Reconnect and verify the active vehicle.

## Feedback

[Open an issue](https://github.com/tyler35e/yota-companion-releases/issues) with the app version, Android version, phone model, vehicle year and model, steps and error text. For scanner issues include the adapter model, firmware if known, and Classic or BLE. Omit VINs, addresses, receipts and backups.

[Scanner troubleshooting](SCANNERS.md#troubleshooting) · [Privacy](PRIVACY.md)
