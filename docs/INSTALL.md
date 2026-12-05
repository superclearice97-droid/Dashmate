# Installing DashMate

Download the files from the newest release on the [Releases](https://github.com/superclearice97-droid/Dashmate/releases/latest) page.

## Android (phone or tablet)

1. On the phone, open the release page and tap **DashMate.apk**.
2. When asked, allow your browser to **install unknown apps** (Android shows a switch for this).
3. Tap **Install**, then **Open**.
4. Allow **location** (for speed and the map). Camera is asked for only when you use pairing or road reading.

To update, install the newer APK the same way. Your settings and songs are kept.

## iPad / iPhone

Apple only lets you install apps from outside the App Store by *sideloading* them with your Apple ID. It's free, with two limits: **apps must be refreshed every 7 days**, and a free Apple ID can have **3 sideloaded apps** at a time. (A paid Apple Developer account, $99/year, removes the 7-day limit.)

The easiest way from a Linux PC (including CachyOS) is **iloader**, which installs **SideStore**. SideStore then installs DashMate and refreshes it on the iPad itself, without the computer.

1. On the PC, install **iloader** (on CachyOS/Arch, search the AUR for `iloader`; other systems: [iloader.app](https://iloader.app) or its [GitHub page](https://github.com/nab138/iloader)). It needs `usbmuxd`, which is in CachyOS's repositories.
2. Plug the iPad into the PC with a cable and tap **Trust** on the iPad.
3. Open iloader, sign in with your Apple ID and choose **Install SideStore**. It also sets up SideStore's pairing file.
4. On the iPad, go to **Settings › General › VPN & Device Management** and trust your Apple ID's developer profile. On iOS 16 or newer, also turn on **Settings › Privacy & Security › Developer Mode** and restart when asked.
5. Download **DashMate.ipa** on the iPad (Safari saves it to Files).
6. Open **SideStore** › **My Apps** › **+**, then choose **DashMate.ipa**.
7. Every few days, open SideStore and tap **Refresh All** (it shows how many days are left). Refreshing without the PC uses a small VPN helper app that SideStore asks you to install the first time.

SideStore's own guide has pictures and troubleshooting, and it is the place to check if a step changes: [docs.sidestore.io](https://docs.sidestore.io).

> **Simpler but needs the PC every week:** iloader can also install DashMate.ipa directly. Then plug the iPad in and reinstall it with iloader every 7 days.

## Using a Wi-Fi-only iPad with your phone's GPS (experimental)

A Wi-Fi-only iPad has no GPS chip; it only guesses its location from Wi-Fi (DashMate shows **Wi-Fi location only**). For the iPad to work fully on its own, use a **Bluetooth GPS receiver** (for example Garmin GLO or Bad Elf; iPadOS uses it automatically, no setup in DashMate) or an iPad with cellular. Otherwise, use your phone as the GPS:


1. **Install DashMate on the phone too** (the APK on Android, the .ipa on iPhone, as above). Open it once and accept the terms.
2. Turn on **Personal Hotspot** on the phone and connect the iPad to it. The iPad now has internet through the phone.
3. On the iPad tap the **pair** button (blue) › **This is the screen**. A QR code appears.
4. Point the **phone's normal Camera app** at the iPad's code and tap the banner. It opens DashMate on the phone. (Or in DashMate on the phone: **pair** › **This is the phone**, then scan.)
5. The phone shows its own code. Hold it up to the iPad's front camera.
6. Both say **Paired**. The iPad now shows the phone's speed and position.
7. If the phone asks to allow DashMate to find devices on your **local network**, tap **Allow** (an iPhone needs that to reach the iPad). Keep DashMate open on the phone for a few seconds while it checks that the iPad is receiving.
   - Once the phone says the iPad is receiving, leave DashMate open on both devices for the first test. While parked, lock the phone for 30 seconds and watch the iPad. If it shows **Waiting for phone** or a dash instead of speed, reopen DashMate on the phone and leave it open while sharing. Unlocking after the test may show a diagnostic on the phone.
   - If it says **Don't lock this phone yet**, it tells you why (for example the Local Network switch on an iPhone, or the iPad being on a different Wi-Fi) and keeps working with its screen on until that's fixed. Once it's fixed it switches to "you can lock" by itself.
   - Both devices need the **same DashMate version**; they tell you if they don't match.
   - **Android** shows a "DashMate is sharing GPS" notification the whole time, with a **Stop sharing** button.
   - **iPhone** shows the location arrow in the status bar. Don't swipe DashMate away in the app switcher; that stops it.
8. When you're done, tap **Stop sharing** (in DashMate on the phone, or in the Android notification).

If the phone says no app can open the code, DashMate isn't installed on the phone yet.

To also use road reading, mount the phone so its back camera sees the road, keep DashMate open on it and turn on **Road reading** on the phone. The iPad shows the results.

Keep DashMate open on the iPad; it is the screen. If the iPad says **Not hearing from the phone**, check the hotspot is still on; if that doesn't help (or after restarting DashMate on either device), pair again. Pairing needs iOS 16.4 or newer.

Road reading results still go over the pairing link, so they only reach the iPad while DashMate is open on the phone.

## Controlling Spotify, Apple Music and other music apps (experimental)

- **Android:** open the **Music** button › **Allow music control**, then turn on **DashMate** in the notification access list. Start music in any app once; DashMate's media card then shows and controls it. DashMate uses this permission only for media controls and doesn't read your notifications.
- **iPad / iPhone:** open the **Music** button › **Connect Apple Music** and allow access. DashMate controls Apple Music and lists your playlists. Apple doesn't let apps control Spotify or other music apps on iOS; use their own controls (or the Control Center).
