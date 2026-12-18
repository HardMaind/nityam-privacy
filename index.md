---
title: Nityam Privacy Policy
---

# Nityam — Privacy Policy

_Last updated: 18 December 2026._

**Who we are.** Nityam ("the app") is operated by **Byte Brilliance Tech**, **2nd floor, Exxoniic Mall, 205, Ashram Rd, Jahangir Pura, Surat, Gujarat 395005**. Contact: **bytebrilliancetech@gmail.com**.

## What the app does with your data

| Data                                                                                                                                                                                                                                                                                                                                                  | Why                                                                                            | Where it goes                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Account** — email, name, password (hashed)                                                                                                                                                                                                                                                                                                          | Optional login so your settings sync between devices                                           | Our backend provider (Supabase). You can use Nityam without an account.                                                                                                                |
| **Settings & routines** — alarms, jap schedules, vrat reminders, theme, city, jap counts                                                                                                                                                                                                                                                              | To run reminders and (if signed in) sync them across your devices                              | Stored on your phone; copied to Supabase only if you sign in and leave Sync on.                                                                                                        |
| **Approximate location** (city level)                                                                                                                                                                                                                                                                                                                 | To calculate sunrise, sunset, tithi and Choghadiya for where you are                           | Used on your phone only. It is **not** sent to our servers. You can instead pick a city manually.                                                                                      |
| **Audio files you add**                                                                                                                                                                                                                                                                                                                               | To play your own jap                                                                           | Copied into the app's private storage. **Never uploaded.**                                                                                                                             |
| **Photos you choose for a wallpaper**                                                                                                                                                                                                                                                                                                                 | To build your wallpaper                                                                        | Used on your phone only. Never uploaded.                                                                                                                                               |
| **Anonymous usage statistics** — which screens you open and for how long, and which features you use (for example "a jap round was completed", "an alarm was created", "a wallpaper was set"), your chosen app language, whether you are signed in, your phone model, Android version, app version, and the approximate country your connection is in | To understand which parts of Nityam are useful and which are confusing, so we can improve them | **Google Analytics for Firebase** (Google LLC). Collected under an app-instance identifier that Google generates on your device. It is **not** linked to your name, email, or account. |
| **Crash reports** — technical details when the app crashes or hits an error: the error message and stack trace, device model, Android version, app version, and whether the app was in the foreground                                                                                                                                                 | To find and fix bugs                                                                           | **Firebase Crashlytics** (Google LLC). Not linked to your name, email or account, and no account content is included.                                                                  |

**What the usage statistics never include:** your name, email, password, typed text, mantra or alarm names, audio files, photos, contact details, or your exact or GPS location. Events carry only short codes and counts (for example the round size or a language code).

We do **not** sell your data, show ads, or track you across other apps. Google processes the usage statistics for us under its own terms: see [Google's privacy policy](https://policies.google.com/privacy) and [how Google uses data from apps that use its services](https://policies.google.com/technologies/partner-sites).

## Permissions and why we ask

- **Notifications** — reminders and alarms. **Exact alarms / full-screen alarms** — so alarms ring on the minute. **Run in background** — so jap plays with the screen off.
- **Approximate location** — optional, for your city's sunrise and sunset.
- **Set wallpaper** — to apply the wallpaper you choose.
- Choosing audio or photos uses Android's system picker, so Nityam does not get access to your other files.

## Your choices

- **Turn off usage statistics and crash reports:** Settings → Jap & audio → _Share usage & crash reports_. When it is off, nothing is sent to Google Analytics or Crashlytics. You can also reset or limit the identifier in your Android settings (Settings → Google → Ads → Delete advertising ID; Nityam shows no ads and does not use it for advertising).
- Use the app as a guest — nothing leaves your phone.
- **Delete account:** Settings → Account → Delete account removes your account and synced data permanently.
- Turn Sync off at any time (Settings → Account).
- Contact **bytebrilliancetech@gmail.com** for questions, a copy of your data, or to ask us to delete data.

## Children

Nityam is not directed at children under 13 and does not knowingly collect their data.

## Security

Passwords are handled by Supabase Auth (hashed). Data in transit uses HTTPS. Row-level security ensures each user can only read their own rows.

## Changes

We will update this page if our practices change and revise the date above.
