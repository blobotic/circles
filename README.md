# Circles

For the friends who disappear into the iMessage void. Pick how often you want to catch up, and Circles shows you whose check-in is due. Tap a name to open Messages, or hold it to edit their interval.

<img src="docs/dashboard.png" alt="Circles dashboard with fictional contacts grouped by when their check-ins are due" width="330">

### Get started

1. Download [Circles Native.scriptable](Circles%20Native.scriptable?raw=true) and open it in [Scriptable](https://scriptable.app/).
2. Choose **Search contacts**, pick someone, and set their interval.
3. Use **••• → Mark contacted today** for a manual check-in. For a Home Screen widget, add a Scriptable widget and select **Circles Native**.

### Sync with Messages

[Download Circles Sync.shortcut](https://github.com/blobotic/circles/raw/refs/heads/main/shortcuts/Circles%20Sync.shortcut). On iPhone, open the downloaded file in Files and tap **Add Shortcut**. Keep the names **Circles Sync** and **Circles Native** so the shortcut and script can find each other.

1. Track someone whose Messages conversation name matches their Circles entry.
2. Run **Circles Sync** once from Shortcuts and allow the requested access. Open Circles and check the matched count under **Sync now**. If either **Run saved script** action asks for a script, select **Circles Native**.
3. For daily reminders, check the included **9 AM** time trigger and choose **Run Immediately** if available. If your phone imports only the actions, create a daily **Time of Day** automation that runs **Circles Sync**.

Sync uses the latest activity in each matching conversation, including incoming replies. Only the lookup result and date are passed back to the app. Contact history stays on-device.
