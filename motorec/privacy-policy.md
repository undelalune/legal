# Privacy Policy – MotoRec

| |                                                                              |
|---|------------------------------------------------------------------------------|
| **Effective date** | 3 December 2026                                                              |
| **App** | MotoRec (Android and iOS)                                                    |
| **Developer / contact** | undelalune · [support@undelalune.com](mailto:support@undelalune.com) |

---

> **In short:** MotoRec keeps all your data on your device. We – the developer – do not operate any servers and never receive your recordings, locations, transcripts, or any other content you create in the app. Speech-to-text runs entirely on your phone. The app goes online to download the speech model, to show maps, and for the services that keep it free: a banner ad from Google AdMob after an ad-free period at the start, crash reports through Firebase Crashlytics, and the settings of the ad-free period from Firebase Remote Config. On iPhone the system asks before ads may use your advertising identifier. Each of them is listed in [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties), with what it receives. A one-time in-app purchase removes the ads.

---

## 1. Who is responsible

This app is published by an individual developer ("we", "us"). For any privacy question you can reach us at [support@undelalune.com](mailto:support@undelalune.com).

---

## 2. What data the app handles and where it is stored

Everything you create or capture in MotoRec is stored **only on your device**:

| Data | Format | Stored |
|---|---|---|
| Audio recordings | `.m4a` / `.opus` | Device only |
| GPS tracks | `.gpx` | Device only – optional |
| Transcripts | `.txt` / `.jsonl` | Device only |
| Tags, titles, metadata | – | Device only |
| App settings | – | Device only |
| Whether you bought "Remove ads" | – | Device only (Google Play or the App Store keeps its own record of the purchase) |
| The dates of the ad-free period | – | Device only (on iOS in the Keychain, see the ad-free period note in [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties)) |

We do not have a copy of any of this. It does not leave your device unless **you** explicitly share or export it (see [section 7](#7-sharing-and-export)).

On iOS, recordings, tracks and transcripts are kept in the app's folder, which you can also open in the Files app (*On My iPhone → MotoRec*).

> **Device backups:** Backups are a system feature controlled by your device's backup settings, not by us, and they are covered by [Google's](https://policies.google.com/privacy) or [Apple's](https://www.apple.com/legal/privacy/) privacy policy.
>
> - **Android** may include your app settings (tags, favorites, preferences) in your device's own Google backup or in a device-to-device transfer when you migrate phones. Recordings, GPS tracks, and transcripts are explicitly **excluded** from cloud backups.
> - **iOS** includes the app's data – recordings, GPS tracks and transcripts too – in your iCloud backup or in a backup on your computer, if you have those turned on, so that they come back on a new iPhone. The downloaded speech model is left out of the backup: it is large, and it can be downloaded again.

---

## 3. Microphone

The app records audio only while you actively start a recording – from the app, a widget, Control Center, the Action button, Siri or CarPlay on iOS, or from the app, its widget, Quick Settings or Android Auto on Android. Recordings are written to local files on your device and are never uploaded to us or to any third party automatically. On iOS the system shows its recording indicator for as long as the microphone is in use.

---

## 4. Location and GPS tracks

If you turn on GPS tracks, the app uses your device's location to record the route of each recording to a local `.gpx` file alongside it. On Android this is `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`; on iOS it is location access *While Using the App*, which also covers a recording that keeps running with the screen off. This location data:

- is used solely to draw and replay **your** track;
- is stored only on your device;
- is never transmitted to us.

You can record audio without granting location access – only the GPS-track feature needs it.

---

## 5. Speech-to-text (transcription)

Transcription is performed **entirely on your device** using an on-device speech-recognition engine (whisper.cpp). Your audio is **not** uploaded anywhere for transcription.

To make transcription work, the first time you use it the app downloads a speech-recognition **model file** (see [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties)).

---

## 6. When the app connects to the internet, and third parties

MotoRec uses the network only for the features listed below. In each case the request carries none of your recordings, transcripts or tracks, but the third party will – like any web server – see your IP address and the specifics of the request. Their own privacy policies apply.

| Feature | Third party | What is sent | Policy |
|---|---|---|---|
| Speech model download | [Hugging Face](https://huggingface.co) | Download of a public file – no content or personal data | [Privacy policy](https://huggingface.co/privacy) |
| Map tiles (Android) | [CARTO](https://carto.com) / [OpenStreetMap](https://www.openstreetmap.org) | IP address + approximate map area | [CARTO](https://carto.com/privacy/) · [OSM](https://www.openstreetmap.org/copyright) |
| Maps (iOS) | Apple Maps (MapKit), part of iOS | IP address + approximate map area, handled by Apple as for any app that shows a map | [Apple Privacy Policy](https://www.apple.com/legal/privacy/) |
| Open track externally (Android) | External map app of your choice (e.g. Google Maps) | Track coordinates, handed to the app you select | App's own policy |
| Crash reporting | [Firebase Crashlytics / Google](https://firebase.google.com/products/crashlytics) | Stack trace, device model, Android or iOS version, app version, time of the crash, a Firebase installation ID – **not** recordings, transcripts, or GPS tracks | [Google Privacy Policy](https://policies.google.com/privacy) |
| Ad-free period settings | [Firebase Remote Config / Google](https://firebase.google.com/products/remote-config) | A Firebase installation ID (a random identifier for this app install, not tied to you or your device identity), app version, Android or iOS version, device language and country. Used only to read settings we control remotely, such as how long the ad-free period lasts. Nothing about your recordings, tracks, or usage is sent | [Google Privacy Policy](https://policies.google.com/privacy) |
| Advertising, after the ad-free period | [Google AdMob](https://admob.google.com) | Advertising ID (only if you consent), IP address, device information, general location derived from the IP address | [Google Privacy Policy](https://policies.google.com/privacy) · [How Google uses data from apps](https://policies.google.com/technologies/partner-sites) |
| In-app purchase ("Remove ads") | [Google Play Billing / Google](https://play.google.com) on Android, the [App Store / Apple](https://www.apple.com/app-store/) on iOS | Handled by the store and tied to your Google account or your Apple Account. The app only reads whether the item is owned; **we** never see your name, payment details, or billing address | [Google Privacy Policy](https://policies.google.com/privacy) · [Apple Privacy Policy](https://www.apple.com/legal/privacy/) |

> **Ad-free period:** For a period after installation the app shows no ads at all. While it lasts, no advertising request is made and no consent dialog is shown, because there is nothing to consent to. When it ends, the banner appears, the consent dialog is shown at that point, and the app says once that the period is over. Its length is set by us and fetched through Firebase Remote Config; it may change or be withdrawn at any time and is not part of any agreement with you. The dates the app keeps to track it (when the period started, how long it is, and the last day the app saw) are stored on your device. On Android they are in the app's settings. On iOS they are in the device's Keychain: the system keeps them when the app is deleted, so a reinstall does not start a new period, and moves them to a new device with an encrypted backup. They are not synced through iCloud Keychain and are never sent anywhere. Nothing but those dates is stored there.

> **Consent for ads:** In the European Economic Area and the UK, the app asks for your consent before the first ad is requested. If you consent, ads may be personalised and your advertising ID is used. If you decline, the advertising ID is not used and nothing is stored on or read from your device for advertising; you may still see ads, chosen without a profile of you (Google calls these limited ads). You can review or change your choice at any time – on Android in **Settings → Help & Info → Ad privacy settings**, on iOS in **Settings → Premium → Ad privacy settings**.
>
> On iOS, after that form, the system itself asks whether MotoRec may track you across other companies' apps and websites (App Tracking Transparency). The app explains the request in one line: "Ads in the app can be matched to your interests. Your recordings and routes stay on your phone either way." If you choose *Ask App Not to Track*, the app does not use your advertising identifier (IDFA), and ads are not personalised with it. You can change the answer later in the iOS Settings app, under *Privacy & Security → Tracking*; the app has no switch of its own for it.
>
> Crash reporting and the ad-free period settings start only after that form has been shown (or was not needed).

> **Where ads appear:** a single banner at the bottom of the main screen, never in Android Auto or CarPlay. On iOS it is also hidden while you record.

> **Remove ads:** The one-time purchase removes the banner, and with it the advertising requests, for good. On iOS, *Restore Purchase* in **Settings → Premium** brings the purchase back on a new device or after a reinstall.

---

## 7. Sharing and export

When you use Share or Export, your data leaves the app only at that moment and only to the destination **you** pick (a messaging app, file manager, email, etc.). MotoRec does not send your data anywhere on its own.

---

## 8. What we do NOT do

- We do **not** use analytics or user-tracking SDKs beyond what is described in [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties).
- We do **not** require an account or sign-in.
- We do **not** sync to any cloud or to us.
- We do **not** sell or share your data – we never have it.

---

## 9. Permissions and why they are used

**Android**

| Permission | Purpose |
|---|---|
| `RECORD_AUDIO` | To record audio |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | To record an optional GPS track |
| `BLUETOOTH` / `BLUETOOTH_CONNECT` | To use a connected Bluetooth microphone or headset for recording and playback routing |
| `INTERNET` / Network state | To download the speech model, load map tiles, show ads, send crash reports and fetch the ad-free period settings |
| Notifications | To show the ongoing recording/playback notification |
| Foreground service | So recording, playback, and transcription continue reliably while the app is in the background |

**iOS**

| Permission | Purpose |
|---|---|
| Microphone | To record audio, from the phone or a connected Bluetooth headset |
| Location (*While Using the App*) | To record an optional GPS track, also while a recording runs with the screen off |
| Tracking (App Tracking Transparency) | Asked once ads are about to be shown, to let them use your advertising identifier; see the consent note in [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties) |

On iOS the app needs no permission to use the internet or a Bluetooth headset. Widgets, the Live Activity on the Lock Screen, Siri shortcuts and CarPlay only start, stop and show recordings on your device. Apart from what is described above, the app uses only the system interfaces Apple asks apps to declare for their own settings (UserDefaults), for checking free space before recording or downloading, for file dates, and for the time since the device started, all on the device. The app's own code collects no data. The services in [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties) declare what they collect, including any use of the advertising identifier, in their own privacy manifests.

---

## 10. Data retention and deletion

Because all data lives on your device, you are in full control:

- Delete an individual recording (and its track/transcript) from within the app.
- Uninstalling MotoRec removes all of its data from your device, with one exception on iOS: the dates of the ad-free period stay in the Keychain (see [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties)). Copies in your device's Google or iCloud backup stay until you delete them there.

**If you email us.** *Send feedback* (on Android in *Settings → Help & Info*, on iOS in *Settings → About*) opens your own email app with a message addressed to us; nothing leaves your phone until you send it there yourself. On Android the draft ends with one technical line – the app version, the Android version and the phone model – which you can see and delete before sending. From an email we get your address and what you wrote, and we use them only to reply and to fix what you report. The email stays in our mailbox while the conversation is useful, and we delete it if you ask us to. It is not added to any list and not shared with anyone.

We hold no copies of your recordings, tracks or transcripts, so there is nothing of that for us to delete on your behalf. Crash reports and advertising data are kept by Google under its own policies and retention rules, linked in [section 6](#6-when-the-app-connects-to-the-internet-and-third-parties).

---

## 11. Children

MotoRec is not directed at children and does not knowingly collect data from anyone. Apart from emails people choose to send us, we do not collect personal data at all.

---

## 12. Changes to this policy

We may update this policy as the app evolves (for example if a future version adds new features). The current version is always available at this page, and the "Effective date" above reflects the latest revision.

---

## 13. Contact

Questions about this policy: [support@undelalune.com](mailto:support@undelalune.com)
