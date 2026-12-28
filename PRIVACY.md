# Privacy

Baby Monitor has no accounts, servers, advertising or analytics. Its developer receives nothing from it.

| Data | What happens to it |
| --- | --- |
| Sound and video | Sent, encrypted, from the Mac straight to paired phones on your Wi-Fi. Played and discarded. Never recorded |
| Pairing keys | The Mac keeps a label and credential for each access entry in a user-only file. Each phone keeps its pairing in secure storage. Earlier phones may share a key |
| Talkback | With your permission, the phone microphone sends encrypted live voice to the Mac during a held press. Other listeners can hear speech picked up by the Mac microphone |
| Cry detection | When enabled, Apple Sound Analysis runs on the Mac. Phones receive a possible-cry flag. Audio is discarded after processing |
| Movement detection | When enabled, the Mac compares tiny brightness grids of the camera picture in memory. Phones receive a movement flag. Each grid is discarded after the next comparison |
| Battery | The Mac sends its charge level to paired phones |
| Alerts | Local notifications may reveal battery status, monitoring interruptions and possible noise, crying or movement on a lock screen |
| Settings | Broadcast preferences are kept on the Mac. The phone stores listening preferences and calibrated thresholds. Android also keeps the current threshold locally for service recovery |
| Phone camera | Used only to scan the pairing code. Pictures are not kept |

## Good to know

- Other devices on your Wi-Fi can see that a Baby Monitor broadcast is running, under a random name. They
  cannot see or hear it without the pairing key.
- The Android app reads the pairing code with Google's ML Kit library, which works on the phone. The part
  that sends that library's usage statistics to Google has been removed from this app.
- Apple, Google, or the site you downloaded from may collect their own data, such as crash reports or
  download logs. Their own policies apply.

Revoke individual codes using **Manage Phones** on the Mac. Forgetting a Mac on one phone does not invalidate a copied code. To remove local data, choose **Forget this Mac**, clear the phone app’s data where available and remove it. On the Mac, quit, remove the app, its preferences and the folder `~/Library/Application Support/BabyMonitor`.
