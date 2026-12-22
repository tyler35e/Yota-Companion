# Android data and permissions

Yota Companion has no account requirement or analytics service. It does not automatically upload driving records.

## On your device

The garage, trips, saved diagnostic snapshots, imported manuals and service photos use local storage. **Remember VIN** optionally saves the full VIN on this device. You can remove it in **Vehicle settings → Data and privacy**. Automatic trips use the selected stereo and scanner identifiers.

Uninstalling or clearing storage can erase local records. [Back up your garage](SETUP.md#back-up-or-restore) first. You control when to export or share a file. A large backup is saved as several files, and each holds your records or photos in plain text. The saved VIN field is excluded from backups, but notes, photos and nicknames can still identify you. Review files before sharing and keep backups private.

## Android permissions

- **Bluetooth** connects to the selected scanner and, for automatic trips, detects the paired stereo. Android 12 and later use Nearby devices. BLE discovery on Android 9–11 can require location permission. The app does not log GPS positions.
- **Notifications and background activity** support trip controls and optional release alerts. Automatic trips use a foreground service. Android can reschedule the update check after reboot.

## Network requests

- The owner beta checks GitHub for releases about once a day by default, including in the background. **Check now** also makes a request. GitHub receives network information such as the IP address. The request excludes VINs, device identifiers and garage records. See [update controls](SETUP.md#updates).
- Manual downloads and external links contact the selected provider. **Source** links under Known issues open the cited site in your browser, such as NHTSA, Toyota, a repair manual archive or an owner forum. Maintenance guide links open Toyota. Optional tips open Buy Me a Coffee in your browser.

[Back to setup](SETUP.md)
