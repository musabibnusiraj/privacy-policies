# Privacy Policy for Success Call

**Last Updated:** 15 November 2026

Thank you for choosing Success Call ("we," "us," "our"). This Privacy Policy
explains what information the app handles, why, and what leaves your device. It
applies to every version of Success Call: **Android, iOS, Web and Windows**.

**In short:** Success Call has no accounts, no analytics, no advertising and no
tracking. It never accesses your location. It does connect to the internet to
download prayer-time data and to receive prayer notifications.

---

## Information We Collect

### We do not collect personal information

There are no accounts. We never ask for your name, email address, phone number
or date of birth, and we have no server that stores anything about you.

### We do not access your location

Success Call **does not** request, access or use your device's GPS or location
services on any platform.

- Prayer times come from a **district or zone you select manually**, covering
  all 25 administrative districts across the 13 official prayer zones in Sri
  Lanka.
- The **Qibla compass** uses your device's magnetic and motion sensors together
  with the fixed centre coordinates of your selected zone or district. It does
  not read your actual GPS position.
- The **masjid map** displays mosque locations across Sri Lanka and lets you
  browse them island-wide or scoped to your selected district or zone. It does
  not center on, follow or read your device's position.

### Information stored only on your device

Your settings, cached content and mosque records are saved in your device's
local app storage and SQLite database:

- Selected prayer district, zone and calculation source
- Iqamah offsets and prayer-time manual adjustments
- Notification preferences and selected adhan alert sounds
- Downloaded adhan and notification sound files (cached locally from our sound
  catalogue)
- Display preferences (theme, language, clock style, widget options)
- A cached copy of prayer times, Hijri calendar data and the masjid map listing,
  so the app works offline

We never receive this data. Uninstalling the app deletes it from your device.

**Android device backup:** if you have Google's device backup turned on in your
phone's settings, Android may include the app's settings in the backup stored in
*your own* Google account, and restore them when you reinstall the app or set up
a new phone. That backup is made by Android, is controlled from your device's
backup settings, and is not accessible to us.

### Home screen widgets and lock screen (Android and iOS)

The optional "Next Prayer" and "Prayer List" home screen widgets, and on Android
the optional lock-screen notification showing the next prayer, read the prayer
times already cached on your device. They do not make their own network requests
and do not send any data anywhere.

---

## Information That Leaves Your Device

Success Call is **not** a fully offline app. The following things involve a
network.

### 1. Prayer-time, calendar, masjid directory and audio data

The app downloads prayer times, Hijri calendar data, the masjid location
listing, and optional downloadable adhan audio files from our static hosting on
GitHub Pages (`successcall.github.io`).

These are plain file downloads — the app sends no personal data. As with any
website, the hosting provider (GitHub) automatically processes your **IP
address** in its standard server logs to deliver the file. We do not receive,
store or have access to those logs.

### 2. Masjid map tiles, navigation and reporting

The **masjid map** screen shows mosque locations across Sri Lanka. The listing
is compiled by us from [OpenStreetMap
contributors](https://www.openstreetmap.org/copyright), the [Overture Maps
Foundation](https://docs.overturemaps.org/attribution), publicly listed places
on Google Maps, and corrections sent in by the community. It is bundled into the
static listing described above — the app does not query any of these sources
live and never sends your location to them. The map itself is drawn with
OpenStreetMap imagery, not the Google Maps service.

The map's background tiles (the map imagery itself) are loaded directly from
OpenStreetMap's tile servers (`tile.openstreetmap.org`) as you pan and zoom.
Like any web request, this exposes your **IP address** to OpenStreetMap's
infrastructure to deliver the map image; no other data about you is sent.

**External navigation and issue reporting:** When viewing a masjid's details,
you may choose to tap for driving directions. This hands off the masjid's
location to an external map application or website (Apple Maps on iOS, Google
Maps or your preferred navigation app elsewhere). Only the masjid's location is
passed on, never yours; what happens next is governed by that application's own
privacy policy. If you tap to report a correction or a missing masjid, the app
opens WhatsApp with a pre-filled message containing the mosque's public details;
no message is sent unless you review and send it yourself.

### 3. Connectivity check

Before downloading anything, the app asks your device's operating system whether
a network connection (Wi-Fi, mobile data or Ethernet) is available. This check
happens entirely on your device: it sends no request to any server and shares
nothing with us or with any third party.

### 4. Prayer notifications (Firebase Cloud Messaging)

*Android and iOS only.*

To deliver prayer-time notifications reliably, the app uses Google Firebase
Cloud Messaging. This involves:

- A **device registration token** generated by Google, which identifies your app
  installation so a notification can reach it. It is not linked to your
  identity.
- A **topic subscription** matching your selected prayer zone (for example
  `prayer_newZones_Zone4`), so your device receives alerts for the right zone.
  This tells our messaging provider which zone you chose, but nothing about who
  you are.

The token is deleted when you uninstall the app. Firebase's handling of this
data is governed by [Google's Privacy
Policy](https://policies.google.com/privacy).

> We do not use Firebase Analytics, Crashlytics, advertising or any other
> tracking service.

---

## Permissions by Platform

Only the permissions relevant to your platform are ever requested, and features
a platform cannot support are hidden rather than shown as broken options.

### Android

| Permission | Why |
|---|---|
| Notifications | Prayer time reminders |
| Internet / Network state | Download prayer data, receive notifications |
| Exact alarms | Fire the adhan at the precise prayer minute |
| Run at startup | Restore scheduled prayer alerts after a reboot |
| Foreground service (Special use) | Maintain reliable alarm triggers and silent mode scheduling without background interruption |
| Ignore battery optimisation *(optional)* | Stop the system delaying prayer alerts |
| Do Not Disturb access *(optional)* | The Silent Mode feature, which mutes your phone during prayer |
| Modify audio settings *(optional)* | Silent Mode |
| Wake lock / full-screen intent | Keep the prayer display awake, show the adhan alert |
| Storage write *(Android 9 and older only)* | Save downloaded adhan audio to the shared notifications directory so the system can play it |
| Vibrate | Notification vibration |

The optional permissions are only requested if you turn on the feature that
needs them, and the app works without them.

### iOS

| Permission | Why |
|---|---|
| Notifications | Prayer time reminders |
| Motion & compass sensors | Qibla direction |

iOS does **not** ask for location, and the app cannot change your ringer, Do Not
Disturb or Focus mode — Apple provides no such capability to apps, so the Silent
Mode feature does not exist in the iOS version.

### Web

The web version stores preferences in your browser's local storage. It does not
send notifications and does not use cookies or trackers.

### Windows

The Windows version stores preferences and cached prayer data in a local SQLite
database and shows notifications through the Windows notification system. It can
minimize to the system tray so prayer reminders continue running when the main
window is closed. It does not use Firebase.

---

## Sensors

The Qibla compass reads your device's **magnetometer and accelerometer** (fused
orientation sensors) to compute your device's heading relative to True North
using the magnetic declination of your selected zone or district. Sensor
readings are processed momentarily and strictly in-memory on your device to draw
the compass; they are never recorded, logged or transmitted.

## Children's Privacy

Success Call is suitable for all ages. We do not knowingly collect any personal
information from anyone, including children under 13, and there are no accounts,
messaging features or user-generated content.

## Data Security and Retention

- Preferences and cached prayer data are stored in your device's app-private
  storage, protected by your operating system.
- We operate no user database, so there is no store of personal data to breach.
- Uninstalling the app removes all locally stored data and invalidates the
  notification token. A copy of your settings may remain in your own Google
  account if Android device backup is on (see above).

## Sharing

The app can let you share a screenshot-style image of the home screen (for
example, to send prayer times to someone) using your device's normal share
sheet. This only happens when you tap the share button, the image is generated
on your device, and we do not receive a copy of it.

## Your Choices

- **Turn off notifications** in the app or in your system settings at any time.
  This also stops zone topic subscriptions.
- **Use the app offline.** Once prayer times, the Hijri calendar and the masjid
  map listing are cached, the app continues to work and to show alerts without a
  network connection (though map tile images need a connection to load).
- **Delete everything** by uninstalling the app, or by using *Reset App* in
  Settings. To also remove settings saved by Android device backup, manage or
  turn off backup in your device's Google backup settings.

## Donations

If the app invites you to support its development, any contribution is made
outside the app through the external link provided. We do not process, collect
or store payment card details.

## Third-Party Services

| Service | Purpose | Platforms | Policy |
|---|---|---|---|
| Google Firebase Cloud Messaging | Prayer notifications | Android, iOS | [Google](https://policies.google.com/privacy) |
| GitHub Pages | Hosting prayer-time data files, Hijri calendar, masjid directory and audio files | All | [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) |
| OpenStreetMap | Masjid map tile imagery, and mosque location data (via Overture/OSM) bundled into our hosted listing | All | [OSM Foundation](https://wiki.osmfoundation.org/wiki/Privacy_Policy) |
| Overture Maps Foundation | Mosque location data bundled into our hosted listing (no live queries) | All | [Overture](https://docs.overturemaps.org/attribution) |
| Google Maps | Some mosque locations in our hosted listing (no live queries); opened only if you tap for directions | All | [Google](https://policies.google.com/privacy) |
| Android device backup | Optional backup of app settings to your own Google account, controlled in device settings | Android | [Google](https://policies.google.com/privacy) |
| Google Play | App distribution and in-app updates | Android | [Google](https://policies.google.com/privacy) |
| Apple App Store | App distribution | iOS | [Apple](https://www.apple.com/legal/privacy/) |

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be posted here
with an updated "Last updated" date. Material changes to what data leaves your
device will also be noted in the app's release notes.

## Contact Us

Questions or suggestions about this Privacy Policy:

- Email: [musabibnsiraj@gmail.com](mailto:musabibnsiraj@gmail.com)
- Web: [musabibnusiraj.github.io](https://musabibnusiraj.github.io/)

---

© 2026 Success Call. This policy covers the Android, iOS, Web and Windows
versions of the app.
