# Privacy Policy — Musafir (মুসাফির)

**Effective Date:** November 30, 2026  
**Application Name:** Musafir (মুসাফির — দ্বীনের সাথী)  
**Package Name:** `com.musafirdeenersathi.app`  
**Developer Contact:** [musafirdeenersathi@gmail.com](mailto:musafirdeenersathi@gmail.com)  
**Application Home Page:** https://github.com/MusafirDeenerSathi/musafir-data

---

## 1. Local Data Storage (ডিভাইসে স্থানীয় তথ্য সংরক্ষণ)
Musafir stores your selected district/upazila, prayer calculation method, Asr juristic setting, Hijri adjustment, Adhan/Jamaat alarm preferences, theme, font sizes, saved bookmarks, reminder schedules, tasbih counters, and custom added mosques locally on your Android device using Android `SharedPreferences`. This data remains on your device unless you explicitly choose to connect optional Google Drive Cloud Backup.

## 2. Optional Location Permission (অবস্থান তথ্য)
If you grant Location permission (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`), it is used solely on your device to calculate local prayer times, display Qibla compass direction, and locate nearby mosques. Musafir does not track or sell your personal location history.

## 3. Optional Google Sign-In & Google Drive App Data Folder Backup
You may optionally sign in with your Google Account to back up and restore your Musafir app settings across devices. When you choose to enable Google Cloud Backup, Musafir requests:
- **`openid`, `email`, `profile`:** Used only to display your signed-in Google account name and email inside Musafir's Cloud Backup screen.
- **`https://www.googleapis.com/auth/drive.appdata`:** Grants Musafir access **strictly to its own hidden App Data Folder (`appDataFolder`)** inside your personal Google Drive to upload, restore, and delete only its own backup file (`musafir_cloud_backup_v1.json`).

Musafir **cannot** view, read, modify, or delete any other files, documents, folders, or photos in your Google Drive, and **never transmits, stores, or sells your Google user data or backup file on any external developer server or third-party service**.

> **বাংলা সারাংশ:** আপনি ঐচ্ছিকভাবে জিমেইল লগইন করলে আপনার নামাজের সময়, অ্যালার্ম, বুকমার্ক, তাসবীহ ও অ্যাপ সেটিংস সরাসরি আপনার নিজের Google Drive-এর গোপন অ্যাপ ফোল্ডারে (`appDataFolder`) সংরক্ষিত থাকে। মুসাফির আপনার ড্রাইভের অন্য কোনো ফাইল বা ছবি দেখতে পায় না এবং কোনো ডেভেলপার সার্ভারে আপনার তথ্য জমা রাখে না।

## 4. Google API Services User Data Policy (Limited Use Compliance)
Musafir's use and transfer of information received from Google APIs adheres strictly to the [Google API Services User Data Policy](https://developers.google.com/terms/api-data-user-data-policy), including the Limited Use requirements. Google user data is used exclusively to provide user-facing backup and restore functionality and is never used for advertising, profiling, or third-party sharing.

## 5. Data Deletion & Revoking Access (ডেটা মুছে ফেলা ও এক্সেস বাতিল)
- Inside Musafir, open **Settings → ক্লাউড ব্যাকআপ ও সিঙ্ক (Google) → ক্লাউড ব্যাকআপ মুছুন** to permanently delete your backup file from your Google Drive `appDataFolder`, or sign out anytime.
- You may also revoke Musafir's access at any time from your Google Account permissions page: https://myaccount.google.com/permissions.

## 6. Contact Us
If you have any questions regarding this Privacy Policy or your data, contact: **[musafirdeenersathi@gmail.com](mailto:musafirdeenersathi@gmail.com)**