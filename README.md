<div align="center">

<img src="images/desktop-intro-1.png" alt="GridCast shows many phone screens in one window" width="820">

# GridCast

**See every Android phone on your desk in one window: live, side by side, and without developer mode.**

[Download the newest version](https://github.com/engineer-amjid/gridcast-releases/releases/latest) ·
[Phone app (APK)](https://github.com/engineer-amjid/gridcast-releases/releases/latest/download/GridCast.apk)

Windows · Mac · Android

</div>

---

## Why GridCast?

If you test apps, give demos, teach a class or support a team, you know the
problem: several phones on the desk, and everyone leaning in to see one small
screen at a time.

GridCast puts all of them on your computer at once. Each phone appears as a
live tile in one window, as sharp as your connection allows. Watch them
together, focus on one, present them full screen, record them, or take a
screenshot. You don't need developer mode or a technical setup.

GridCast **only shows** the phones. It cannot tap, type or control anything on
them, so people can lend you their phone without worry.

<p align="center">
  <img src="images/desktop-window.png" alt="The GridCast window, ready to connect a phone" width="820">
</p>

## What you can do

- **Many phones at once.** Every phone gets its own live tile, and the grid
  rearranges itself as phones come and go.
- **Wi-Fi or USB cable.** Cast over the same Wi-Fi as the computer, or plug the
  phone in for the least delay. If a phone is reachable both ways, you choose.
- **Focus and present.** Open one phone large, or show all of them full screen
  with their names, for a meeting or a class.
- **Record.** Record one phone, or several together in one video, with the
  phone's sound and a microphone. Pause and resume whenever you like.
- **Screenshots.** Save or copy the screen of any phone in one click.
- **Blur private areas.** Draw over a part of a phone's screen, and recordings
  hide it. To hide notifications, draw over the top.
- **Names you recognize.** Rename each phone, for example "Test phone 2" or
  "Sara's Samsung".
- **Updates by themselves.** The apps tell you when a new version is out.

## How it works

GridCast has two parts: the **desktop app** on your Windows PC or Mac, and the
**GridCast app** on each Android phone. The phone app sends its screen to the
computer, and the desktop app shows it.

### 1. Install the app on each phone

Scan this QR code with the phone's camera. It always downloads the newest
phone app. The desktop app shows the same code in its intro.

<p align="center">
  <img src="images/desktop-intro-2.png" alt="The QR code that downloads the phone app" width="720">
</p>

Open the downloaded file to install it. Android asks once whether your browser
or file app may install apps: allow it, then go back and install. No developer
mode and no USB debugging are needed.

### 2. Cast from the computer

Open GridCast on the computer and the GridCast app on the phone, both on the
same Wi-Fi, or connect the phone with a USB cable. The phone appears in the
side menu of the desktop app: choose **Cast**.

The first time, the computer shows a code. Type it on the phone, and the two
are paired. After that, casting takes one click.

<p align="center">
  <img src="images/desktop-intro-3.png" alt="Casting from the side menu" width="720">
</p>

<p align="center">
  <img src="images/phone-welcome.png" alt="The phone app's welcome screen" width="230">
  &nbsp;&nbsp;
  <img src="images/phone-casting.png" alt="The phone while it casts" width="230">
  &nbsp;&nbsp;
  <img src="images/phone-recorded.png" alt="The phone shows when it is being recorded" width="230">
</p>

### 3. Record and keep it private

The phone always shows that it is casting, and tells its user when the
computer records it. They can pause or stop at any time.

<p align="center">
  <img src="images/desktop-intro-4.png" alt="Recording with a blurred area" width="720">
</p>

## Download and install

Open the [newest release](https://github.com/engineer-amjid/gridcast-releases/releases/latest)
and download the file for your device.

| Device | File | Needs |
| --- | --- | --- |
| Android phone | `GridCast-android-<version>.apk`, or [GridCast.apk](https://github.com/engineer-amjid/gridcast-releases/releases/latest/download/GridCast.apk) | Android 8 or later. Recording the phone's sound needs Android 10. |
| Windows | `GridCast-Setup-<version>.exe` | Windows 10 (1809) or later, 64-bit |
| Mac | `GridCast-<version>-mac.zip` | macOS 10.15 or later, Apple Silicon or Intel |

### Android

Download the APK on the phone and open it. If Android asks, allow your browser
or file app to install apps. Google Play Protect may scan the app first; that
is normal.

### Windows

Run the installer. Windows may say "Windows protected your PC", because the
installer is not signed yet: choose **More info**, then **Run anyway**.

### Mac

Unzip the file and move **GridCast** to **Applications**. The Mac version is
not signed by Apple yet, so the first time you open it, macOS says it cannot
check it for malware:

1. Choose **Done**.
2. Open **System Settings → Privacy & Security**.
3. Scroll down and choose **Open Anyway** next to GridCast.

Do this again after each update. If macOS asks whether GridCast may find
devices on your local network, allow it: that is how it finds your phones.

## Privacy and security

- **View only.** GridCast cannot control a phone.
- **Your network only.** The picture goes straight from the phone to your
  computer, encrypted. It never goes over the internet, and no account is
  needed.
- **You stay in charge.** A computer has to be paired with a code typed on the
  phone. The phone shows when it is casting and when it is being recorded, and
  its user can pause or stop at any time.
- **Safe updates.** Every update is signed. The apps check that signature and
  install nothing else.

## Updates

Installed apps look here for new versions by themselves, and tell you when one
is out:

- **Android** downloads the update and asks you to install it.
- **Windows** downloads and installs the update, then opens GridCast again.
- **Mac** opens this page, where you download the new version.

You can also check at any time: **Check for updates** is at the bottom of the
desktop app's side menu, and under **About** in the phone app's settings.

## Questions

**The phone does not appear in the side menu.**
Make sure the GridCast app is open on the phone, and that the phone and the
computer are on the same Wi-Fi. Some guest and office networks keep devices
apart; a USB cable works there.

**The picture is blurry or delayed.**
Choose a lower **Quality** at the top of the window, move closer to the router,
or use a USB cable.

**Can I use it without the phone app?**
Yes, if you know Android's developer mode: with USB debugging or wireless
debugging switched on, GridCast connects without the app. You find it under
**Advanced** in the desktop app.

**What are `latest.json` and `GridCast.apk` in each release?**
`latest.json` tells the installed apps what is new, and is signed so that they
can trust it. `GridCast.apk` is the same file as
`GridCast-android-<version>.apk`, under a name that never changes, so that
the QR code above always downloads the newest phone app.
