# Wanbo T2 Max New setup

ADB findings, reversible package cleanup, and a launcher comparison on the HiSilicon Wanbo T2 Max New running `WB_C400AFH081G` from January 5, 2025.

**Simple TV Launcher was the lightest of the three launchers tested on this unit.** With three app tiles, it used **12.3 MiB PSS** and had a **0.53 s** median cold launch.

![Simple TV Launcher on the tested Wanbo, with YouTube, Netflix, and the stock Wanbo home pinned](screenshots/simple-tv-launcher.png)

## Tested device

| Item | Value |
| --- | --- |
| Model | Wanbo T2 Max New |
| Firmware | `WB_C400AFH081G` |
| Build | `eng.eng_00.20250105.165909`, January 5, 2025 |
| Platform | HiSilicon Hi3751V350 |
| Android | 9, API 28, 32-bit ARM userspace |
| Memory and display | 1 GB RAM class, 1920 × 1080 |

Use the firmware and platform together to identify the device. For the MediaTek MT5862 variant, see the [Wanbo T2 Android 9 notes in CleanYourTV](https://github.com/Gathin23/cleanyourtv/blob/main/docs/devices/wanbo-t2-android9.md).

## What happened with ADB

1. The developer options screen was accessible through Everything Launcher. USB debugging was enabled. The network ADB port stayed closed after toggling USB debugging, trying the receiver app's ADB switch, and selecting Charging or MTP in Developer options.
2. A temporary change to the running vendor USB profile started the built-in ADB daemon and made it reachable over the local network. The persistent USB configuration stayed at its original MTP setting.
3. This build's daemon initially ran with root privileges. We used the standard `adb unroot` command, reconnected, and verified shell UID `2000` before running diagnostics or package commands.
4. After the session, we restored MTP, stopped the temporary daemon, and confirmed the network listener had closed.

This is a record of the session. The firmware exposed a privileged network debugging service during activation, so the reproducible steps below begin with an already authorized ADB connection. Follow the [Android ADB documentation](https://developer.android.com/tools/adb) for supported connection methods. Cable ADB was unverified on this unit.

## Package changes

| Package | Result |
| --- | --- |
| `com.memoryclean.chijimlee` | Disabled for user 0. Disabling the package alone left its active background cleaner running. Stopping that service separately and then disabling the package left no active service in the follow-up check. The persistent process was still present. |
| `com.dangbei.bootadmanager` | Disabled for user 0. The installed APK contains the boot-ad downloader and provider. The package manager confirmed `disabled-user`. The process was still present, and ad behavior on a subsequent boot was unverified. |
| `com.wbd.stream` and `in.startv.hotstar.dplus.tv` | HBO Max and Disney+ were removed as user-installed apps. Free space on `/data` increased by about 195 MiB after removal. |

The stock Wanbo home is available through the **Smart TV WanBo** shortcut. The session kept the TV input, remote, autofocus, keystone, casting, and firmware-update packages enabled.

### Reproduce the reversible package changes

With an owner-authorized ADB connection, check the shell identity. The expected UID is `2000`. Use `adb -s SERIAL` if more than one device is connected.

```sh
adb shell id -u
adb shell dumpsys package com.memoryclean.chijimlee
adb shell dumpsys package com.dangbei.bootadmanager
```

Save each package's original `User 0` enabled state before changing it. Both packages on this unit started at `enabled=0` (default). Apply changes individually so each can be verified.

```sh
adb shell am stopservice --user 0 -n com.memoryclean.chijimlee/.service.BackgroundKillService
adb shell pm disable-user --user 0 com.memoryclean.chijimlee
adb shell dumpsys activity services com.memoryclean.chijimlee

adb shell pm disable-user --user 0 com.dangbei.bootadmanager
adb shell pm list packages -d --user 0
```

To undo these changes on this unit, restore the original default states. If you also want the MemoryClean service running immediately, start it after restoring its package.

```sh
adb shell pm default-state --user 0 com.memoryclean.chijimlee
adb shell pm default-state --user 0 com.dangbei.bootadmanager
adb shell am startservice --user 0 -n com.memoryclean.chijimlee/.service.BackgroundKillService
```

In the short MemoryClean comparison, median available RAM was **553.0 MiB before** and **541.6 MiB after**. Median Everything Launcher cold launch was **1.32 s before** and **1.42 s after**. The intended benefit is fewer forced app closures in the background. That benefit was unmeasured.

## Launcher comparison

| Launcher | Cold launch, median of three | Process PSS | Home screen |
| --- | ---: | ---: | --- |
| [Simple TV Launcher](https://github.com/alescdb/LauncherTV) | **0.53 s** | **12.3 MiB** | Manually pinned tiles. Tested with YouTube, Netflix, and Smart TV WanBo. |
| [Lite TV Launcher](https://github.com/anujmv/lite-tv-launcher) | 0.90 s | 14.7 MiB | A populated grid of TV apps, with options to move or hide tiles. |
| [QuietDeck TV](https://github.com/junaid-devv/quietdeck-tv-launcher) | 0.59 s | 30.3 MiB | A favourites row, a full app grid, and selectable backgrounds. |

The numbers come from this projector. PSS is a single foreground process reading after the launches. The apps rendered different sets of tiles, so treat the figures as a practical comparison for the layouts shown here.

Press **Home** on the remote, select a launcher, and choose **Just once** to try it. In Simple TV Launcher, select a **+** tile to pin an app. Pin **Smart TV WanBo** for access to the stock interface. Use the projector's source selector for HDMI. QuietDeck's Inputs shortcut relies on a standard Android TV activity that this build did not expose.

<details>
<summary>Lite TV Launcher and QuietDeck screenshots from the same projector</summary>

![Lite TV Launcher app grid on the tested Wanbo](screenshots/lite-tv-launcher.png)

![QuietDeck TV favourites row on the tested Wanbo](screenshots/quietdeck-tv.png)

</details>
