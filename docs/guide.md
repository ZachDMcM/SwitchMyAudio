[SwitchMyAudio](../README.md)　/　User guide

# Set up your desk

You can [try the switches on GitHub](demo/earbuds.md#bluetooth-headphones-and-desk-mic) without a download. These steps cover the Windows x64 app, version `1.0.0-rc.4`. The installer is private until launch.

## First run

If you have the test installer, run `SwitchMyAudio-Setup.msi` for your Windows account. Setup offers a desktop shortcut and startup at sign-in. If you already use another audio switcher, exit it first so the two apps don’t compete.

Connect each device once so Windows knows about it. Open SwitchMyAudio from Start or select the headphones near the clock.

1. Open **Outputs**. Select **Add** next to your wireless headset, Bluetooth headphones and speakers. Use the arrows to put your first choice at the top.
2. Open **Microphones**. Add your preferred mic, then a backup. Leave either list empty to keep Windows in charge of that side.
3. Check your speaker volume and which mic is live before you choose **Save & apply**. This can move sound to the room or change the mic a call uses. The app leaves volume and mute alone.
4. Choose **System Default** for both devices in your game or calling app. Close the SwitchMyAudio window. The tray icon stays near the clock.

**Show offline** includes devices you’ve unplugged or disabled. You can rank them now and leave them in place. Removing a device from a list leaves it installed in Windows. If no ranked device is available, the app leaves that Windows default alone.

## Three setups to try

- **Move a call from your desk to your headset.** Put the wireless headset above your speakers and the headset mic above your desk mic.
- **Keep Bluetooth playback in stereo.** Put Bluetooth headphones above your speakers. Rank only the desk mic and check that your calling app uses the system default for input.
- **Leave input to Windows.** Rank your outputs and leave the microphone list empty.

## Temporary choices

Right-click the tray icon and pick a device under **Output** or **Mic**. Your choice lasts 15 minutes or until the device disconnects. The other list keeps working. Choose **End now** to return to the saved order early.

<p align="center"><img src="images/temporary.png" width="510" alt="A temporary HDMI output is active for 15 minutes. The End now control sits above the unchanged priority list."></p>

To stop both lists for a while, choose **Pause** for 15 minutes, one hour or until restart. **Resume** ends a pause early. **Exit** stops the app and leaves the last Windows defaults in place.

## Troubleshooting

Open **Help** or press <kbd>F1</kbd> to see why a device was selected or skipped. Check the output and microphone separately.

<p align="center"><img src="images/help.png" width="510" alt="Help shows the wireless headset and headset mic selected ahead of Bluetooth headphones, speakers and the desk mic."></p>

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

**Check for updates** contacts SwitchMyAudio.com only when you select it. The server sees your IP address. The request carries no settings or report. You choose whether to install an update. The version check may be unavailable until the first public release.

## Removal

Exit from the tray, then uninstall SwitchMyAudio under **Windows Settings → Apps**. The installer removes the app and its shortcuts. Your preferences stay in the local folder above in case you reinstall.

[Back to SwitchMyAudio](../README.md) · [Hardware checks](compatibility.md) · [Email support](mailto:support@switchmyaudio.com)
