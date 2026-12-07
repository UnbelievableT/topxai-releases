# Installing TopxAI Desktop 1.67.9 on macOS

Release: `v1.67.9-macos.20261207`. Download the DMG from `https://dl.topxai.xyz/desktop/updates/darwin/arm64/TopxAI-1.67.9-macOS-arm64.dmg` or from https://topxai.xyz. The release on [TopxAI Releases](https://github.com/UnbelievableT/topxai-releases/releases) carries the notes and these guides only, not the installer.

1.57.0 to 1.67.7 update themselves to 1.67.9 ("Upgrading from 1.67.4 to 1.67.7", "Upgrading from 1.67.3" and "Upgrading from 1.57.0 to 1.67.2" below); everyone else installs it from the DMG as described here. There was no 1.67.8 for macOS: 1.67.9 includes it. Coming from 1.56.0 or earlier, whose app had another macOS identifier, you also sign in once more and grant the system permissions again. "Upgrading from 1.56.0" below lists each step.

## Requirements

- Apple Silicon (arm64) with macOS 15.0 or later. This package does not run on Intel Macs or Windows.
- The DMG is about 779 MB and the installed app about 1.4 GB. The tool runtime (Python, Node.js, LibreOffice, Blender, Chromium and others) is not inside the app: TopxAI downloads it from `dl.topxai.xyz`, about 1,270 MB, and unpacks it to about 3.2 GB in `~/.local/share/topxai-desktop/runtimes/`; the download is deleted once it is unpacked. Keep room for both on the startup disk. A download cut off by quitting or by losing the network continues where it stopped.
- 1.67.9 brings tool runtime 2026.12.06.1: Python 3.15.2, Node 24.22.3, LibreOffice 26.8.3 and Blender 5.3.0, the same as 2026.11.28.1. Only the browser tool's web reader changed: it now reads JSON, CSV and XML answers. Every Mac downloads it once after installing or updating, also a Mac on 1.67.3 to 1.67.7 that already has 2026.11.28.1.
  - On a Mac that has an earlier runtime, chats and their tools keep using it while the new one downloads. The new one is used from the first start of TopxAI after its download is complete, and the earlier one is deleted then. Until that start, the earlier runtime and the new one are both on the disk.
  - On a Mac with no runtime yet, chats work meanwhile, but documents, browser tasks, computer control and 3D work start once the tools are installed, and Skills shows how far the download is.
- Reading the text in pictures, for models that cannot see them, downloads about 173 MB of models the first time it is needed; that first message waits for them, and the chat shows it is getting text recognition ready. A Mac with less than 6 GB of memory cannot use it.
- Its package, signature and notarization were checked on 2026-12-07. The macOS 15 minimum comes from the build settings and has not been checked on a macOS 15 machine.
- The app is signed with an Apple Developer ID (team ADZG57QP62) and notarized by Apple.

## Install and first launch

1. Download `TopxAI-1.67.9-macOS-arm64.dmg`.
2. Quit any older TopxAI completely, open the DMG, drag `TopxAI Desktop.app` into Applications, and start it from Applications. Don't run two versions at once, and don't run TopxAI from the opened DMG.
3. On first launch macOS asks whether to open an app downloaded from the Internet. Check that it names TopxAI Desktop and click **Open**.

If macOS says it cannot verify the developer, cannot check the app for malware, or that the app is damaged, don't work around it: stop, check the download against the checksum below, and report it. A Mac managed by an organization may need its administrator.

The first launch asks for a display language: English by default, or 简体中文, 日本語, Русский, Español. You can change it later in Settings. A language chosen in an earlier version is kept.

While TopxAI starts, the opening screen says which stage it is at. If the start takes longer than 20 seconds it offers **Keep waiting**, **Restart TopxAI**, **Open logs** and **Report a problem**; if it fails, it says where and why and offers **Try again**.

## Upgrading from 1.67.4 to 1.67.7

1.67.4, 1.67.5, 1.67.6 and 1.67.7 are offered 1.67.9 when they check for updates, at start and every four hours, and download it themselves, in the background. They first rebuild the parts of the app they already have from the copy on disk, then fetch only the parts of the 457 MB update that changed. The row above your account in the sidebar shows the download, then that 1.67.9 is ready, with **Restart now**; it also installs when you quit TopxAI. Your sign-in and the permissions you granted stay. After the restart, 1.67.9 downloads the tool runtime 2026.12.06.1 once, as described under "Requirements"; "After any update to 1.67.9" below says what else happens.

## Upgrading from 1.67.3

1.67.3 is offered 1.67.9 the same way and downloads the whole 457 MB update, checking it as it arrives and going on after a lost connection: 1.67.3 cannot copy the parts of the app it already has. The rest is as from 1.67.7.

## Upgrading from 1.57.0 to 1.67.2

These versions are offered 1.67.9 when they check for updates, at start and every four hours. They download it in the background with their own updater (the update ZIP is 457 MB) and install it when you quit TopxAI, or at once with **Install & restart** in Settings. On 1.64.0 to 1.67.2 the row above your account in the sidebar shows the download and the preparation, then that 1.67.9 is ready, with **Restart now**. You can also quit TopxAI and replace the app in Applications with the one in the DMG, as above. Either way your sign-in and the permissions you granted stay, because these versions carry the same identifier and signature.

After the restart, 1.67.9 downloads the new tool runtime once, as described under "Requirements". Which of these updates were tried is in the release notes, under "Not yet tried".

1.67.3 removed checkpoints and the pull request panel, so coming from 1.67.2 or earlier, the first start of 1.67.9 deletes the checkpoints a chat saved, the copies of files they kept, and the panel's records. A checkpoint restore that had stopped partway first puts its files back and says so in its chat. Folders you exported from a checkpoint stay where they are. Going back from 1.67.9 to 1.67.2 or earlier has not been tried and brings none of this back. As with 1.67.2, going back to 1.67.0 or earlier also loses memory and learning on that computer.

On 1.63.0, the update is not ready the moment its download ends: macOS takes a few more minutes to unpack and check it. During that time **Install & restart** shows nothing, and quitting leaves 1.67.9 to install only when you click **Install & restart** again. 1.64.0 and later fix this, but the update from 1.63.0 still runs 1.63.0's updater. If 1.67.9 does not install, quit TopxAI and replace the app with the one in the DMG.

Coming from 1.57.0, 1.58.0 or 1.59.0, there is no earlier runtime to keep using: the old one was inside the old app, so the tools wait for the download. The update-related notes of the 1.63.0 guide apply to them too: phones pair from the web edition, your own computers reach each other without approval, and Grok's command-line tool is no longer an Agent.

## After any update to 1.67.9

The update to 1.67.9 is installed by the version you have now. If macOS asks for an administrator's password while it installs, TopxAI was most likely started by another program, such as Terminal or a launcher, or your account cannot change the app where it is. Opened from Applications, the Dock or Spotlight, TopxAI may replace itself without a password. If macOS asks anyway, enter the password, or quit TopxAI and replace the app with the one in the DMG. After a password, the app belongs to the administrator, and later updates ask for the password again. From 1.67.9 on, TopxAI says why before macOS asks ("Updates", below).

At the first start of 1.67.9, each app's saved data moves into one database the first time the app opens, and each project's memory is put in order once, by changing its records' states only, on the housekeeping model and paid by the account signed in. Going back from 1.67.9 to 1.67.7 or earlier has not been tried: earlier versions cannot open the memory database once 1.67.9 has updated it, and do not find what apps saved, which 1.67.9 has moved.

## Upgrading from 1.56.0

1.56.0 does not install updates by itself. It tells you that a new version is available and opens the download in your browser. Quit TopxAI, then replace the app in Applications with the new one.

After the first launch of 1.67.9:

- **Sign in again.** The account 1.56.0 stored belongs to the old address, so 1.67.9 starts signed out. Your balance, keys and purchases are on the account and are there once you sign in.
- **Grant Accessibility and Screen Recording again** if you use computer control, as described under "System permissions". The entry left by 1.56.0 no longer applies to the new app.
- **Allow notifications again** when macOS asks.
- **Turn "Start in the background at login" on again** in Settings if you had it on, and allow TopxAI under Login Items in System Settings.
- **Choose TopxAI as the default browser again** if you had done so in 1.56.0.

Chats, settings, memory, projects and learned rules are kept: they live in `~/.config/topxai-desktop`, `~/.local/share/topxai-desktop` and `~/Library/Application Support/TopxAI Desktop`, which the new app reads as before. A phone paired with 1.56.0 pairs again from the web edition.

## Upgrading from 1.55.0 or earlier

Follow the steps for 1.56.0 above. In addition, the first launch merges the chat database and the memory database into one file, `~/.local/share/topxai-desktop/sessions/topxai.db`, as 1.56.0 did. **1.55.0 and earlier cannot open the merged database.** The files the merge replaced stay in `~/.local/share/topxai-desktop/sessions/before-merge/` for 7 days. If you may need to go back, copy `~/.local/share/topxai-desktop` somewhere safe before installing.

An upgrade straight from 1.52.x has not been tried; chats from 1.52.x may not appear.

## Updates

1.67.9 checks `https://dl.topxai.xyz/desktop/updates/darwin/arm64/` for a newer version when it starts and every four hours, and downloads a newer version itself, in the background. It copies the parts of the update this Mac already has and fetches only the rest, checking each part as it arrives. A lost connection, a server error or quitting TopxAI does not start the download over: the row above your account says when it waits for the network or for room on the disk, and goes on by itself. A Mac installed from the DMG first prepares its copy of the app at low priority, which can take a few minutes; the row says "Getting ready to download" meanwhile. With **Download updates automatically** off, it downloads only when you choose.

The row then shows the amount and the time left, and "is ready · Restart now" at the end; one notice tells you once, and the tray menu and Settings › Updates can restart too. A click while the update is being prepared restarts TopxAI as soon as the update is ready. A version goes into the update address only after an update from the version before it has installed itself in a test.

Before it hands a downloaded update to macOS, 1.67.9 checks that it may replace itself, so macOS never asks for a password in the background. When it may not, the row, the notice, the tray menu and Settings › Updates say why:

- **TopxAI was started by another program**, such as Terminal or a launcher: "Reopen TopxAI to install …", with **Quit and reopen**. TopxAI opens again as usual and installs the update without a password. A password is not offered in this case.
- **The app belongs to an administrator or another account, or your account cannot change its folder**: "… needs an administrator to install", with **Install with password** and **Download the full installer**. Install with password asks for the password once and restarts into the update; after that the app belongs to the administrator, and later updates ask again.
- **TopxAI runs from the disk image or another place macOS keeps read-only**: "Move TopxAI to Applications to install …". Drag it into Applications and open it from there, or download the full installer.

If a download cannot become the update, the row offers **Download the full installer**, and the next check tries again. If TopxAI cannot restart into the new version, the window says so at once, with **Try again** and **Download the full installer**, and TopxAI keeps working as before. The install TopxAI makes by itself while you are away waits for a command left running in one of its terminals.

A copy of TopxAI signed with another certificate than the release, such as one built on your own Mac, cannot update itself: macOS refuses the update. TopxAI says so once and offers **Download the full installer**, which opens the DMG, instead of downloading the update again at every start.

If the update address cannot be reached, the app reads the newest version from the macOS releases on GitHub and offers its DMG from `dl.topxai.xyz`, or the download page `https://api.topxai.xyz/downloads` when that DMG is not there. Install it by hand as above.

## System permissions

Opening the app does not grant these. Allow them in **System Settings**, **Privacy & Security**, when you need them; Settings › Permissions in TopxAI shows each one and opens the right page.

- **Accessibility**, for clicking and typing when TopxAI operates your Mac. If TopxAI isn't listed, add it from Applications with the + button.
- **Screen Recording** (named Screen & System Audio Recording on newer systems), for reading the screen.
- **Full Disk Access**, for chats that search or read outside the project folder: Desktop, Documents, Downloads and Library. Without it macOS refuses such commands, and the chat is told that retrying will not help.
- **Automation**, for controlling other apps through Apple events. The page shows which open apps TopxAI may control.
- **Microphone** and **Speech Recognition**, for voice input in the message box. macOS asks for both the first time you click the microphone beside Send.

Since 1.67.3 computer control runs through Cua Driver, which ships inside the app instead of the tool runtime. Besides the macOS permissions, a chat asks you the first time it uses an app, and names what it may do there. An app you installed from TopxAI's store controls programs only if you allowed it at install, and it too asks the first time it uses each program, under its own name.

After upgrading from 1.56.0 or earlier, grant Accessibility and Screen Recording once more: if a TopxAI entry is already in a list, remove it with the − button and add the app again from Applications. Replacing 1.57.0 or later keeps the grants, because those versions carry the same identifier and signature.

Project folder access is requested when a feature needs it. If macOS asks you to quit and reopen the app, do so, then check the permissions again in TopxAI. Apple explains [Accessibility](https://support.apple.com/guide/mac-help/mh43185/mac) and [Screen Recording](https://support.apple.com/guide/mac-help/mchl592e5686/mac) access.

## The browser extension

Desktop chats can work in your own Chrome or Edge through the TopxAI extension. It connects through the browser's native messaging, with no port and no pairing code. TopxAI registers the extension for Chrome, Edge, Brave, Arc, Vivaldi and Chromium each time it starts; only TopxAI Desktop in Applications does this, so a copy run from elsewhere, such as the opened DMG, does not take the extension's connection away from it.

With extension 2.6 or later, Automatic in Settings › Permissions › Browser connection, the default, has desktop chats work in your Chrome or Edge with no TopxAI side panel open, each chat in its own tab group, and TopxAI starts Chrome when it is closed. When your browser cannot be used, the chat works in its own Browser workspace beside the chat and shows a card that says what to do. 1.67.9 carries extension 2.6.1.

The Chrome Web Store still offers version 2.1.0 until 2.6 is published there. With 2.1.0, a desktop chat works in Chrome only while TopxAI's side panel is open there with "Let desktop chats use this browser" on; otherwise it works in TopxAI's own browser with a card that asks you to update the extension, and TopxAI does not start Chrome for it. Once the store has 2.6, the store copy updates itself and nothing else is needed.

To add the extension from the store:

1. In TopxAI, open Settings › Permissions › Browser connection and choose **Get it from the Chrome Web Store**. In Edge, allow extensions from other stores when it asks.
2. Add the extension. With 2.1.0, open its side panel and turn on "Let desktop chats use this browser".

To use 2.6.1 before the store has it, choose **Export extension (.zip)** on the same page, unzip the file, open `chrome://extensions` (`edge://extensions` in Edge), turn on Developer mode, choose **Load unpacked** and select the unzipped folder. A copy loaded unpacked does not update itself, and it has the store copy's id: remove the store copy before you load it, and remove the unpacked copy before you add the store's 2.6 later. If an extension older than 2.0 is still installed, Settings names the browser and profile: remove it there, since it no longer connects.

If you choose Disconnect in the extension while TopxAI is not running, TopxAI does not hear it, and a chat may still start a closed Chrome; the chat then shows the card to connect again.

## Checking the download

The DMG's SHA-256 is `bac23ee4677e79e08c52efc3ce8c47a53a01abb5fd6fc9405cebc911ee3498e3`, also listed in `https://dl.topxai.xyz/desktop/updates/darwin/arm64/SHA256SUMS-1.67.9`. Open Terminal in the folder that holds the DMG and run:

```sh
shasum -a 256 TopxAI-1.67.9-macOS-arm64.dmg
```

The value must equal the DMG's line in `SHA256SUMS-1.67.9`. The command only reads the file. Don't compare with a checksum from another version.

When reporting an installation problem, write to support@topxai.xyz with your macOS version, chip, app version and the error message. Never include passwords, API keys or private chat content.
