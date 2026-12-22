# Set up Yota Companion on Android

You can log service, record fuel purchases and search repair topics without a scanner. For live data, check [scanner compatibility](SCANNERS.md) before buying an adapter.

## Install or update

**Upgrading from 2.2-beta?** Install [2.2.1-beta](https://github.com/tyler35e/Yota-Companion/releases/tag/v2.2.1-beta) or a newer owner beta manually once. The previous build cannot follow the GitHub repository rename. After installation, open **Vehicle settings → App updates → Check now**.

1. Use Android 9 or newer with a current Android System WebView. If updating, [back up your garage](#back-up-or-restore) first.
2. Open [Releases](https://github.com/tyler35e/Yota-Companion/releases) and expand **Assets** on a published owner beta. Download **Yota-Companion-Owner-Beta.apk**.
3. Open the APK in Files and review the Android installation prompt. Use a device that permits this installation. For updates, keep your existing beta installed and install over it.
4. Launch **Yota Companion Beta**. The in-app **Setup guide** is available on the vehicle selection screen and later in **Vehicle settings**.

## Add your vehicle

<img src="setup.png" alt="Choose vehicle, year, drivetrain and factory paint" width="300">

Choose your model under **Vehicle**, then choose the model year. The remaining options depend on your vehicle. The example shows a 2003 Lexus GX 470.

- **Identify by VIN** is optional. For most vehicles it checks only the model year. Verify the cab, drivetrain, trim and engine before saving.
- **Exterior paint** can be matched to the paint code on the door label. Swatches are approximate.
- Enter the dashboard odometer in miles. This is the baseline for service reminders. Scanner distance is estimated.
- Tap **Open dashboard**. For a second vehicle choose **Garage → Add vehicle**. To correct the current one choose **Garage → Edit**.

### Tacoma 1996–2009

Choose **Toyota Tacoma** and select the year. Choose **Body** first, then **Drivetrain**, **Trim** and **Engine**. Changing an earlier choice can reset the choices below it.

- For a **PreRunner**, choose **2WD** and then **PreRunner**, even if the truck also has an SR5 package.
- For a **2009 X-Runner**, choose **Access Cab → 2WD → X-Runner**. The engine should show **4.0L V6**.
- Open **Manuals** and confirm the engine and drivetrain before using a procedure. Vehicle illustrations represent the cab and generation. Wheel designs, bed lengths and trim details may differ.

<img src="tacoma.png" alt="2009 Tacoma X-Runner with a 4.0L V6 and Speedway Blue paint selected" width="300">

## Connect a scanner while parked

Park outdoors on level ground, secure the vehicle and set the parking brake. Use Park for an automatic or Neutral for a manual during the stationary check. With the engine off, plug the scanner into the diagnostic socket, typically under the driver’s side of the dash. Turn the ignition on. Close other scanner apps.

<img src="bluetooth.png" alt="Scanner connection menu with Bluetooth LE selected" width="300">

1. Tap **Bluetooth** on the dashboard. Select **Bluetooth Classic · Paired** for a serial adapter already paired in Android settings, or **Bluetooth LE · Nearby** for a low-energy adapter.
2. Tap **Manual connection**, grant the requested Bluetooth permissions and select your own adapter. Only choose a device you can identify. Older Android versions may require location permission for BLE discovery.
3. Keep the app open. Check the active vehicle. If VIN reading stalls, confirm the vehicle manually, uncheck **Read VIN and check active vehicle** and reconnect.
4. Check **Diagnostics → Adapter check** for the connection type, protocol and responding sensors. Run **Scan ECU** to read codes. Dashes mean the value is unavailable. Zero speed and RPM are expected while parked with the engine off.
5. Tap **Disconnect** when done. Leave codes intact while testing. Do not operate the app while driving.

## Service and fuel logs

- **Maintenance → Log service** records mileage, costs, photos and parts. Check reminders against the maintenance guide for your engine and driving conditions.
- **Trips → Fuel log** calculates MPG between full tanks. Record each fill-up, including partial fills.

## Manuals and offline access

Search **Manuals** by part or code, such as **P0420**. Topic indexes work offline for supported profiles. Results marked **Online** require a connection. Check the vehicle and engine before using a procedure. Official information is available through [Toyota TIS](https://techinfo.toyota.com/), which may require a subscription.

For offline procedures, use **Manuals → Downloads → Import PDF or manual ZIP** with documents you have permission to store. PDFs appear across profiles. A supported repair ZIP must match the selected edition. Reopen the document offline to confirm it was saved.

## Back up or restore

**Garage → Back up all** saves a private JSON file. If photos make the backup too large, the app offers to omit them. Keep separate copies of manuals, recordings and any omitted photos.

Choose **Restore backup** on first launch or **Garage → Restore** later. Review the file before confirming. Restoring into an existing garage adds separate copies of the vehicles. Repeated restores can create duplicates.

## Updates

Open **Vehicle settings → App updates**. Use **Check now** for a manual check. **Check GitHub daily** controls automatic checks. Choose **Enable Android alerts** for system notifications. The app opens the release page for review and leaves installation to you.

[Scanner troubleshooting](SCANNERS.md#troubleshooting) · [Parked test checklist](TESTING.md) · [Privacy](PRIVACY.md)
