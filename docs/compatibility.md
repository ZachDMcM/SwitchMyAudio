[SwitchMyAudio](../README.md)　/　Compatibility

# Will my headset switch?

Connect your headset, open Windows Sound settings and turn the headset off. Leave its USB receiver plugged in. Check what happens to **both** the playback device and the microphone.

- **Windows marks a device disconnected.** SwitchMyAudio can skip it and use the next available device you ranked.
- **Windows still shows it as available.** The app needs a separate way to check the link. The current build can check one type of wireless receiver directly.
- **No backup is available.** SwitchMyAudio leaves that Windows default alone. It won’t pick a random speaker or mic.

## Wireless headsets

If Windows still shows the headset as available, open **Help** in SwitchMyAudio. Turn the headset off and check which output and microphone the app selects. If it keeps using the headset, choose **Speakers** from the tray for 15 minutes or unplug the receiver.

Direct detection depends on the receiver. We verified it with one USB receiver on Windows 10 x64. With that receiver, the app checks the wireless link at startup, after wake and when the receiver reconnects. It can do this even when the headset software is closed.

## What we tested

SwitchMyAudio requires .NET Framework 4.8. We checked Windows device status and default selections on **one Windows 10 x64 PC**. These checks don’t measure audio quality.

- **Wireless headset.** Version `1.0.0-rc.4` recognized a connected headset and a disconnected one with the headset software closed. Starting with the headset off left the speakers and desk mic selected.
- **Speakers and desk mic.** Earlier switching tests confirmed that the headset could take over both defaults and hand them back for system sounds, media and communications.
- **USB sharing switch.** In rc.2 the desk mic disappeared when another PC took it. Windows restored it as the default when it returned.
- **Bluetooth headphones.** In the original prototype, the headphones handled sound while the desk mic handled input. [Try this setup in the demo](demo/earbuds.md#bluetooth-headphones-and-desk-mic).

Windows 11, other wireless receivers, a full sleep and wake cycle, docking, Bluetooth-only switching and audio at both ends of a call still need physical testing on this build.

## Other devices

Wired headphones, USB audio interfaces, HDMI displays and Bluetooth devices follow Windows. If a jack shares a single Windows device with your speakers, the app can’t rank the two separately. Applications that select hardware directly can ignore Windows defaults.

[Set up your priority lists](guide.md) · [Troubleshoot a missed switch](guide.md#troubleshooting) · [Back to SwitchMyAudio](../README.md)
