# City of Groves Fleet Manager — Downloads

Download the Fleet Manager app for the City of Groves municipal garage.

**Latest version: 1.5.1** — [go to the download page](https://github.com/freightops-pro/fleet-manager-downloads/releases/latest)

| Device | File |
|---|---|
| Windows PC (shop terminals, office) | `FleetManager-1.5.1-windows.zip` |
| Android phone or tablet | `FleetManager-1.5.1-android.apk` |

## Install on Windows

1. Download `FleetManager-1.5.1-windows.zip`.
2. Right-click the zip and choose **Extract All…**. Pick a permanent place, such as `C:\FleetManager`.
3. Open the extracted folder and double-click **fleet_manager.exe**.
4. The first time, Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**.
   This appears because the app is not code-signed yet.

Keep every file in the folder together. The app will not start if `fleet_manager.exe` is moved out on its own.

## Install on Android

1. **Updating from 1.4.0 or 1.5.0?** Just install the new version over it.
   **Updating from 1.3.0 or older?** Uninstall the old Fleet Manager app first. From 1.4.0 the
   app is signed with the City of Groves release key, and Android won't install it over the old one.
   Nothing is lost -- all data lives on the server.
2. Download `FleetManager-1.5.1-android.apk` on the phone or tablet.
3. Open it. If Android asks, allow your browser or file app to **install unknown apps**.
4. Tap **Install**, then open **Fleet Manager**.

## Signing in

Sign in with the username and password your shop manager gave you.
Forgotten passwords are reset by a shop manager under **Settings → Users**.

Tick **Remember me on this device** and choose a 4–6 digit PIN. After that you only enter
your PIN (or use Face ID / fingerprint on a phone). Five wrong PINs, a password reset, or
**Sign out & forget this device** sends you back to the password screen.

A shared PC or phone can remember several people. The sign-in screen then asks **Who are
you?** — tap your name and enter your PIN. Someone new taps **Someone else** and signs in
with their password once.

Department heads sign in the same way and see only their own department's vehicle costs.

## Key cabinet tablet

1. A shop manager adds a user with the role **Key Kiosk (key cabinet tablet)** under
   **Settings → Users**.
2. Install the Android app on the tablet and sign in with that account. Tick
   **Remember me on this device** and choose a PIN.
3. The tablet now shows only the key kiosk. Employees hold their badge up to the camera, then
   take or return keys. To lock the kiosk, press and hold the key icon in the top-left corner.

Recommended tablet settings: keep it plugged in, set the screen to stay on while charging, and
turn on **App pinning** so the kiosk can't be closed.

## What's new in 1.5.1

> **Every PC and phone must update to 1.5.1.** Older versions can no longer add employees
> or users.

- **Drivers and other key holders are users.** There is no separate key-holder list any more.
  Add the person under **Settings → Users** with the role **Driver** (or their real role) and
  enter or scan their badge number and phone there. Existing badge numbers were carried over.
- **New vehicles can get their key right away.** When adding a vehicle, tick **Add its key**
  and give it a key number for the key cabinet.
- **Several people per device.** A shared shop PC or phone remembers everyone who ticked
  **Remember me**; pick your name and enter your PIN.
- Security fix for user accounts (recommended for everyone).

## What's new in 1.5.0

- **Key management.** City employees check keys out and back in themselves at a key cabinet
  tablet by scanning their badge. Vehicle keys can also be found by scanning the vehicle's VIN.
  Each check-out can have a due-back time; overdue keys show in red.
- **Keys screen** (for users with **Key access**): who has every key, the people allowed to
  take keys with their badge numbers, and the full history with a CSV export.
  Keys can also be checked out and in at the counter. Tags can be printed for building, gate
  and other keys (standard 1" x 2-5/8" address labels).
- **Key access and overdue alerts** are switched on per person by a shop manager under
  **Users → Edit**. People with overdue alerts get an email when a key isn't returned on time.
- Badge numbers can be scanned with the camera when adding a user.
- **Clear demo data** also clears keys and key history.

## What's new in 1.4.0

> **Every PC and phone must update to 1.4.0.** Older versions can no longer reach the data.

- **Secure sign-in.** The database is now locked: nothing can be read or changed without signing
  in, and each person only gets what their job needs (mechanics the shop, department heads their
  own department's costs, city staff their own requests).
- **Import past costs.** Shop Manager → Vehicles → **Import Past Costs** loads repair and expense
  history from a spreadsheet (CSV or Excel; download the template from the import window).
  Past repair labor, parts and outside-vendor work count in the right columns of the cost reports.
- **Delete users.** Shop managers can delete an account from Users → Edit. Anyone with work
  history can only be deactivated, so the history stays intact.
- **Clear demo data** now also clears invoices and keeps the lubricant price list.
- The Android app is signed with the City of Groves release key.

## What's new in 1.3.0

- **Cost tracking.** Every vehicle's labor, parts, fluids, outside-vendor and other expenses,
  with cost per mile.
- **Price history.** Every part keeps its past prices, with the change since the last price.
  Bulk items (drums, totes) can be entered by container price; the unit cost is worked out.
- **Lubricants and additives.** Log oil, DEF, antifreeze and the like to a vehicle or charge
  them to a department, in quarts or gallons. Stock is deducted automatically. The shop's
  lubricant price list is preloaded.
- **Mileage log.** Odometer readings are kept for every vehicle.
- **Expenses.** Fuel, tires, towing, registration, insurance and other costs per vehicle.
- **Cost reports.** By fiscal year (Oct 1 – Sep 30), quarter, month, week, day or any date
  range, with pie charts, trends, this year against last year, and CSV exports.
- **Department heads** get a read-only view of their own department's vehicle costs.
- **Remember me** with a PIN, plus Face ID / fingerprint on phones.

## What's new in 1.2.1

- The Shop Manager screen now works on phone-sized screens.
- Shop Info settings include the shop's address, phone and email.
- Username and password sign-in (replaces the old 4-digit PIN).
- Vendor profiles and a single Settings screen.
