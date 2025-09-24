# 📊 Sysinfo 
*because your system deserves the spotlight. Specs, stats & performance at a glance.*

---

## 😃 Dependencies
- dependencies are as listed below :
  - linux (https://kernel.org)
  - gcc
  - ncurses
  - nerd fonts icons (https://www.nerdfonts.com)

**Below contains instructions to install `gcc` and `ncurses` on some distros**

<details><summary>Gentoo</summary>

```
sudo emerge -aK sys-libs/ncurses sys-devel/gcc
```
</details>

<details><summary>Debian/Mx/Kali/Zorin/PopOS/Mint/Elementary</summary>

```
sudo apt install libncurses5-dev libncursesw5-dev build-essential
```
</details>

<details><summary>RedHat/Fedora</summary>

```
sudo dnf install gcc ncurses-devel
```
</details>

<details><summary>Arch/Manjaro/Artix/CachyOS/Endeavour</summary>

```
sudo pacman -Syu base-devel ncurses
```
</details>

<details><summary>Slackware</summary>

```
sudo slackpkg install gcc ncurses
```
</details>

<details><summary>OpenSUSE</summary>

```
sudo zypper install gcc ncurses-devel
```
</details>

<details><summary>Void</summary>

```
sudo xbps-install -S gcc ncurses
```
</details>

<details><summary>Alpine</summary>

```
sudo apk add gcc ncurses-dev musl-dev
```
</details>


---

## 💾 Installation & Uninstallation

- please ensure dependencies are installed before installing

---

**To install Sysinfo run the commands as give below**

```fish
git clone https://github.com/quantumvoid0/sysinfo
cd sysinfo
./setup.sh install
```

**To uninstall Sysinfo run the commands as give below**
```fish
git clone https://github.com/quantumvoid0/sysinfo
cd sysinfo
./setup.sh uninstall
```

---

## Updates

- you can check your current version with `sys version`
- you can check the latest available version with `sys version-latest`
- if you see a newer version available , use the `sys update` command to update your software

> [!WARNING]
> reinstalling the app by yourself to update without using the `sys update` command will lead to your `~/.config/sysinfo/config.json` being wiped

---

> [!TIP]
> **Security conscious?** You can review the installer script [here](https://raw.githubusercontent.com/quantumvoid0/sysinfo/refs/heads/main/setup.sh) before running it.

