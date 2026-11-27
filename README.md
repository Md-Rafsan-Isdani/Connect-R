<p align="center"><img src="docs/icon.webp" width="96" alt="Connect R"></p>

<h1 align="center">Connect R</h1>

<p align="center"><b>All your PCs, one desk.</b><br>
One mouse and keyboard across your Windows computers, plus remote screens on your own network.<br>
Free · Windows 10/11 (64-bit) · no account · nothing leaves your network</p>

<p align="center">
  <a href="https://github.com/Md-Rafsan-Isdani/Connect-R/releases/download/v0.8.3/ConnectR-Setup-0.8.3.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://antiproton-technologies.vercel.app/connect-r">Guide and FAQ</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Md-Rafsan-Isdani/Connect-R/releases">All versions</a>
</p>

![Connect R devices](docs/devices.webp)

## What it does

**Desktop integration** (your own PCs, side by side)
- Move the mouse off the edge of one screen and it appears on the next PC. The keyboard follows.
- Copy text on one PC, paste it on another.
- Send files of any size. Transfers resume if the connection drops.

**LAN remote desktop** (any PC on your network)
- See every computer's screen at once, then click one to control it.
- Smooth GPU video streaming where the hardware supports it.
- Make one PC the *parent computer* for a lab or office, send messages and send files.

![Workspace arrangement](docs/workspace.webp)

## Install

1. Download **ConnectR-Setup-0.8.3.exe** from the link above.
2. **Windows 11: turn off Smart App Control first**, or Windows blocks the installer completely:
   **Start → Windows Security → App & browser control → Smart App Control settings → Off**.
3. Right-click the file → **Properties** → tick **Unblock** → **OK**.
4. Open the file:
   - *"Windows protected your PC"* → **More info → Run anyway**
   - *"Allow this app to make changes?"* → **Yes**
   - **Next → I Agree → Install → Finish**
   - Firewall asks → **Allow**
5. Turn Smart App Control back **On** (works on up-to-date Windows 11).
6. Repeat on every PC, keep them on the same network, then click **Connect** on the Devices page.

Browser says *"isn't commonly downloaded"*? Click **⋯ → Keep → Keep anyway**.
More fixes: [If Windows won't let you install](https://antiproton-technologies.vercel.app/connect-r#blocked)

Full guide and troubleshooting: **https://antiproton-technologies.vercel.app/connect-r**

![Screens](docs/screens.webp)

## Privacy

Everything stays on your own network. Connections between your PCs are encrypted (TLS 1.3), only paired computers are accepted, and nothing is sent to us. [Privacy policy](https://antiproton-technologies.vercel.app/connect-r/privacy.html)

## License

Free for personal and commercial use. Closed source. See [LICENSE](LICENSE).

---

Made by **Md Rafsan Isdani** · [Antiproton Technologies](https://antiproton-technologies.vercel.app/) · antiprotontechnologies@gmail.com
