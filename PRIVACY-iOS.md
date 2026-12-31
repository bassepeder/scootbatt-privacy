# Privacy policy for Scootbatt on iPhone and iPad

Last updated: 31 December 2026

Scootbatt is made by [bassepeder](https://github.com/bassepeder). This policy applies to the Scootbatt app for iPhone and iPad (`com.basse.scootbatt`). The one for Android is [here](PRIVACY.md).

Your rides, locations, films and scooter settings stay on your device, and in your own iCloud if you switch that on. Only if you join the ranking does the distance you ride each day go anywhere else. Scootbatt also uses Google's services for statistics and crash reports. This page says who gets what. There are no ads, and nobody follows you across other apps and websites.

## What stays on your device

- **Your scooter's data**: speed, battery, temperatures, serial numbers, settings and charging history.
- **Your rides**, with their route if you allow location. You can turn off GPS in the ride recording settings.
- **Where your scooter was last connected**, if you allow location. You can turn this off on the Anti-theft page.
- **Your home and the last places you searched for** in the range planner, so that you don't have to type them again. They are in no backup, and you can remove them there.
- **Your films and pictures.** They are saved in your photos. The app can add to them, but not look at them.
- **The key of a newer Xiaomi scooter, or of one with electronics by Tuya**, in the keychain of this device.

If your device makes backups to iCloud or your computer, they include the app's data. The keys of scooters and the codes of other vehicles only open on this device.

Apart from the details named below, none of this leaves your device unless you share or export it yourself.

## iCloud sync

With Scootbatt Pro you can have the same rides on all your devices. This is off until you switch it on. Your rides with their routes, battery history, charges, maintenance jobs, looks and a few settings are then kept in the private part of your own iCloud, encrypted. I can't see any of it, and neither can other riders. Where you parked, your favourites and the keys of scooters are never part of it.

"Delete from iCloud" on the page about it removes everything there at once. What is on your devices stays. Apple's [privacy policy](https://www.apple.com/legal/privacy/) applies to iCloud itself.

## What is sent to others

Everything is encrypted on the way.

- **Usage statistics** (Google Analytics for Firebase): which parts of the app are used, with details such as your scooter's model, how far and how long a saved ride was, and whether you bought Scootbatt Pro and what you paid for it. Also your device's model and language, a random number for this installation, and your rough area, which Google estimates from your IP address. Never your GPS location, your routes, your name or your scooter's serial number. The app doesn't use the advertising ID. You can turn this off under Settings → Privacy.
- **Crash reports** (Firebase Crashlytics): when something fails, a report with your device's model, the versions of iOS and the app, a random number for this installation, your scooter's model and firmware, and the last message from the scooter. That message can contain a serial number. I use the reports to fix the fault.
- **Maps** (Apple): when you look at a map or search for a place in the range planner, Apple gets which part of the map to send and what you search for, as in Apple's own Maps app.
- **Xiaomi**: only if you set up a newer Xiaomi scooter with your Xiaomi account. You sign in on Xiaomi's own page, and the app uses that sign-in once to get your scooter's key from Xiaomi's servers. The app never sees your password.
- **Tuya**: only if you set up a scooter with electronics by Tuya. You make a free developer project on Tuya's own site and type its access into the app, which uses it once to get your scooter's key and the list of what it can tell from Tuya's servers. The app doesn't keep the access.
- **Reports about a scooter Scootbatt doesn't know yet** (GitHub): only if you choose to help add yours. The app puts together what your scooter offers and says over Bluetooth, its Bluetooth name without the number at the end, the versions of the app and iOS, and what you type in. It takes out anything that looks like an address or a serial number, and shows you all of it. The app sends nothing by itself: you post the report on GitHub with your own account, where everybody can read it. You can edit it there, and ask me to delete it.
- **Bugs and ideas** (GitHub): only if you choose to report a bug or suggest something. The app puts together what you type in, the version of the app and, unless you leave them out, your device's model, its version of iOS and language, and your scooter's model. For a bug also where in the app it was and how often. It takes out Bluetooth addresses, email addresses and anything that looks like a serial number, and shows you all of it. What you type stays on your device until you tap the button for GitHub. That opens GitHub's page with the report filled in, and you post it there with your own account, where everybody can read it. You can edit it there, and ask me to delete it.
- **The ranking** (Supabase, which keeps the data in the EU for me): only if you join it. See below.
- **Purchases** (Apple): Apple handles the payment. I never see your payment details.

Their own privacy policies: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/), [Xiaomi](https://privacy.mi.com/all/en_US/), [Tuya](https://www.tuya.com/privacy), [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## The ranking

You can compare how far you ride with others. Until you join, nothing is sent. Joining makes an account without an email or a password, with:

- the nickname, country and colour you choose, your scooter's model, and whether you use Android or an iPhone,
- the distance you ride each day,
- the groups you are in, and which nicknames you have reported.

Other riders see your nickname, country, colour, scooter model, distance, and Android or iPhone. Nobody sees which nicknames you report but me. Never sent: where, when or how fast you ride.

When you leave the ranking in the app, your account and everything above is deleted right away. Leave it before you delete the app, since the account belongs to this device. Distances older than 400 days are deleted by themselves, and so are accounts that never had a distance after 60 days.

## Permissions

- **Bluetooth**: to find and talk to your scooter.
- **Location**: to draw your rides on a map, to remember where you left your scooter, to plan a trip from where you are, and to measure the speed of scooters that don't tell it. While a scooter is connected, this goes on when the app is in the background or the screen is off, and iOS shows it.
- **Camera and microphone**: only while you film a ride.
- **Photos**: only to add your films and pictures.
- **Notifications**: for alerts and reminders.

You can refuse any of them. Only the parts that need it won't work then.

## Deleting your data

Delete single rides in the ride history, or everything by deleting the app. If you use iCloud sync, delete what is there on its page before that. The keys of scooters stay in the keychain until you remove them in the app or erase the device.

Usage statistics are deleted by themselves, at the latest 14 months after you last used the app, and crash reports after 90 days. They don't carry your name, so I usually can't tell which ones are yours.

You have the right to ask what is stored about you, to have it corrected or deleted, and to complain to your country's data protection authority.

## Children

Scootbatt is not made for children.

## Changes

If this policy changes, the new version is published here with a new date. The [history](https://github.com/bassepeder/scootbatt-privacy/commits/main/PRIVACY-iOS.md) shows every change.

## Contact

Questions? [Open an issue](https://github.com/bassepeder/scootbatt-privacy/issues). Everybody can read issues, so leave out anything private.
