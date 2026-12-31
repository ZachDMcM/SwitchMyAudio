[SwitchMyAudio](../README.md)　/　Compatibility

# Will my headset switch?

Connect your headset, open Windows Sound settings and turn the headset off. Leave its USB receiver plugged in. Check what happens to **both** the playback device and the microphone.

- **Windows marks a device disconnected.** SwitchMyAudio can skip it and use the next available device you ranked.
- **Windows still shows it as available.** The app needs a separate way to check the wireless link. We’ve verified direct detection with one receiver.
- **No backup is available.** SwitchMyAudio leaves that Windows default alone. It won’t pick a random speaker or mic.

## Wireless headsets

If Windows still shows the headset as available, open **Help** in SwitchMyAudio. Turn the headset off and check which output and microphone the app selects. If it keeps using the headset, choose **Speakers** from the tray for 15 minutes or unplug the receiver.

Direct detection depends on the receiver. We verified it with one USB receiver on Windows 10 x64. With that receiver, the app checks the wireless link at startup, after wake and when the receiver reconnects. It can do this even when the headset software is closed.

## What we tested

Ops Automators LLC signed the `1.0.0` Windows app and installer. On **one Windows 10 x64 PC** with .NET Framework 4.8, the stable app’s device choices matched Windows across the speaker and microphone roles.

The listening and call tests below used `1.0.0-rc.5` on the same PC.

- **Wireless headset.** With the USB receiver plugged in and Bluetooth headphones connected, turning on the headset moved sound and input to it. Turning it off restored the headphones and desk mic.
- **Speakers and desk mic.** We heard sound on the selected device in all five checks and saw input levels on both microphones. We played the tones after each switch settled.
- **Bluetooth headphones.** After disconnection, Windows took about a second to move all playback roles to the speakers. The desk mic stayed selected. [Try the Bluetooth setup](demo/earbuds.md#bluetooth-headphones-and-desk-mic).
- **Windows 11.** We tested installation in a virtual machine with no audio devices. We haven’t verified Windows 11 audio switching on hardware.

On the same Windows 10 PC, the tester reported a successful live call and confirmed that switching worked after reconnecting the receiver, waking the PC and restarting Windows. We didn’t time any audio gaps during the call.

We still need to check docking, Bluetooth-only switching and other receivers. Experimental link checks are off by default.

If Windows always sees your headset, choose **Tray only** beside its output and mic. Rank automatic fallbacks such as speakers and a desk mic. You can then select the headset for 15 minutes from the tray.

## Other devices

Wired headphones, USB audio interfaces, HDMI displays and Bluetooth devices follow Windows. If a jack shares a single Windows device with your speakers, the app can’t rank the two separately. Applications that select hardware directly can ignore Windows defaults.

[Set up your priority lists](guide.md) · [Troubleshoot a missed switch](guide.md#troubleshooting) · [Back to SwitchMyAudio](../README.md)
