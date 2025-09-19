# 📊 Sysinfo 
*because your system deserves the spotlight. Specs, stats & performance at a glance.*

---

## 😃 Dependencies
- dependencies are as listed below :
  - linux
  - gcc
  - ncurses
  - nerd fonts icons
  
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

