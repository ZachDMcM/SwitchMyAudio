<p align="center">
  <a href="https://switchmyaudio.com/#demo">
    <picture>
      <source media="(max-width: 800px) and (prefers-reduced-motion: reduce)" srcset="docs/images/mobile-still.webp">
      <source media="(max-width: 800px)" srcset="docs/images/mobile.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/desktop-still.webp">
      <img src="docs/images/desktop.webp" width="100%" alt="Try SwitchMyAudio for Windows. Sound switches from the wireless headset to Bluetooth headphones, then speakers, in priority order.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://switchmyaudio.com/#demo"><strong>Try the demo</strong></a> &nbsp; · &nbsp;
  <a href="https://switchmyaudio.com/#download"><strong>Download</strong></a>
</p>

<p align="center">
  Free for Windows 10 x64<br>
  <code>1.0.0</code> · .NET Framework 4.8<br>
  Signed by Ops Automators LLC
</p>

**SwitchMyAudio selects the first available device on your list.** Rank headphones above speakers. Unplug the headphones and sound moves to your speakers automatically. Plug them back in and sound switches back. Your desk mic can stay selected throughout.

[Quick start](#quick-start) · [Compatibility](#compatibility) · [User guide](docs/guide.md) · [Release notes](https://switchmyaudio.com/#notes)

## Which device takes priority?

In this example, the wireless headset comes first, Bluetooth headphones second and speakers third. The headset mic has priority over the desk mic.

| Try it on GitHub | Sound and mic |
| --- | --- |
| [Both on](docs/demo/both.md#headset-takes-priority) | Wireless headset + headset mic |
| [Headset only](docs/demo/headset.md#wireless-headset-and-headset-mic) | Wireless headset + headset mic |
| [Bluetooth only](docs/demo/earbuds.md#bluetooth-headphones-and-desk-mic) | Bluetooth headphones + desk mic |
| [Both off](docs/demo/speakers.md#speakers-and-desk-mic) | Speakers + desk mic |

Pick a row and try either switch. The [browser demo](https://switchmyaudio.com/#demo) and GitHub examples use sample devices and leave your Windows settings alone.

## Quick start

1. **Rank your outputs.** In **Outputs**, add your headphones and speakers. Use the arrows to move your first choice to the top.
2. **Choose your mic.** In **Microphones**, add just your desk mic to keep it selected whenever it’s available. You can [add a backup](https://switchmyaudio.com/windows-audio-device-priority#inputs) or leave the list empty to let Windows manage input.
3. **Save &amp; apply.** Check your volume first. This changes your Windows defaults. Choose **System Default** for sound and input in your game or calling app.

<p align="center">
  <img src="docs/images/ranked.png" width="550" alt="Sample order with the wireless headset first, Bluetooth headphones second and speakers third. The speakers are currently selected.">
</p>

Press **F1** for six offline guides. Close the window to keep switching in the tray. Right-click the headphones near the clock to pause or [pick a device for 15 minutes](docs/guide.md#temporary-choices).

## Compatibility

- **Windows 10 x64.** We tested switching on one physical PC. Our Windows 11 installation and startup tests used a virtual machine without audio devices.
- **Wireless headsets.** Some USB receivers stay visible to Windows when the headset is off. Direct detection requires a supported receiver. We’ve verified one so far. [Check your receiver](https://switchmyaudio.com/wireless-headset-stays-connected#receiver).
- **Other devices.** SwitchMyAudio uses the connection status Windows reports. If no device on a list is available, it leaves that Windows default alone.

[Hardware test results](docs/compatibility.md#what-we-tested) · [Troubleshoot a missed switch](docs/guide.md#troubleshooting)

## Common questions

<details>
<summary><strong>Can I listen through Bluetooth headphones and use a desk mic?</strong></summary>

Yes. Put the headphones first under Outputs and the desk mic first under Microphones. Set the calling app to use the system default. [Check which microphone is active](https://switchmyaudio.com/bluetooth-headphones-separate-microphone#check).

</details>

<details>
<summary><strong>What happens if I unplug my desk mic?</strong></summary>

If you ranked a backup, it takes over. Plug the desk mic back in and it becomes the default again if it’s first on your list.

</details>

<details>
<summary><strong>Can I keep separate devices for calls?</strong></summary>

Yes. In Settings, choose **Leave call output to Windows** or **Leave call microphone to Windows**. Set your preferred communications device in Windows.

</details>

<details>
<summary><strong>Does SwitchMyAudio record me?</strong></summary>

No. The app reads device status and never records audio. Settings and diagnostic logs stay on your PC. There’s no app telemetry. [See what it stores and when it goes online](docs/guide.md#privacy).

</details>

## Download and support

[Download for Windows](https://switchmyaudio.com/#download) · [SHA-256 checksum](https://switchmyaudio.com/downloads/SwitchMyAudio-Setup.msi.sha256) · [Installation and upgrades](docs/guide.md#install-or-upgrade)

SwitchMyAudio is free for personal and internal workplace use, including [private IT deployments](docs/guide.md#unattended-deployment-for-it). Share the official link. No public mirrors or resale. This repository contains the demo and guides. The Windows source stays private.

[Email support](mailto:support@switchmyaudio.com) with your Windows version, device types and what you expected to switch. Keep device IDs, logs and diagnostic reports out of public issues.

The [Windows license](https://switchmyaudio.com/#license) covers the app. It grants no separate reuse rights for the guides, demo or artwork. Third-party materials retain their own licenses. [Download the notices](https://switchmyaudio.com/downloads/Third-party-notices.txt).
