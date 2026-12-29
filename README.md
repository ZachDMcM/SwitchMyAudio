<p align="center">
  <a href="docs/demo/earbuds.md#bluetooth-headphones-and-desk-mic">
    <picture>
      <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/images/mobile-still.webp">
      <source media="(max-width: 600px)" srcset="docs/images/mobile.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/desktop-still.webp">
      <img src="docs/images/desktop.webp" width="100%" alt="SwitchMyAudio for Windows. Switch your audio and mic automatically. Try the demo to switch between a wireless headset and Bluetooth headphones with a desk mic.">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Automatic audio and microphone switching for Windows</strong><br>
  Rank your outputs and mics separately. SwitchMyAudio picks the first available device in each list.
</p>

<p align="center">
  <a href="docs/demo/earbuds.md#bluetooth-headphones-and-desk-mic"><strong>Try the demo →</strong></a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#compatibility">Compatibility</a>
</p>

> **Windows preview** · `1.0.0-rc.5` · Windows 10 x64 · .NET Framework 4.8
>
> Ops Automators LLC digitally signs the app and installer. This repository contains the demo and user guides. The Windows source code is private.
>
> **Free for personal and internal workplace use**, including private IT deployments. Share the official download link. No public mirrors or resale. [Read the Windows license](https://switchmyaudio.com/#license).
>
> [Download for Windows](https://switchmyaudio.com/#download) · [Release notes](https://switchmyaudio.com/#notes) · [SHA-256 checksum](https://switchmyaudio.com/downloads/SwitchMyAudio-Setup.msi.sha256)

## Headset off. Speakers still silent?

Windows can keep sending sound to a USB receiver even when your headset is off. With a supported receiver, SwitchMyAudio can detect the disconnect and switch to your next available device. You can leave the receiver plugged in.

In this example, the wireless headset takes priority for both sound and input. Turn it off and the desk mic takes over.

| Try a setup | Audio output and mic |
| --- | --- |
| [Headset on](docs/demo/both.md#headset-takes-priority) | Wireless headset + headset mic |
| [Bluetooth only](docs/demo/earbuds.md#bluetooth-headphones-and-desk-mic) | Bluetooth headphones + desk mic |
| [Both off](docs/demo/speakers.md#speakers-and-desk-mic) | Speakers + desk mic |

[Try all four combinations](docs/demo/earbuds.md#bluetooth-headphones-and-desk-mic) here on GitHub. The demo uses sample devices and leaves your Windows settings alone.

## Quick start

1. In **Outputs**, put your wireless headset first, Bluetooth headphones second and speakers third. Skip any devices you don’t use.
2. In **Microphones**, put the headset mic above the desk mic. Prefer the desk mic all day? Add just that one.
3. Choose **Save &amp; apply**. Set your game or calling app to **System Default** for sound and input.

<p align="center">
  <img src="docs/images/ranked.png" width="550" alt="Output priority in SwitchMyAudio. Wireless headset first, Bluetooth headphones second, speakers third."><br>
  <sub>Preview with sample devices. In the installed app, Save &amp; apply changes your Windows defaults.</sub>
</p>

Close the window to keep switching in the tray. Right-click the headphones near the clock to [use a different mic for 15 minutes](docs/guide.md#temporary-choices) or pause switching.

[Read the user guide →](docs/guide.md)

## Compatibility

- **Windows** · We tested playback and microphone switching on one Windows 10 x64 PC. The Windows 11 installation tests ran in a virtual machine without audio devices.
- **Wireless headsets** · Direct detection depends on the receiver. We verified one USB receiver with the headset software closed.
- **Other devices** · SwitchMyAudio uses the connection status Windows reports. If a receiver always appears available, turning off the headset may leave sound routed to it.

[See the hardware checks](docs/compatibility.md) · [Get sound back on your speakers](https://switchmyaudio.com/wireless-headset-stays-connected) · [Troubleshoot a missed switch](docs/guide.md#troubleshooting)

## Common questions

<details>
<summary><strong>Can I use Bluetooth headphones with a separate microphone?</strong></summary>

Yes. Add the headphones to Outputs and your desk mic to Microphones. You can listen in stereo while you talk through the desk mic.

</details>

<details>
<summary><strong>Can I switch headphones without changing my mic?</strong></summary>

Yes. Leave the microphone list empty to let Windows handle input. To keep a USB mic selected whenever it’s available, make it your only ranked mic.

</details>

<details>
<summary><strong>What if I share a USB mic between two PCs?</strong></summary>

Keep the mic ranked. It stays on your list while the other PC has it. When it returns, it takes over unless a higher-ranked mic is available.

</details>

<details>
<summary><strong>Does SwitchMyAudio listen to me?</strong></summary>

It reads device status and never records audio. Settings and diagnostic logs stay on your PC. There’s no telemetry. [See what the app stores and when it goes online.](docs/guide.md#privacy)

</details>

---

Need help? [Email SwitchMyAudio support](mailto:support@switchmyaudio.com) with your Windows version, device types and what you expected to switch. Keep diagnostic reports, device IDs and logs out of public issues.

The Windows license covers the app. It grants no separate reuse rights for the guides, demo or artwork in this repository. Third-party materials retain their own licenses. [Download the notices](https://switchmyaudio.com/downloads/Third-party-notices.txt).
