# Set up Yota Companion

You can create a garage and use maintenance, fuel logs and manual search without a scanner. For live readings, check [scanner compatibility](SCANNERS.md) first.

## 1. Install the Android owner beta

1. Use Android 9 or newer and update Android System WebView. On the [Releases page](https://github.com/tyler35e/yota-companion-releases/releases), open a published owner beta and expand **Assets**.
2. Download **Yota-Companion-Owner-Beta.apk**. If no release is listed, the beta is still private. The source ZIP is documentation only.
3. Open the APK in Files and review the Android installation prompt. Use a device that permits this installation. You can revoke the installer’s permission after installing.
4. Launch **Yota Companion Beta**. The setup guide is available here and later from the gear button.

**Updating an existing beta?** Use **Garage → Back up all** first. Install the new APK over the current beta to keep your garage. The personal build has separate storage. Use a backup to transfer records between builds.

## 2. Add your vehicle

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

## 3. Connect a scanner while parked

Park outdoors on level ground, secure the vehicle and set the parking brake. Use Park for an automatic or Neutral for a manual during the stationary check. With the engine off, plug the scanner into the diagnostic socket, typically under the driver’s side of the dash. Turn the ignition on. Close other scanner apps.

<img src="bluetooth.png" alt="Scanner connection menu with Bluetooth LE selected" width="300">

1. Tap **Bluetooth** on the dashboard. Select **Bluetooth Classic · Paired** for a serial adapter already paired in Android settings, or **Bluetooth LE · Nearby** for a low-energy adapter.
2. Tap **Manual connection**, grant the requested Bluetooth permissions and select your own adapter. Only choose a device you can identify. Older Android versions may require location permission for BLE discovery.
3. Keep the app open. Check the active vehicle. If VIN reading stalls, confirm the vehicle manually, turn off **Read VIN** and reconnect.
4. Check **Diagnostics → Adapter check** for the connection type, protocol and responding sensors. Run **Scan ECU** to read codes. Dashes mean the value is unavailable. Zero speed and RPM are expected while parked with the engine off.
5. Tap **Disconnect** when done. Leave codes intact while testing. Do not operate the app while driving.

## 4. Make the app useful without a scanner

- **Maintenance** records service mileage, costs, photos and parts. Check your reminders against the maintenance guide for your engine and driving conditions. The gear button shows the schedule for your profile.
- **Trips** records fill-ups. Log successive full tanks to calculate MPG.
- **Manuals** searches local topics by part or code. Try **P0420**. Online procedures require a connection. Use the correct official Toyota Technical Information System (TIS) edition when verifying repairs. Subscription may be required.
- **Manuals → Downloads → Import PDF or manual ZIP** accepts PDFs and supported vehicle ZIPs you have permission to use. Imported PDFs are visible across profiles. Confirm the exact model and year before using a document. Try reopening it offline.
- **Garage → Back up all** exports local records. Keep this file private. Manuals and recordings need separate handling.

## 5. Stay current

Open **Vehicle settings → App updates**. Daily GitHub checks are on by default. Use **Enable Android alerts** if you want system notifications. With alerts off, a newer version still appears in the app when daily checks are enabled. **Check now** works on demand. An update opens the GitHub release for review. Installation is always your choice.

See [scanner troubleshooting](SCANNERS.md), [the parked test checklist](TESTING.md) and [privacy details](PRIVACY.md).
