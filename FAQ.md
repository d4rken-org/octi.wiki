# FAQ

## What does Octi do?

Octi monitors and syncs information across your Android devices — battery levels, Wi-Fi status, installed apps, clipboard text. Install it on each device, choose a sync method, and get an overview of all your devices in one place.

It's designed for people who use multiple Android devices and want a unified dashboard without switching between them.

## How do I connect/link my devices?

Devices don't connect directly to each other — they sync through a shared backend. You have two options:

* **Google Drive**: Just use the same Google account with Octi on each device. No extra setup needed.
* **K-Server**: Create an account on one device, then go to your sync settings and use "Link new device" to generate a QR code or text block for the second device.

See the [Syncs](Syncs) page for full details.

## How do I remove an old device?

Go to your sync settings, tap "View devices," then select the device you want to remove and delete it.

This works even if the device was factory reset or is no longer accessible.

## Why don't battery notifications work? Why does sync only happen when I open the app?

Octi relies on background services to sync data and trigger notifications. Many Android manufacturers (Samsung, Huawei, Xiaomi, etc.) aggressively kill background apps to save battery.

To fix this:

1. Open your device's battery settings and disable battery optimization for Octi.
2. Exclude Octi from any "sleeping apps" or "deep sleeping apps" lists.
3. Check [dontkillmyapp.com](https://dontkillmyapp.com) for device-specific instructions — each manufacturer handles this differently.

## The widget doesn't show anything or doesn't update

The widget depends on background sync working correctly. If the widget is blank or stale:

1. Follow the battery optimization steps from the previous answer.
2. Try removing and re-adding the widget.

## Why does the clipboard module show "Empty"?

Starting with Android 13, apps can no longer read clipboard content set by other apps. This is an Android platform restriction.

Octi's clipboard module works by manually copying text into Octi's clipboard field, which then syncs that text to your other devices. It cannot automatically capture clipboard contents on Android 13+.

## Can Octi sync or mirror notifications between devices?

No. Octi syncs device status information (battery, apps, clipboard, Wi-Fi), not notifications.

For notification mirroring, consider alternatives like [KDE Connect](https://kdeconnect.kde.org/), [Join](https://joaoapps.com/join/), or [Pushbullet](https://www.pushbullet.com/).

## Does Octi support smartwatches, WearOS, or Bluetooth device batteries?

Not currently. Octi monitors Android phones and tablets. Smartwatch/WearOS and Bluetooth device battery monitoring (headphones, etc.) are not yet supported.

## Is there a Windows, PC, or desktop version?

Octi is currently Android-only. A multi-platform version is being considered but is not a near-term priority.

## Is Octi free? What does the upgrade include?

Core features are free and the app is open source ([GPL v3](https://github.com/d4rken-org/octi)). There is an optional upgrade available through Google Play that unlocks additional features. Pricing is set per-region by Google Play. You can also build from source for free.

## Can someone use Octi to spy on or track my phone?

No. Octi requires explicit setup on each device — it cannot be silently installed or activated remotely. All devices in a group must share the same sync account and credentials. If you didn't set it up yourself, simply uninstall it.

Octi does not share your location or personal data with third parties. It only syncs device status information between your own devices.

## Can I manage or control apps on my other devices through Octi?

No. Octi is a monitoring tool. It shows what apps are installed on your other devices but cannot install, uninstall, or control them remotely.

## Can I self-host the sync server?

Yes. The K-Server is open source and you can host your own instance. See the [K-Server repository](https://github.com/d4rken/octi-sync-server-kotlin) for setup instructions.

NextCloud is not directly supported as a sync backend.

## How do I get support or report a bug?

* Email: support@darken.eu
* Discord: [discord.gg/s7V4C6zuVy](https://discord.gg/s7V4C6zuVy)
* GitHub Issues: [github.com/d4rken-org/octi/issues](https://github.com/d4rken-org/octi/issues)
