# Android owner beta test checklist

Use the [setup guide](SETUP.md) for instructions. Keep the vehicle parked for scanner checks and leave trouble codes intact.

## Without a scanner

- [ ] Reopen the app and confirm the saved vehicle, paint, odometer and service history.
- [ ] Search **Manuals** for a part and a trouble code. Confirm the edition matches the selected vehicle.
- [ ] Confirm **Check now** displays a result and the daily check setting survives a restart.
- [ ] Save a garage backup privately and confirm the file exists.
- [ ] If your photos make the backup larger than 16 MB, save every file the app lists. Restore them together into a test garage and confirm the photos.
- [ ] For a profile added in 2.3 or 2.4, check the engine, tank size and paint against the vehicle. Compare two or three **Maintenance** intervals with your maintenance guide.
- [ ] Open **Diagnostics → Known issues**. Open one entry labeled **Toyota or NHTSA document** and one marked **Owner reports**, and tap **Source** on each.

## With a scanner

- [ ] Confirm the transport, protocol and sensor responses in **Diagnostics → Adapter check**.
- [ ] Read stored and pending codes. On BLE, check that **Clear codes** is disabled.
- [ ] Disconnect and confirm readings stop appearing as live data. Reconnect and verify the active vehicle.
- [ ] On a hybrid, confirm codes and readiness can be read. Automatic trips and air-flow MPG are off for hybrids.

## Feedback

[Open an issue](https://github.com/tyler35e/Yota-Companion/issues) with the app version, Android version, phone model, vehicle year and model, steps and error text. For scanner issues include the adapter model, firmware if known, and Classic or BLE. Omit VINs, addresses, receipts and backups.

[Scanner troubleshooting](SCANNERS.md#troubleshooting) · [Privacy](PRIVACY.md)
