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

## ADB from a fresh setup

1. On the computer, install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools).
2. On the projector, use Everything Launcher to open the full Android **Settings** screen. On the test unit, **Common Settings → Device Preferences → Developer options** exposed **USB debugging**. If Developer options is hidden, start with [Android's Developer options instructions](https://developer.android.com/studio/debug/dev-options#enable).
3. Use a data cable only if the projector has a documented USB device or OTG port for connecting it to a computer. Run `adb devices -l`. A supported, authorized connection should appear as `device`. If it appears as `unauthorized`, approve your computer's debugging key on the projector.
4. Once connected, run `adb shell id -u` and confirm UID `2000` before applying the package changes.

**On this unit, USB debugging was on and cable ADB remained unverified.** Toggling USB debugging, trying a third-party network-debug switch, and selecting Charging or MTP all left the network ADB port closed. The paired wireless-debugging flow in the [Android documentation](https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi) requires a newer Android TV version.

### What worked in the test session

A temporary change to the running vendor USB profile started the built-in ADB daemon over the LAN. The persistent USB configuration stayed at MTP. The daemon initially ran with root privileges. We used `adb unroot`, reconnected, and verified UID `2000` before diagnostics or package changes. This test established that the daemon works on the build. A supported, authenticated way to activate it from scratch on this revision remains unverified.

### Closing the test session and restoring USB

1. Restore the USB configuration captured before testing. On this unit that was **MTP**.
2. Shut down the temporary debugging session on the projector. MTP alone sometimes left the daemon running. In that case, we stopped it from the already open, owner-controlled ADB session with `adb shell setprop ctl.stop adbd`. This ended the ADB connection. If you enabled a separate remote shell app for the session, turn off its server in the app.
3. Clear any saved host connection and verify the projector's debug port is closed from the computer that was connected. Replace `PROJECTOR_LOCAL_IP` with the address of your own projector. On the test unit, the device remained reachable and the port returned `Connection refused`.

```sh
projector_ip='PROJECTOR_LOCAL_IP'
adb disconnect "${projector_ip}:5555"
nc -vz "$projector_ip" 5555
```

The package rollback is separate from closing ADB. Run the package restore commands below before closing the session if you want to undo the debloat.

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
