# Privacy Policy for Alarm

**Effective Date:** December 31, 2026  
**App Name:** Alarm  
**Package Name:** `com.alarm.bratto`  
**Developer:** Bratto  
**Contact Email:** `diputheengineer@gmail.com`

---

## 1. Overview
**Alarm** ("the App") is an offline-first Android utility application providing alarm, clock, timer, stopwatch, and local private storage features. Your privacy is important to us. **We do not collect, store, sell, or share any personal data on external servers.**

---

## 2. Data Collection and Storage
- **No Personal Data Collected:** The App does not require account registration, login, or internet connectivity to function, and it does not collect your name, email address, phone number, location, or analytics.
- **100% Local On-Device Storage:**
  - Alarms and preferences are stored locally on your device.
  - Private notes are stored locally on your device in an internal SQLite database.
  - Imported photos and videos are encrypted locally on your device using AES-256 encryption and stored in the App's private directory. Encryption keys and hashed PINs are stored using Android's secure storage (Android Keystore).
- **No Cloud Backup or Third-Party Sharing:** None of your alarms, notes, photos, videos, or PINs are ever uploaded to our servers or shared with third parties.

---

## 3. Permissions We Request and Why
The App requests only the permissions required for its core features:

1. **Alarms & Notifications (`SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`, `POST_NOTIFICATIONS`, `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `VIBRATE`, `USE_FULL_SCREEN_INTENT`)**
   - Used strictly to schedule and ring alarms accurately at the times you set, even when your device is locked, restarted, or the app is closed.
2. **Photos & Videos (`READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_EXTERNAL_STORAGE`)**
   - Used only when you choose to select photos or videos from your gallery to store locally inside the App's private space, or to restore them back to your device.
3. **Biometric Authentication (`USE_BIOMETRIC`, `USE_FINGERPRINT`)**
   - Optional permission used only if you enable fingerprint unlock. Biometric verification is handled entirely by the Android operating system; the App never accesses or stores your biometric data.

---

## 4. Data Deletion & User Control
Since all data is stored locally on your device:
- You can delete any alarm, note, photo, or video directly inside the App at any time.
- Uninstalling the App or clearing its app data in Android Settings permanently removes all locally stored alarms, notes, and encrypted files.

---

## 5. Children's Privacy
The App does not knowingly collect any personal information from anyone, including children under the age of 13.

---

## 6. Changes to This Privacy Policy
We may update this Privacy Policy from time to time. Any changes will be reflected on this page with an updated effective date.

---

## 7. Contact Us
If you have any questions about this Privacy Policy, please contact us at:  
**Email:** `diputheengineer@gmail.com`
