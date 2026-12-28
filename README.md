# Baby Monitor

Turn a Mac into a baby monitor, and watch and listen from your phone over your home Wi-Fi.
There is no account, no cloud service and no recording.

**Version 2.1.0** · [What's new](CHANGELOG.md)

> **Read this first.** Baby Monitor is a convenience. It is not a medical or safety device, and it
> never replaces checking on your baby. It can fail without warning. See the [disclaimer](DISCLAIMER.md).

## Download

You need the Mac app and at least one phone app.

| For | File | Needs |
| --- | --- | --- |
| Mac | [BabyMonitor-2.1.0-mac.zip](mac/BabyMonitor-2.1.0-mac.zip) | macOS 14 or later, with a microphone and optional camera |
| Android | [BabyMonitor-2.1.0-android.apk](android/BabyMonitor-2.1.0-android.apk) | Android 8 or later, on a 64-bit ARM phone |
| iPhone | [BabyMonitor-2.1.0-ios-unsigned.ipa](ios/BabyMonitor-2.1.0-ios-unsigned.ipa) | iOS 17 or later, and signing with your own Apple Account |

## Install

### Mac

1. Open the zip file and drag **Baby Monitor** to Applications.
2. Open it. macOS will say that it cannot check the app, because it is not notarised by Apple.
3. If you trust this download, go to **System Settings > Privacy & Security**, find the message
   about Baby Monitor and choose **Open Anyway**.
4. Choose **Start Broadcasting**. Allow the microphone, local network, incoming connections and camera when using video. Choose **Audio only** beforehand to leave the camera off.

### Android

1. Open the APK file on the phone.
2. Android asks whether to allow apps from this source. Allow it for the app you downloaded with. You
   can turn that off again afterwards.
3. Allow the camera (to scan the pairing code) and notifications (for alarms).

### iPhone

Apple does not let an iPhone open this file directly. It is **unsigned**, so you must sign it with your
own Apple Account, using a signing tool that you trust. With a free account, the app stops opening
after 7 days and must be signed again.

## Pair and use

1. While broadcasting choose **Pair a Phone** or **Manage Phones** on the Mac. Enter a name and click **Add phone**. On that phone, tap **Scan code** and scan its own code.
2. Tap **Start listening**. The phone must be on the same Wi-Fi as the Mac.
3. **Test it before you rely on it.** Lock the phone, stop the broadcast on the Mac, and check that you
   hear the alarm from where you sleep.

Keep codes private. Anyone with a copy on your network can use that access. Choose **Manage Phones → Revoke** on the Mac to remove a code. Other entries stay paired.

**Upgrading from 1.0** keeps your old shared code active. Use **Add phone** to make individual codes. On each phone choose **Settings → Forget this Mac** before scanning its own code. Revoke **Existing phones (shared)** after moving everyone. There are five access slots, including the shared group.

### Controls and night features

- Tap **Night** in the bottom dock (or **Audio Only** on the video card) to switch into OLED Bedside Mode with a dimmed clock, breathing sound halo, and **Hold to Peek Video**. When video is available, tap the picture-in-picture button to watch over other apps on supported devices.
- Tap the live **Nursery Sound** card to adjust noise alert sensitivity, choose presets, or run the 10-second **Auto-Calibrate** room noise measurement.
- Enable **Detect Possible Cries** before starting on the Mac to receive separate possible-cry alerts. Detection runs locally and can be mistaken. Each phone also warns when the Mac is on battery.
- Cry and noise alerts chime every 8 seconds until you tap **I’m checking** in the app or on the notification (on iPhone, touch and hold the notification to see it). They then stay quiet for 2 minutes. The lost-sound alarm always works. To get single notifications instead, turn off **Repeat until I respond** under Sound & Alerts.
- Enable **Detect Movement** before starting on the Mac to be notified when something moves in the picture, from one minute after starting and at most every two minutes. Leave some light on, and point the camera at the cot. Pets, curtains and shadows can trigger it.
- The Mac's battery percentage shows at the top of the phone screen. Phones warn when it goes onto battery, and again at 20% and 10%.
- Enable **Allow Talkback** on the Mac to speak back. Hold **Hold to Talk** in the bottom dock (or in landscape fullscreen) and release to stop. Each press lasts up to 15 seconds. Test the Mac speaker volume and watch for feedback.
- On the Mac, enable **Auto-Darken Screen** to dim the display automatically 30 seconds after starting, or press **Command+D** (or use the Menu Bar icon) to darken immediately.
- Stopping the monitor on the phone requires holding the **Hold** power button for one second, and silencing a connection loss alarm uses **Slide to Silence** to prevent accidental taps at night.

### At night

- Keep the Mac plugged in, with its lid open and out of the baby's reach, along with its cable.
- Choose **Darken Screen** to turn the display black. The Mac stays unlocked while broadcasting.
- Leave a dim night light on. The camera cannot see in the dark.
- Keep the phone charging, on Wi-Fi, with its volume up.

## If something goes wrong

- **The phone keeps looking for the Mac:** check that the Mac is broadcasting, that both are on the same
  Wi-Fi rather than a guest network, and that any VPN is off.
- **The Mac says the microphone sends no sound:** allow Baby Monitor in **System Settings > Privacy &
  Security > Microphone**.
- **No alarm:** allow notifications for Baby Monitor. Turn up the alarm volume on Android, or the media
  volume on iPhone.
- **Alerts are too quiet:** the chime uses the alarm volume on Android and the media volume on iPhone.
- **iPhone:** the alarm cannot sound during a phone call. It starts when the call ends.

## Check your download

Compare the file with [SHA256SUMS.txt](SHA256SUMS.txt). From this folder:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

This finds a damaged file. It does not prove who made it, so download only from a source you trust.

## Legal

- [Licence](LICENSE.txt)
- [Disclaimer](DISCLAIMER.md)
- [Privacy](PRIVACY.md)
- [Third-party notices](THIRD-PARTY-NOTICES.txt)

Copyright © 2026 Manas Mehrotra. All rights reserved. Mac and iPhone are trademarks of Apple Inc.
Android is a trademark of Google LLC. This project is not connected with or endorsed by either company.
