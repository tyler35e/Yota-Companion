# Set up Yota Companion on Android

You can log service, record fuel purchases and search repair topics without a scanner. For live data, check [scanner compatibility](SCANNERS.md) before buying an adapter.

## Install or update

**Upgrading from 2.2-beta?** Install [2.2.1-beta](https://github.com/tyler35e/Yota-Companion/releases/tag/v2.2.1-beta) or a newer owner beta manually once. The previous build cannot follow the GitHub repository rename. After installation, open **Vehicle settings → App updates → Check now**.

**Updating to 2.4?** Install it over your existing beta. [Back up your garage](#back-up-or-restore) first and keep that file. Version 2.3.1 cannot restore a backup that contains a vehicle added in 2.4, and version 2.2.1 cannot restore one that contains a vehicle profile added in 2.3.

1. Use Android 9 or newer with a current Android System WebView. If updating, [back up your garage](#back-up-or-restore) first.
2. Open [Releases](https://github.com/tyler35e/Yota-Companion/releases) and expand **Assets** on a published owner beta. Download **Yota-Companion-Owner-Beta.apk**.
3. Open the APK in Files and review the Android installation prompt. Use a device that permits this installation. For updates, keep your existing beta installed and install over it.
4. Launch **Yota Companion Beta**. The in-app **Setup guide** is available on the vehicle selection screen and later in **Vehicle settings**.

## Add your vehicle

<img src="setup.png" alt="Choose vehicle, year, drivetrain and factory paint" width="300">

Choose your model under **Vehicle**, then choose the model year. A model with several generations is listed once for each, such as **Toyota Tundra · 2007–2021**. Pick the entry that contains your model year. The remaining options depend on your vehicle. The example shows a 2003 Lexus GX 470. See [vehicle coverage](COVERAGE.md) for every model year.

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

### Trucks added in 2.4

These are the 1996–2002 4Runner, the 1996–98 T100, and the 1996–97 Land Cruiser and LX 450. Choose the model and year, then the remaining options. The T100 asks for **Body** first.

- These trucks have OBD-II but use slower protocols than later trucks. Connecting a scanner can take up to 20 seconds, fewer live readings are available and most do not report a VIN. ABS and airbag codes need a Toyota or Lexus tool. **Diagnostics** shows this note for these trucks.
- Toyota lists no maintenance guide for 1996 or 1997. Those years follow the 1998 guide, and the Maintenance page says so.
- Grade names and some engine and cab pairings come from repair manual folders and third-party listings. Confirm the cab, grade, engine and paint on the truck. The Land Cruiser and LX 450 tank size (25.1 gallons) is an estimate: check the owner's manual.

### Profiles added in 2.3

These are the later model years of the Sequoia, Tundra, Tacoma, 4Runner and Land Cruiser, the FJ Cruiser, and the GX 460, GX 550, LX 570, LX 600 and LX 700h. Pickups ask for **Body** first, then **Drivetrain**, **Trim** and **Engine**. Where the app has no grade list, **Trim (optional)** is a label you type.

- Engine choices depend on the year, cab and drivetrain. For a 2026 Tacoma hybrid, choose **Double Cab** and **4WD** to show the hybrid engine.
- The app allows some combinations that were never sold. Confirm the cab, grade, engine and paint on the vehicle.
- The tank size is an estimate. Check the owner's manual and correct it in setup if it differs.
- **Hybrids:** use manual trips and fill-ups for MPG. The app reads standard engine trouble codes and readiness. It skips automatic trips and air-flow MPG, and it cannot read the traction battery.

## Connect a scanner while parked

Park outdoors on level ground, secure the vehicle and set the parking brake. Use Park for an automatic or Neutral for a manual during the stationary check. With the engine off, plug the scanner into the diagnostic socket, typically under the driver’s side of the dash. Turn the ignition on. Close other scanner apps.

<img src="bluetooth.png" alt="Scanner connection menu with Bluetooth LE selected" width="300">

1. Tap **Bluetooth** on the dashboard. Select **Bluetooth Classic · Paired** for a serial adapter already paired in Android settings, or **Bluetooth LE · Nearby** for a low-energy adapter.
2. Tap **Manual connection**, grant the requested Bluetooth permissions and select your own adapter. Only choose a device you can identify. Older Android versions may require location permission for BLE discovery.
3. Keep the app open. Check the active vehicle. If VIN reading stalls, confirm the vehicle manually, uncheck **Read VIN and check active vehicle** and reconnect.
4. Check **Diagnostics → Adapter check** for the connection type, protocol and responding sensors. Run **Scan ECU** to read codes. Dashes mean the value is unavailable. Zero speed and RPM are expected while parked with the engine off.
5. Tap **Disconnect** when done. Leave codes intact while testing. Do not operate the app while driving.

## Service and fuel logs

- **Maintenance → Log service** records mileage, costs, photos and parts. To attach a photo, scroll to the bottom of the form and tap **Add receipt or job photo**. Tap an attached photo to open it, then **Save a copy** to keep it outside the app. Check reminders against the maintenance guide for your engine and driving conditions.
- For the profiles added in 2.3, reminders follow the standard schedule in that model year's Toyota or Lexus maintenance guide, and the Maintenance page links the guide. Extra services for towing, dust, short trips and off-road use are not included.
- **Trips → Fuel log** calculates MPG between full tanks. Record each fill-up, including partial fills.

## Known issues

**Diagnostics → Known issues** lists recalls, service campaigns and bulletins for the selected vehicle, with symptoms, checks and **Source** links. Entries for your year and version come first. A scanned code that matches an entry links to it.

- An entry labeled **Toyota or NHTSA document** links the recall or bulletin it was written from. One labeled **Factory repair manual** comes from the repair manual for that vehicle.
- An entry marked **Owner reports** is a problem owners describe that no Toyota or NHTSA document covers. It says how many reports it rests on and links where they can be read: NHTSA's page for a model year, or a forum thread. These reports are owners' own accounts and nobody verified them. A count shows that a problem is reported, not how common it is.
- The list cannot tell whether a recall was done on your vehicle. Check the VIN at [nhtsa.gov/recalls](https://www.nhtsa.gov/recalls) or with a dealer.

See [vehicle coverage](COVERAGE.md#schedules-and-known-issues) for what is included and left out.

## Manuals and offline access

Search **Manuals** by part or code, such as **P0420**. Topic indexes work offline for supported profiles, which are the model years through 2012. For later years **Manuals** links the manufacturer's site. Results marked **Online** require a connection. Check the vehicle and engine before using a procedure. Official information is available through [Toyota TIS](https://techinfo.toyota.com/), which may require a subscription.

For offline procedures, use **Manuals → Downloads → Import PDF or manual ZIP** with documents you have permission to store. PDFs appear across profiles. A supported repair ZIP must match the selected edition. Reopen the document offline to confirm it was saved.

## Back up or restore

**Garage → Back up all** saves a private JSON file. Keep separate copies of manuals and recordings, which a backup does not include.

A backup is one file while it fits in 16 MB. When attached photos push it past that, the app lists several files: one with the records and one or more with photos. Tap **Save** beside each one and keep them together. If the photos cannot be read, the app offers a backup without them.

Choose **Restore backup** on first launch or **Garage → Restore** later. For a backup saved as several files, select the records file and all its photo files at once. The app says how many photo files it found. Photos in a file you did not select are left out. Review the summary before confirming. Restoring into an existing garage adds separate copies of the vehicles. Repeated restores can create duplicates.

## Updates

Open **Vehicle settings → App updates**. Use **Check now** for a manual check. **Check GitHub daily** controls automatic checks. Choose **Enable Android alerts** for system notifications. The app opens the release page for review and leaves installation to you.

[Scanner troubleshooting](SCANNERS.md#troubleshooting) · [Parked test checklist](TESTING.md) · [Privacy](PRIVACY.md)
