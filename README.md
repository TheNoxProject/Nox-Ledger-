# Nox Ledger

A minimal, AMOLED-first debit and credit tracker for Android, by TheNoxProject. It reads transaction alerts from bank SMS, bank emails and payment-app notifications, and logs them on your phone. Developed by Priyam Rai.

## Features

- Automatic logging of debits, credits and completed refunds
- Duplicate alerts for the same payment are merged
- Manual add, edit and delete
- Daily, weekly, monthly, yearly, all-time and custom totals, with filters
- Personal parsing rules
- JSON export and import

## Privacy

**Your data is not sent anywhere.** The app does not request the Android internet permission, has no server, no account, no analytics and no ads.

The developer does not have time to read his own SMSs, let alone anyone else's.

- **Notification access:** Android grants access to all notifications. Nox Ledger keeps only those that appear to mention money, and skips common chat apps such as WhatsApp.
- **Alert text:** it is held in the app's private storage until the app processes it (at most 30 days), then removed. Your ledger stores the transaction details, not the message.
- **Backups:** Android cloud backup is turned off. A JSON export goes only where you choose to save it, and it contains your financial history, so keep it safe.

### Verify it yourself

- Source: unzip `nox-ledger-android.zip` and read `android/app/src/main/AndroidManifest.xml`. `INTERNET` is marked `tools:node="remove"`.
- Installed app: its permissions can be inspected with `aapt2 dump permissions <apk>`; `android.permission.INTERNET` should not be listed.

## Installation

Download the APK only from this repository's **Releases** page.

On some phones, including many in India, Google Play Protect blocks apps installed from a browser or file manager when they ask for notification access. You will see "App blocked to protect your device". Nox Ledger needs that access to read transaction alerts.

**Pausing Play Protect lowers your phone's protection. Do it only if you trust this app, and turn it back on right after installing.**

1. Open **Play Store → your profile icon → Play Protect → settings (gear)**.
2. Turn off app scanning.
3. Install the APK.
4. **Turn app scanning back on immediately.**

If you have a computer, you can instead keep Play Protect on and install with `adb install <apk>` (USB debugging required; turn it off afterwards).

Never turn off Play Protect because a caller or a message asks you to.

### Turn on automatic logging

1. In Nox Ledger, open **Settings → Automatic capture → Open notification access settings** and allow Nox Ledger.
2. If the switch is greyed out, open Android **Settings → Apps → Nox Ledger → ⋮ → Allow restricted settings**, then try again.

## Limitations

- No filter catches every alert format, and a fake message that looks like a bank's could be logged. Your bank statement is the final record.
- Alerts that show no amount are not logged.
- Alerts received while the app is closed appear when you next open it.
- Export a backup before uninstalling.
