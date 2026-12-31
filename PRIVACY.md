# Privacy policy for Scootbatt

Last updated: 31 December 2026

Scootbatt is made by [bassepeder](https://github.com/bassepeder). This policy applies to the Scootbatt app for Android (`com.basse.scootbatt`). The one for iPhone and iPad is [here](PRIVACY-iOS.md).

Your rides, locations, films and scooter settings stay on your phone. The one exception is the ranking: if you join it, a nickname and how far you ride each day are kept on a server, so that others can see them. Scootbatt also uses Google's services for statistics, crash reports and ads. This page says who gets what.

## What stays on your phone

- **Your scooter's data**: speed, battery, temperatures, serial numbers, settings and charging history.
- **Your rides**, with their route if you allow location. You can turn off GPS in the ride recording settings.
- **Where your scooter was last connected**, if you allow location. You can turn this off on the Anti-theft page.
- **Your films.** They are saved in your phone's gallery.
- **The key of a newer Xiaomi scooter, or of one with electronics by Tuya**, encrypted.

If your phone makes backups to your Google account, Android includes the app's data in them. The keys of scooters and the codes of other vehicles are left out.

Apart from the details named below, none of this leaves your phone unless you share or export it yourself.

## What is sent to others

Everything is encrypted on the way.

- **Usage statistics** (Google Analytics for Firebase): which parts of the app are used, with details such as your scooter's model, how far and how long a saved ride was, and whether you bought Scootbatt Pro. Also your phone's model and language, a random number for this installation, and your rough area, which Google estimates from your IP address. Never your GPS location, your routes, your name or your scooter's serial number. You can turn this off under Settings → Data and privacy.
- **Crash reports** (Firebase Crashlytics): when something fails, a report with your phone's model, the versions of Android and the app, a random number for this installation, your scooter's model, firmware and Bluetooth name, and the last message from the scooter. That message can contain a serial number. I use the reports to fix the fault.
- **Ads** (Google AdMob): Google uses your advertising ID and other device IDs, your IP address and the rough area it points to, how you interact with the app and its ads, and how the app performs. It uses them to choose and measure ads and to prevent fraud. Where the law requires it, you are asked first, and you can change your answer under Settings → Data and privacy → Privacy choices. There are no ads with Scootbatt Pro.
- **Maps** (OpenStreetMap): when you look at a map, its servers get your IP address and which part of the map to send.
- **Xiaomi**: only if you set up a newer Xiaomi scooter with your Xiaomi account. You sign in on Xiaomi's own page, and the app uses that sign-in once to get your scooter's key from Xiaomi's servers. The app never sees your password.
- **Tuya**: only if you set up a scooter with electronics by Tuya. You make a free developer project on Tuya's own site and type its access into the app, which uses it once to get your scooter's key and the list of what it can tell from Tuya's servers. The app doesn't keep the access.
- **Reports about a scooter Scootbatt doesn't know yet** (GitHub): only if you choose to help add yours. The app puts together what your scooter offers and says over Bluetooth, its Bluetooth name without the number at the end, the versions of the app and Android, and what you type in. It takes out the Bluetooth address and anything that looks like a serial number, and shows you all of it. The app sends nothing by itself: you post the report on GitHub with your own account, where everybody can read it. You can edit it there, and ask me to delete it.
- **Bugs and ideas** (GitHub): only if you choose to report a bug or suggest something. The app puts together what you type in, the version of the app and, unless you leave them out, your phone's model, its version of Android and language, and your scooter's model. For a bug also where in the app it was and how often. It takes out Bluetooth addresses, email addresses and anything that looks like a serial number, and shows you all of it. The app sends nothing by itself: it opens GitHub's page with the report filled in, and you post it there with your own account, where everybody can read it. You can edit it there, and ask me to delete it.
- **Purchases** (Google Play): Google handles the payment. I never see your payment details.

Their own privacy policies: [Google](https://policies.google.com/privacy), [OpenStreetMap](https://osmfoundation.org/wiki/Privacy_Policy), [Supabase](https://supabase.com/privacy), [Xiaomi](https://privacy.mi.com/all/en_US/), [Tuya](https://www.tuya.com/privacy), [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## The ranking

Only if you join it. Without that, nothing below is sent.

- **What others see**: the nickname you choose, your country, a colour, your scooter's model, whether you use Android or an iPhone, and how far you rode in the week, month or year. Every rider in the ranking can see it, and so can the members of the groups you join.
- **What is stored**: the same, with your distance for each day, the groups you are in, which nicknames you have reported, and when each of these was added or last changed. Also a random number for your account. There is no email, no password and no real name.
- **What is never sent**: where, when on the day or how fast you ride.
- **When it is sent**: when you join, after each ride, and when you open the ranking. Only the distance of the last eight days.
- **Where it is**: on servers in Frankfurt, Germany, which [Supabase](https://supabase.com/privacy) runs for me. Like any server, they see your IP address when the app connects.
- **Nicknames**: insulting ones are refused or hidden. You can report one by tapping it.

To delete all of it, open the ranking and choose **Leave the ranking** in the menu at the top. Your account and everything that belongs to it are deleted right away. Do this before you uninstall the app, since uninstalling alone doesn't delete it. If you have already uninstalled it, write to me with your nickname, country and scooter model. Accounts that never had a ride are deleted after 60 days, and distances after 400 days.

## Permissions

- **Nearby devices (Bluetooth)**: to find and talk to your scooter. On Android 11 and older, Android asks for location for this.
- **Location**: to draw your rides on a map, to remember where you left your scooter, to plan a trip from where you are, and to measure the speed of scooters that don't tell it. While a scooter is connected, this goes on when the app is in the background or the screen is off, and a notification shows it.
- **Camera and microphone**: only while you film a ride.
- **Display over other apps**: only for the floating speedometer.
- **Notifications**: for the live values, alerts and reminders.

You can refuse any of them. Only the parts that need it won't work then.

## Deleting your data

Delete single rides in the ride history, or everything on your phone by uninstalling the app. If you are in the ranking, leave it first: that deletes what is on the server.

Usage statistics are deleted by themselves, at the latest 14 months after you last used the app, and crash reports after 90 days. They don't carry your name, so I usually can't tell which ones are yours. You can delete your advertising ID in Android's settings.

You have the right to ask what is stored about you, to have it corrected or deleted, and to complain to your country's data protection authority.

## Children

Scootbatt is not made for children.

## Changes

If this policy changes, the new version is published here with a new date. The [history](https://github.com/bassepeder/scootbatt-privacy/commits/main/PRIVACY.md) shows every change.

## Contact

Questions? Use the contact address on the app's [Google Play page](https://play.google.com/store/apps/details?id=com.basse.scootbatt), or [open an issue](https://github.com/bassepeder/scootbatt-privacy/issues). Everybody can read issues, so leave out anything private.
