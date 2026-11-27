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

1. Download **ConnectR-Setup-0.8.3.exe** from the link above and run it.
2. **Windows will warn you. That's normal** for a new app, and it's safe from this page:
   - Browser says *"isn't commonly downloaded"* → click **⋯ → Keep → Keep anyway**.
   - Blue window *"Windows protected your PC"* → click **More info**, then **Run anyway**.
   - *"Do you want to allow this app to make changes?"* → **Yes** (the shield on the icon means it installs for the whole PC).
   - Firewall asks about Connect R → **Allow**.
   - **Blocked completely?** Usually Smart App Control on Windows 11, or no *Run anyway* button: right-click the file → **Properties** → tick **Unblock**, or turn Smart App Control off in **Windows Security → App & browser control** while installing, then back on. Step-by-step: [If Windows won't let you install](https://antiproton-technologies.vercel.app/connect-r#blocked)
3. Install Connect R on each PC and keep them on the same network. They find each other by themselves, or use **Connect with a code**.

Full guide and troubleshooting: **https://antiproton-technologies.vercel.app/connect-r**

![Screens](docs/screens.webp)

## Privacy

Everything stays on your own network. Connections between your PCs are encrypted (TLS 1.3), only paired computers are accepted, and nothing is sent to us. [Privacy policy](https://antiproton-technologies.vercel.app/connect-r/privacy.html)

## License

Free for personal and commercial use. Closed source. See [LICENSE](LICENSE).

---

Made by **Md Rafsan Isdani** · [Antiproton Technologies](https://antiproton-technologies.vercel.app/) · antiprotontechnologies@gmail.com
