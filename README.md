# Download MJSMonitor

Installers for **MJSMonitor** by [MJS Applications](https://mjsapps.net) — watch your servers,
services and websites: red, yellow or green at a glance, with alerts when something goes down. This repository holds downloads only; the
source code is not here.

**Easiest:** <https://mjsapps.net/mjsmonitor/> recommends the right file for your computer.

**All files:** <https://github.com/msanty573/MJSMonitor-Downloads/releases/tag/latest> (the
release notes list which version each file is).

| Computer | File |
|---|---|
| Mac with Apple silicon (M1 or newer) | [MJSMonitor-macOS-arm64.dmg](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-macOS-arm64.dmg) |
| Mac with an Intel processor | [MJSMonitor-macOS-x86_64.dmg](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-macOS-x86_64.dmg) |
| Windows (Intel or AMD) — installer | [MJSMonitor-Setup-x64.exe](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-Setup-x64.exe) |
| Windows (Intel or AMD) — portable zip | [MJSMonitor-windows-x64-portable.zip](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-windows-x64-portable.zip) |
| Windows on ARM — installer | [MJSMonitor-Setup-arm64.exe](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-Setup-arm64.exe) |
| Windows on ARM — portable zip | [MJSMonitor-windows-arm64-portable.zip](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-windows-arm64-portable.zip) |
| Linux (Intel or AMD) — tar.gz | [MJSMonitor-linux-x86_64.tar.gz](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-linux-x86_64.tar.gz) |
| Linux (Intel or AMD) — RPM (RHEL, AlmaLinux, Rocky, Fedora) | [mjsmonitor.el10.x86_64.rpm](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/mjsmonitor.el10.x86_64.rpm) |
| Linux (Intel or AMD) — .deb (Ubuntu 26.04+) | [mjsmonitor.ubuntu.amd64.deb](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/mjsmonitor.ubuntu.amd64.deb) |
| Linux on ARM — tar.gz | [MJSMonitor-linux-aarch64.tar.gz](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/MJSMonitor-linux-aarch64.tar.gz) |
| Linux on ARM — RPM | [mjsmonitor.el10.aarch64.rpm](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/mjsmonitor.el10.aarch64.rpm) |
| Linux on ARM — .deb (Ubuntu 26.04+) | [mjsmonitor.ubuntu.arm64.deb](https://github.com/msanty573/MJSMonitor-Downloads/releases/download/latest/mjsmonitor.ubuntu.arm64.deb) |

**System requirements:** macOS 12 Monterey or newer · 64-bit Windows 10 or 11 (Windows 11
on ARM PCs) · 64-bit Linux. No administrator rights needed. Only scan and monitor networks
you own or have permission to monitor.

## First launch

The Mac download is signed by its maker and checked (notarized) by Apple, so it opens normally. The Windows
program and installer are signed by their publisher, Michael Santy:

- **Mac:** open the .dmg and drag MJSMonitor to Applications. The first time it checks something on your
  network, macOS asks whether MJSMonitor may find devices on your local network — click **Allow**. If you save
  email or webhook passwords, click **Always Allow** when macOS asks about the keychain.
- **Windows:** run the installer. If SmartScreen still says "Windows protected your PC" for a new release, click
  **More info**, check that the publisher is **Michael Santy**, then click **Run anyway**.
- **Linux:** install the .deb (`sudo apt install ./mjsmonitor.ubuntu.*.deb`) or the RPM (`sudo dnf install ./mjsmonitor.el10.*.rpm`), or extract
  the tar.gz and run `./install.sh`. To get RPM updates through dnf, add the repository once:

  ```
  sudo rpm --import https://msanty573.github.io/MJSMonitor-Downloads/RPM-GPG-KEY-mjsmonitor
  sudo curl -o /etc/yum.repos.d/mjsmonitor.repo https://msanty573.github.io/MJSMonitor-Downloads/mjsmonitor.repo
  ```

## Updates

**Help → Check for Updates…** finds and installs new versions; the .deb (and the RPM, once
its repository is added) also updates with your system's other updates.

## Security

Found a security problem? Please report it privately — see [SECURITY.md](SECURITY.md).
