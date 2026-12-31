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
  <strong>Set your audio priorities. Switch devices automatically on Windows.</strong><br>
  Rank your headphones and speakers. SwitchMyAudio selects the first available output on your list.<br>
  Keep one default microphone, rank a backup or let Windows manage your mic.
</p>

<p align="center">
  <a href="https://switchmyaudio.com/#demo"><strong>Try the browser demo →</strong></a> ·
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

## Which device takes priority?

In the demo, the wireless headset comes first, Bluetooth headphones second and speakers third. Turn on the headset while Bluetooth is connected. The headset takes over. Turn it off and sound returns to your headphones. Disconnect those too and the speakers take over.

The microphone has its own list. Here the headset mic comes first and the desk mic is its backup.

| Try a setup | Audio output and mic |
| --- | --- |
| [Headset on](docs/demo/both.md#headset-takes-priority) | Wireless headset + headset mic |
| [Bluetooth only](docs/demo/earbuds.md#bluetooth-headphones-and-desk-mic) | Bluetooth headphones + desk mic |
| [Both off](docs/demo/speakers.md#speakers-and-desk-mic) | Speakers + desk mic |

[Try all four combinations](docs/demo/earbuds.md#bluetooth-headphones-and-desk-mic) here on GitHub. The demo uses sample devices and leaves your Windows settings alone.

## Quick start

1. In **Outputs**, put your wireless headset first, Bluetooth headphones second and speakers third. Skip any devices you don’t use.
2. In **Microphones**, add just your desk mic to keep it selected whenever it’s available. If you unplug it often, [set a backup mic](https://switchmyaudio.com/windows-audio-device-priority#inputs). To match the demo, put the headset mic first and the desk mic second.
3. Choose **Save &amp; apply**. Set your game or calling app to **System Default** for sound and input.

<p align="center">
  <img src="docs/images/ranked.png" width="550" alt="Output priority in SwitchMyAudio. Wireless headset first, Bluetooth headphones second, speakers third."><br>
  <sub>Preview with sample devices. In the installed app, Save &amp; apply changes your Windows defaults.</sub>
</p>

Close the window to keep switching in the tray. Right-click the headphones near the clock to [use a different mic for 15 minutes](docs/guide.md#temporary-choices) or pause switching.

[Read the user guide →](docs/guide.md)

## Compatibility

- **Windows** · We tested playback and microphone switching on one Windows 10 x64 PC. The Windows 11 installation tests ran in a virtual machine without audio devices.
- **Wireless headsets** · Some USB receivers stay visible to Windows when the headset is off. SwitchMyAudio can detect the disconnect directly on supported receivers. We verified one receiver with the headset software closed. [Check how Windows sees your receiver](https://switchmyaudio.com/wireless-headset-stays-connected#receiver).
- **Other devices** · SwitchMyAudio uses the connection status Windows reports. If a receiver always appears available, turning off the headset may leave sound routed to it.

[See the hardware checks](docs/compatibility.md) · [Get sound back on your speakers](https://switchmyaudio.com/wireless-headset-stays-connected) · [Troubleshoot a missed switch](docs/guide.md#troubleshooting)

## Common questions

<details>
<summary><strong>Can I use Bluetooth headphones with a separate microphone?</strong></summary>

Yes. Add the headphones to Outputs and your desk mic to Microphones. You can listen in stereo while you talk through the desk mic. [Check which mic Windows is using](https://switchmyaudio.com/bluetooth-headphones-separate-microphone#check).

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
