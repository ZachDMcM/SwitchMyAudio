[SwitchMyAudio](../README.md)　/　User guide

# Set up your desk

You can [try the switches on GitHub](demo/earbuds.md#bluetooth-headphones-and-desk-mic) without a download. This guide covers `1.0.0` for Windows 10 x64 with .NET Framework 4.8. Read the [compatibility notes](compatibility.md) before you start.

[Download for Windows](https://switchmyaudio.com/#download) · [Release notes](https://switchmyaudio.com/#notes) · [SHA-256 checksum](https://switchmyaudio.com/downloads/SwitchMyAudio-Setup.msi.sha256)

## Using SwitchMyAudio at home or work

Personal use and internal workplace use are free. **v2.0 is the license version.** The Windows app is version **1.0.0**. You can keep using rc.5 under its original terms. To upgrade, use the latest installer linked below. After the upgrade, Windows blocks the rc.5 installer from replacing version 1.0.0.

Windows may list **1.0.12** in the installed apps list. That number identifies the installer. Open Help in SwitchMyAudio to check the app version, **1.0.0**.

[Read the Windows license](https://switchmyaudio.com/#license) · [Save v2.0 as text](https://switchmyaudio.com/downloads/SwitchMyAudio-License-v2.0.txt) · [Earlier v1.0 terms](https://switchmyaudio.com/downloads/SwitchMyAudio-License-v1.0.txt) · [Third-party notices](https://switchmyaudio.com/downloads/Third-party-notices.txt)

## Install or upgrade

1. [Download the installer](https://switchmyaudio.com/#download). Right-click `SwitchMyAudio-Setup.msi` and open **Properties → Digital Signatures**. Select **Ops Automators LLC** and open **Details**. If the signature is missing or invalid, the publisher differs or Windows warns you about the file, stop and [contact support](mailto:support@switchmyaudio.com).
2. If SwitchMyAudio is running, choose **Exit** from its tray menu. Close any other audio switcher, then open the installer and choose **Next**.
3. Read the agreement. You can choose **Save a copy** before deciding. To decline, choose **Cancel** and confirm. Your existing installation and saved priorities stay in place.
4. To agree, select the unchecked box labeled **I have read and agree to the SwitchMyAudio End-User License Agreement v2.0.** Then choose **Accept and continue**. That button confirms acceptance. If you go back to the agreement, the box resets.
5. Choose whether to create a desktop shortcut and start automatically at sign-in. Both options start checked for a new install. An upgrade keeps your sign-in choice unless you change it. Choose **Next → Install → Finish**.

Setup installs for your Windows account. You’ll find `License.txt`, `Read me.txt` and `Third-party notices.txt` beside the app in `%LOCALAPPDATA%\Programs\SwitchMyAudio`. Upgrading keeps your saved device priorities. Repair respects your startup choice. After upgrading, open **Help** to confirm version **1.0.0**. Use the latest installer for future repairs.

### Unattended deployment for IT

An authorized representative must first review the [v2.0 terms](https://switchmyaudio.com/downloads/SwitchMyAudio-License-v2.0.txt) and expressly accept them for the organization. Save the terms and keep a record of that approval internally. Running the command alone does not constitute acceptance.

After approval, authorized IT staff or service providers can privately deploy the unchanged, signed installer for that organization. Keep the guide and notices with each copy. From the installer folder, run this command in each user’s Windows account for a new installation or upgrade.

```cmd
msiexec /i SwitchMyAudio-Setup.msi /qn ACCEPT_EULA=v2.0
```

Omitting the versioned confirmation blocks unattended installs and upgrades. Repair and removal don’t require fresh acceptance. For anyone outside your organization, share the [official download link](https://switchmyaudio.com/#download). Public mirrors and resale are excluded.

## First run

Connect each device once so Windows knows about it. Open SwitchMyAudio from Start or select the headphones near the clock.

1. Open **Outputs**. Select **Add** next to your wireless headset, Bluetooth headphones and speakers. Use the arrows to put your first choice at the top.
2. Open **Microphones**. Add just your desk mic to keep it selected whenever it’s available. If you want a backup, put it second. Leave either list empty to keep Windows in charge of that side.
3. Check your speaker volume and which mic is live before you choose **Save & apply**. This can move sound to the room or change the mic a call uses. The app leaves volume and mute alone.
4. Choose **System Default** for both devices in your game or calling app. Close the SwitchMyAudio window. The tray icon stays near the clock.

**Show offline** includes devices you’ve unplugged or disabled. You can rank them now and leave them in place. Removing a device from a list leaves it installed in Windows. If no ranked device is available, the app leaves that Windows default alone.

If a headset uses separate game and chat channels, open **Settings**. Select **Leave call output to Windows** or **Leave call microphone to Windows** to keep a separate communications device. Set that device in Windows.

## Three setups to try

- **Move a call from your desk to your headset.** Put the wireless headset above your speakers and the headset mic above your desk mic.
- **Keep Bluetooth playback in stereo.** Put Bluetooth headphones above your speakers. Rank only the desk mic and check that your calling app uses the system default for input.
- **Leave input to Windows.** Rank your outputs and leave the microphone list empty.

## Temporary choices

Right-click the tray icon and pick a device under **Output** or **Mic**. Your choice lasts 15 minutes or until the device disconnects. The other list keeps working. Choose **End now** to return to the saved order early.

<p align="center"><img src="images/temporary.png" width="510" alt="A temporary HDMI output is active for 15 minutes. The End now control sits above the unchanged priority list."></p>

To stop both lists for a while, choose **Pause** for 15 minutes, one hour or until restart. **Resume** ends a pause early. **Exit** stops the app and leaves the last Windows defaults in place.

## Troubleshooting

Open **Help** or press <kbd>F1</kbd> for six illustrated guides that work offline. Scroll down to **Troubleshooting** to see why a device was selected or skipped. Check the output and microphone separately.

To get sound back immediately, pause switching in the tray. Open **Windows Settings → System → Sound** and choose your output and input. Check your call settings and both priority lists before you resume.

<p align="center"><img src="images/help.png" width="510" alt="Help in version 1.0.0 offers six offline guides for automatic switching, microphone selection, temporary choices, missing devices and calls."></p>

- **A game or call stays on the old device.** Select **System Default** again inside that app. Some apps keep using the device they opened when a call started.
- **The headset is off but still selected.** Check the [wireless connection](compatibility.md#wireless-headsets). Use a temporary output if Windows still shows the receiver as active.
- **A USB mic disappears.** If you share it, make sure the USB switch points to this PC. Leave it ranked while offline. If it doesn’t return, check that Windows can see it.
- **You see two devices with the same name.** Hover to check their IDs. After re-pairing or a driver change, replace the old entry if the app can’t match it uniquely.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>F</kbd> | Search for a device |
| <kbd>Ctrl</kbd> + <kbd>Tab</kbd> | Change tabs |
| <kbd>Alt</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | Move a focused priority entry |
| <kbd>Delete</kbd> | Remove a focused priority entry |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save both lists |
| <kbd>F1</kbd> | Open Help |

## Privacy

SwitchMyAudio reads Windows device status and supported receiver events. It can also read connection status from local headset software logs. It never records audio or sends telemetry.

Preferences, device IDs, a settings backup and a diagnostic log stay under `%LOCALAPPDATA%\SwitchMyAudio`. **Help → Report a problem** creates a local summary you can review. It omits names, device IDs, paths, raw logs and audio. You decide whether to copy, save or share it.

**Check for updates** contacts SwitchMyAudio.com only when you select it. The server sees your IP address. The request carries no settings or report. You choose whether to install an update.

**Leave a tip** checks whether the website can accept tips before opening your browser. Stripe handles any payment to Ops Automators LLC. The app never sees your card details. All features are free.

## Removal

Exit from the tray, then uninstall SwitchMyAudio under **Windows Settings → Apps**. The installer removes the app and its shortcuts. Your preferences stay in the local folder above in case you reinstall.

[Back to SwitchMyAudio](../README.md) · [Hardware checks](compatibility.md) · [Email support](mailto:support@switchmyaudio.com)
