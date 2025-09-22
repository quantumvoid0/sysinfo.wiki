# 📊 how to use sysinfo

- if you have any doubts from below , feel free to open an issue or discussion.

---

## ⚙️ sys

```
Usage: sys <arg1> [arg2] [arg3]

Commands: <arg1>
  os       : operating system name
  kernel   : kernel info
  host     : hostname
  uptime   : system uptime
  cpu      : cpu info
  cpucores : number of cpu cores
  cpufreq  : cpu frequency per core
  ram      : ram info
  swap     : swap info
  root     : root partition info
  live     : live info (beta)
  fetch    : fetches sys info (beta)
  time     : time
  date     : date
  shell    : shell name
  term     : terminal name
  ip       : local ip
  bios     : bios info
  system   : system info
  board    : motherboard info
  init     : init system info
  proc     : list all processes
  ping     : check latency
  editor   : editor name (only if $EDITOR var is set)
  lang     : returns LANG var
  language : returns language
  region   : returns region
  encoding : returns encoding
  drives   : drive info
  me       : user info

  update         : update current version to the latest
  version  	 : installed sysinfo version
  version-latest : latest available sysinfo version

Commands: [arg2]
  ram [total/used/left]      : ram info
  swap [total/used/left]     : swap info
  cpu [load]                 : cpu load info
  cpufreq (core number)      : cpu freq by core number
  bios [vendor/version/date] : bios info
  system [family]            : system family info
  board [name]               : motherboard name
  proc [num]                 : list number of processes
  time [12/24]               : time
  date [1/2/3]               : date

Commands: [arg3]
  ram [total/used/left] [val]      : ram info with only values
  swap [total/used/left] [val]     : swap info with only values
  cpu load (core number)           : cpu load info
Examples:
  sys os
  sys swap left val
  sys ram used

```

- in your terminal you can check your system info by starting with `sys` **followed by the command list above**

---

## 🖥️ live

- To open live mode , just type in `sys live` into your terminal
- inside live mode you can see various information.
- use your **⬅️ left and ➡️ right arrow keys** to swtich selection (read the status bar below to see current selection)
- you can move up and down current selection with **⬆️ up and ⬇️ down arrow keys**
- press **`q` to quit**

---

## 🎨 fetch

- **fetch is configured in `~/.config/sysinfo/config.json`**
- you can run you system fetch screen with `sys fetch`

### 📝 fetch configuration
- fetch is configured with same args from `sys` above.
- for example if you want to display your kernel info you'd do `sys kernel` , but here in fetch config you can do so by just adding `kernel` to the command list like so,

```json
{
  "commands": ["kernel"],
}
```
---

> [!IMPORTANT]
>  **The `sys fetch` , `sys proc`, `sys version-latest`, `sys update`, `sys drives` & `sys live` arguments do not work with fetch so dont include it here as it will only break the application** 

---

- lets say you'd like to display your ram usage in value you'd do `sys ram used val` , here in fetch config just do like so,

```json
{
  "commands": ["kernel","ram used val"],
}
```

---

- you can also change the color of the ascii art or try out different ascii art of different OS.
- you can run `sys fetch [os name]` in terminal to open that operating systems ascii.
- run `sys fetch os` to see available operating systems.

- to change the color of the ascii you'd wanna add like so to the config,
```json
{
  "commands": ["kernel","ram used val"],
  "colors": {
    "ascii": "blue",
  }
}
```
- supported colors as of now are : red , green , yellow , blue , magenta , cyan & white.
- you can also use custom icons for the fetch like so,
```json
{
  "commands": ["kernel","ram used val"],
  "colors": {
    "ascii": "blue",
  },
  "icons": {
    "kernel": "",
    "ram used val": ""
}
```

---
