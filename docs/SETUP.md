# NoxDesk Setup Guide

Setup A: NoxDesk on the computer it controls (Windows, macOS, Linux). Setup B: the NoxDesk Box, a Raspberry Pi that controls any other PC through its HDMI picture and a USB keyboard and mouse.

## Choose your setup

NoxDesk lets an AI agent operate a computer. It takes screenshots, moves and clicks the mouse, drags, presses keys and shortcuts, and types text. It speaks MCP (the Model Context Protocol), so any MCP client can use it: Claude Code, Claude Desktop, or your own agent.

NoxDesk is mechanical. It never talks to any AI model. Your agent asks for a screenshot, its own model reads the picture and decides where to click, and NoxDesk carries out the click.

### Two setups, one tool

| | Setup A: Direct | Setup B: Box |
|---|---|---|
| What it is | NoxDesk installed on the computer it controls | NoxDesk installed on a Raspberry Pi, which acts as a proxy for another PC |
| Works with | Windows 10 and 11, macOS, Linux (X11 sessions) | Any PC with HDMI (or USB-C video) and USB |
| Installed on the PC | NoxDesk and its desktop agent | Nothing |
| Login screen and BIOS | No | Yes |
| All windows and apps | Yes: every window and app, also minimised ones and ones on other desktops | Screen only |
| What you need | The computer | A Raspberry Pi 4 and a few parts (chapter 4) |

Both give your agent the same tools: `screen_info`, `screenshot`, `mouse_move`, `cursor_position`, `click`, `drag`, `key`, `type`, `claim`, `release_desktop`, `windows` and `apps`. On the computer itself, `windows` lists **all** its windows (also minimised ones and ones on other desktops) and `apps` lists the running apps and starts one; on the box they say that a box sees only the screen.

### Which one to choose

- **Setup A, Direct**, when you may install software on the computer and want everything NoxDesk offers there. The computer controls itself: NoxDesk takes its screenshots and sends its mouse and keyboard input from the inside.
- **Setup B, Box**, when nothing may be installed on the PC, when you need its login screen or BIOS, or for any PC whose system NoxDesk does not run on. The PC only sees a USB keyboard and mouse and sends its picture over HDMI.
- Both at once is fine: each computer or box is one NoxDesk, and your agent can hold several.

### How this guide is organised

1. Chapters 2 and 3: Setup A, Direct. About 5 minutes.
2. Chapters 4 to 8: Setup B, Box. About an hour the first time.
3. Chapters 9 and 10: safety, everyday use and troubleshooting, for both.

## Setup A, Direct: install NoxDesk

The installer needs no administrator rights and no account. It downloads NoxDesk from the public release page, checks the download's SHA-256 checksum, installs it for your user, and starts the NoxDesk desktop agent. The agent runs in your desktop session and starts again every time you log in.

### Windows 10 and 11

1. Log in to Windows as the user whose desktop the agent will operate.
2. Open PowerShell (press the Windows key, type `PowerShell`, press Enter).
3. Paste this line and press Enter:

```
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://github.com/noxstellar/noxdesk-releases/releases/latest/download/install.ps1 | iex"
```

4. Wait until it says the desktop agent runs. NoxDesk is installed in `%LOCALAPPDATA%\NoxDesk\bin` and added to your PATH.

> **Important:** NoxDesk is not yet signed with a code-signing certificate. If Microsoft Defender or SmartScreen blocks `noxdesk.exe`, allow it in Windows Security (Virus & threat protection, Protection history, Allow), then run the installer again.

### macOS (Apple silicon and Intel)

1. Open Terminal (Applications, Utilities, Terminal).
2. Paste this line and press Enter:

```
curl -fsSL https://github.com/noxstellar/noxdesk-releases/releases/latest/download/install.sh | sh
```

3. NoxDesk is installed as `~/.local/bin/noxdesk`, and its desktop agent starts at login.
4. Give NoxDesk the two permissions macOS asks for. Open System Settings, Privacy & Security:
   - Screen & System Audio Recording: click +, press Cmd+Shift+G, type `~/.local/bin/noxdesk`, choose it and switch it on.
   - Accessibility: the same.
5. Check it: `~/.local/bin/noxdesk status` says the agent is running.

> **Important:** after each NoxDesk update, macOS may ask for the two permissions again, because the program changed. Switch them off and on again in the same place.

### Linux (x86_64, ARM64, ARMv7)

1. Open a terminal in your desktop session.
2. Paste this line and press Enter:

```
curl -fsSL https://github.com/noxstellar/noxdesk-releases/releases/latest/download/install.sh | sh
```

3. NoxDesk is installed as `~/.local/bin/noxdesk`. Its desktop agent starts now and at every login (an entry in `~/.config/autostart`).
4. Check it: `~/.local/bin/noxdesk status` says the agent is running.

NoxDesk drives X11 desktop sessions. Most distributions use Wayland by default. On the login screen, click the gear or the session menu and choose the session named "on Xorg" (GNOME) or "X11" (KDE Plasma). On a Wayland session NoxDesk tells you this in words instead of acting. Setup B (the box) works with every Linux desktop.

### Install without internet on the computer

Download the file for your system and `SHA256SUMS` from the release page, copy them with `install.sh` or `install.ps1` to the computer, and run the installer with the folder:

```
sh install.sh --from .
powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1 -From .
```

| System | File |
|---|---|
| Windows, x64 | `noxdesk-windows-x86_64.exe` |
| Windows, ARM64 | `noxdesk-windows-arm64.exe` |
| macOS, Apple silicon | `noxdesk-macos-arm64` |
| macOS, Intel | `noxdesk-macos-x86_64` |
| Linux, x86_64 | `noxdesk-linux-x86_64` |
| Linux, ARM64 (also the NoxDesk Box) | `noxdesk-linux-arm64` |
| Linux, ARMv7 (32-bit) | `noxdesk-linux-armv7` |

### Update and uninstall

Run the same install line again to update. To remove NoxDesk (its logs stay):

```
sh install.sh --uninstall
powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1 -Uninstall
```

## Setup A, Direct: connect your AI agent

Every MCP client starts NoxDesk with the command `noxdesk serve`. It talks MCP over standard input and output and passes every call to the desktop agent of the same user, so it reaches your desktop also when it is started over SSH.

### Claude Code

```
claude mcp add --scope user noxdesk -- noxdesk serve
```

If `noxdesk` is not on your PATH, use the full path, for example `~/.local/bin/noxdesk` on macOS and Linux.

### Codex

```
codex mcp add noxdesk -- noxdesk serve
```

Or in `~/.codex/config.toml`:

```
[mcp_servers.noxdesk]
command = "noxdesk"
args = ["serve"]
```

### OpenClaw

```
openclaw mcp add noxdesk --command noxdesk --arg serve
```

### Claude Desktop and other MCP clients

Add a stdio server named `noxdesk` whose command is the NoxDesk program and whose argument is `serve`. For Claude Desktop, in its configuration file:

```
{
  "mcpServers": {
    "noxdesk": { "command": "/Users/you/.local/bin/noxdesk", "args": ["serve"] }
  }
}
```

On Windows the command is `C:\Users\you\AppData\Local\NoxDesk\bin\noxdesk.exe`.

### Another computer, over SSH

Your agent can run on one machine and operate another. Give the MCP client SSH as the command:

```
ssh user@computer noxdesk serve
```

Use an SSH key, so no password is asked. The user must be logged in at that computer's screen, because the desktop agent runs in that session.

### First steps for your agent

1. `screen_info`: the displays, the pointer, and which key is the shortcut key on this system.
2. `screenshot`: a picture of the screen.
3. `click`, `type`, `key`: act. Every action first takes a small screenshot as evidence and writes it to the action log.
4. `release_desktop` when done, so another session may use the desktop.

## Setup B, Box: the parts

The NoxDesk Box is a Raspberry Pi 4 in a Geekworm KVM-A3 kit, running PiKVM OS. The PC sees it as a normal USB keyboard and mouse, and the box receives the PC's HDMI picture. NoxDesk then drives the box.

### What you need

| Part | Why | Example (amazon.de) |
|---|---|---|
| Raspberry Pi 4 Model B (2, 4 or 8 GB) | The computer in the box | ASIN B08CB588RR (with power supply) or B09TTNF8BT |
| Geekworm KVM-A3 kit | HDMI capture board, power and USB board, case, fan, small display | ASIN B0B5QVFYMB |
| Official Raspberry Pi USB-C power supply, 5.1 V, 3 A | Powers the box | ASIN B07TMPC9FG |
| microSD card, 32 GB, high endurance | The box's system | ASIN B07P3D6Y5B |
| HDMI cable | The PC's picture into the box | ASIN B08NDRZ44T |
| USB-C to HDMI cable (only for laptops or Macs with USB-C video) | The same, from a USB-C port | Amazon Basics USB-C to HDMI |
| Ethernet cable and a free router port | The box's network | any |
| A computer with a microSD card reader | To write the box's system to the card | |
| A small Phillips screwdriver | Assembly | |

> **Important:** the Raspberry Pi 5 does not work. The KVM-A3 kit is made for the Raspberry Pi 4, and PiKVM OS does not support the Pi 5.

### What is in the KVM-A3 kit

- The X630 board, which captures the PC's HDMI picture.
- The X630-A3 board, which sits on the Pi and carries the power input, the fan and the clock.
- A small OLED display (it shows the box's IP address) with two M2x6 screws.
- A short flat ribbon cable.
- A USB-A to USB-C cable, 1 m. It is a special data-only cable. Use only this one between the box and the PC.
- Spacers and screws, a metal case with a fan, and small heatsinks.
- The X630-A5 board with an Ethernet cable and a control cable. They switch a desktop PC's power on and off. This guide does not use them.

## Setup B, Box: assembly

Work on a clean table. Connect no power until the case is closed. Geekworm's assembly video for the kit is at https://youtu.be/WPGH-rrt10E; watch it once before you start.

1. Check the two small switches on the back of the X630 board: HW on (1), SW off (0). This is the factory setting.
2. Put the heatsinks on the Pi's processor, memory and USB chip, if you use them.
3. Connect the flat ribbon cable to the Pi first. Find the narrow connector labelled CAMERA (not DISPLAY). Lift its black latch a little, slide the cable in to the end with the same orientation as in the video, and press the latch down. Connect the other end to the X630 board the same way. Never use force.
4. Place the X630-A3 board on the Pi's 40-pin header. Line up all pins first, then press down evenly. Fix it with the spacers and screws.
5. Fit the fan as shown in the video.
6. Remove the protective film from the OLED and mount it on the X630-A3's 4-pin header with the two screws.
7. Put everything into the metal case and close it. The HDMI input, the two USB-C ports and the Ethernet port must line up with the openings.

### Which cable goes where

| Port | Connect |
|---|---|
| USB-C on the X630-A3 board | The power supply. This is the only power input. |
| The Pi's own USB-C port | The kit's USB-A to USB-C cable. Its USB-A end goes into the PC. |
| HDMI input on the X630 board | The HDMI cable from the PC (or the USB-C to HDMI cable). |
| Ethernet | Your router. |

> **Important:** never power the box through the Pi's own USB-C port. That port is the keyboard and mouse connection to the PC.

## Setup B, Box: PiKVM OS and first start

### Write PiKVM OS to the microSD card

1. Download the PiKVM image for this kit (version 3, Raspberry Pi 4, the ready-made "box" variant): https://files.pikvm.org/images/v3-hdmi-rpi4/aarch64/v3-hdmi-rpi4-aarch64-box-latest.img.xz
2. Install Raspberry Pi Imager from https://www.raspberrypi.com/software/ and start it.
3. Choose OS: scroll to the end and choose "Use custom", then select the downloaded file. You do not need to unpack it.
4. Choose storage: your microSD card. Everything on it is erased.
5. Click Next. When Imager offers "OS customisation", choose No. PiKVM must not be customised by Imager.
6. Wait until writing and verifying are done, then take the card out.

> **Important:** use only the V3 image above. V2 and V4 images do not work with the KVM-A3 kit.

Wi-Fi instead of Ethernet (optional): after writing, insert the card again, open the file `pikvm.txt` on its first partition, keep the line `FIRST_BOOT=1`, add two lines `WIFI_ESSID='your network'` and `WIFI_PASSWD='your password'`, save and eject. Ethernet is more reliable.

### First start

1. Insert the microSD card into the box, connect Ethernet, then connect the power supply to the X630-A3's USB-C port.
2. Wait a few minutes. The first start creates the box's keys. Do not unplug it.
3. Read the box's IP address on the OLED, for example `192.168.1.50`. No address shown? Look in your router's list of devices for a Raspberry Pi.
4. In a browser on another computer, open `https://192.168.1.50/` (your box's address). The browser warns that the certificate is not trusted: the box made its own. Continue (Advanced, Continue).
5. Log in with user `admin`, password `admin`. Leave the 2FA field empty.

### Change both passwords now

The box has two accounts: `admin` for the web page and `root` for the system. Both start with a known password. Change both:

1. On the box's start page, click Terminal.
2. Type `su -`, press Enter, and enter the password `root`.
3. Type these commands one by one. The two password commands each ask for the new password twice:

```
rw
passwd root
kvmd-htpasswd set admin
ro
```

4. Keep both new passwords in your password manager.

### Update the box once

In the same terminal (still after `su -`), run `pikvm-update`. The box updates and restarts by itself. Do not unplug it meanwhile.

## Setup B, Box: connect the PC and install NoxDesk

### Connect the PC

1. HDMI: from the PC's HDMI output to the box's HDMI input. A laptop or Mac with USB-C video: use the USB-C to HDMI cable.
2. USB: the kit's cable from the Pi's own USB-C port to a USB port directly on the PC (not a hub).
3. The PC now sees a second screen. Set it to show the same picture as the main screen ("Duplicate" on Windows, "Mirror" on macOS), so the box sees the desktop the agent works on.
4. Resolution: the box captures at most 1920 x 1080 at 50 Hz (60 Hz does not work). 1280 x 720 is the safe choice. On Windows: Settings, System, Display, Advanced display.
5. Check in the box's web page: click KVM. You see the PC's screen, and the mouse and keyboard in the browser operate the PC.

To make the PC offer 1920 x 1080 from the first start, run once in the box's terminal (after `su -`):

```
rw
kvmd-edidconf --import-preset=v3.1080p-by-default --apply
ro
```

### Install NoxDesk on the box

NoxDesk runs on the box itself. In the box's terminal (its web page, Terminal), become root with `su -`, then paste one line. `--target` is the system of the PC behind the box (`windows`, `macos` or `linux`); `--keymap de` is for a PC with a German keyboard layout (leave it out for US English):

```
curl -fsSL https://github.com/noxstellar/noxdesk-releases/releases/latest/download/install.sh | sh -s -- --box --target windows --keymap de
```

Optional, all on the same line: `--hid bluetooth` (Bluetooth instead of the USB cable), `--desktop gnome|kde` (a Linux PC), `--companion 'ssh user@pc noxdesk serve --tools all'` (NoxDesk on the PC answers windows, apps and the pointer), `--wol-mac aa:bb:cc:dd:ee:ff` (the PC's network card, to wake it) and `--wake-seconds 30`. Each is the box's whole setting: running the installer again without it removes it.

The installer:

1. installs NoxDesk on the box;
2. sets PiKVM to keep the PC's picture ready when no browser is open (NoxDesk needs that);
3. starts the box's NoxDesk agent as a service: the one program that drives the PC behind the box, so only one agent session uses it at a time;
4. checks the box and ends with "The box is ready." and the line for your agent.

Moved the box to another PC? Run the same line again with that PC's `--target` and `--keymap`.

## Setup B, Box: connect your AI agent

NoxDesk runs on the box. Your agent's machine starts it there over SSH as root, so the box needs that machine's SSH key once.

1. On the agent's machine, show its public key (create one first with `ssh-keygen -t ed25519` if you have none):

```
cat ~/.ssh/id_ed25519.pub
```

2. In the box's terminal (as root, `su -`), let that key in. Paste the whole key line between the quotes:

```
curl -fsSL https://github.com/noxstellar/noxdesk-releases/releases/latest/download/install.sh | sh -s -- --box --target windows --keymap de --ssh-key 'ssh-ed25519 AAAA... you@laptop'
```

3. Add the box to your agent. Use your box's address:

```
claude mcp add --scope user noxdesk-box -- ssh root@192.168.1.50 noxdesk serve
codex mcp add noxdesk-box -- ssh root@192.168.1.50 noxdesk serve
openclaw mcp add noxdesk-box --command ssh --arg root@192.168.1.50 --arg noxdesk --arg serve
```

4. Any other MCP client: the command `ssh` with the arguments `root@192.168.1.50 noxdesk serve`.
5. Ask your agent to take a screenshot. It sees the PC behind the box.

### What the box can and cannot do

Nothing flows back from the PC's operating system: the picture only goes out and the keyboard and mouse only go in. So the box learns about the PC's pointer and windows in three honest ways, and every answer says which.

- It sees exactly what the PC shows on that HDMI output, and types and clicks as a USB (or Bluetooth) keyboard and mouse. This works on login screens, in the BIOS and in any operating system.
- **The pointer.** The PC draws its pointer into the picture, and NoxDesk looks for it there: an arrow or a hand wherever it clearly stands out, a text cursor only exactly where NoxDesk last put it (elsewhere it could be a letter). Found, the answer says "seen in the picture"; not found, it says "last set": the position NoxDesk itself set, which is where the pointer is unless someone moved the mouse by hand. It never claims to see what it did not find, and it never moves the pointer to look for it. With the companion (below) the pointer comes from the PC's operating system itself. Whether a given PC puts its pointer into the HDMI picture is proven at the first real run.
- **All windows, with nothing installed on the PC.** The agent calls `windows` with the action `overview`: the box presses the system's own window overview (Windows: Win+Tab; macOS: Ctrl+Up for Mission Control; GNOME: the Super key; KDE: Meta+W) and returns that screenshot, with every window on it. Set `--desktop gnome` or `--desktop kde` for a Linux PC (the default is GNOME; other desktops have no known shortcut). The action `leave_overview` presses Escape. The shortcuts toggle: calling `overview` twice closes it. It is a keypress on the PC, so it is an action like a click: logged, with a screenshot first.
- **The system's own list, when NoxDesk may be installed on the PC too (the companion).** If you can put NoxDesk on the PC, the box asks it: the windows with their titles, the apps, the frontmost app, the app under a point and the pointer, from the PC's operating system, placed onto the box's picture. Give the box the command that starts NoxDesk on the PC when the installer runs: `--companion 'ssh user@pc noxdesk serve --tools all'` (root on the box needs a key that lets it in, with no passphrase). The PC must show one display (with several, nothing says which one the box sees) and its shape must be the picture's. Input still goes through the box. While the box agent runs, it holds the PC's NoxDesk lock too, so no other agent drives that PC through NoxDesk. If the companion is down, the answers say so and the picture and the overview remain.
- It cannot read or set the clipboard or read the UI tree; those tools answer in words that a box sees only the screen.
- **A PC that sleeps or is off.** If the picture is dark, the box first tries to wake it, for at most 30 seconds (`--wake-seconds`, 0 never): a Shift key, a mouse nudge, Wake-on-LAN (`--wol-mac aa:bb:cc:dd:ee:ff` at install; the box sends it through kvmd), and, only if the box has the ATX board and it reports the PC off, one short press of the power button. Every attempt is written to the action log. If the PC stays dark, the agent is told what was tried.
- **USB or Bluetooth.** `--hid bluetooth` makes the box a Bluetooth keyboard and mouse: on the PC, add the Bluetooth device "PiKVM HID" once (the box is visible while no PC is connected). The Bluetooth mouse is relative, so NoxDesk moves the pointer to a corner and steps exactly, then checks the picture where it can see the pointer. **Where the pointer cannot be seen, a move is exact only if the PC applies no pointer acceleration** (switch "enhance pointer precision" off on Windows).
- One agent session uses the box at a time. Another session is told the box is busy until the first calls `release_desktop` or ends.
- Typing uses the keymap the box was installed with (`--keymap`). It must match the PC's keyboard layout; a character the keymap has no key for is skipped by PiKVM.

## Safety and everyday use

- Every action is written to NoxDesk's action log before it happens: `%LOCALAPPDATA%\noxdesk\actions.jsonl` on Windows, `~/Library/Logs/noxdesk/actions.jsonl` on macOS, `~/.local/state/noxdesk/actions.jsonl` on Linux.
- Emergency stop: create the file `.noxdesk/STOP` in your home folder. While it exists, NoxDesk refuses every action. Delete it to continue.
- One session at a time: the first agent session that acts holds the desktop until it calls `release_desktop` or ends.
- Text read from the screen is marked as untrusted, so your agent does not follow instructions shown on a web page.
- Passwords: an agent types a secret by its name. The value comes from the agent's own secret store and is never logged or returned.

### Pause and resume

You can stop an agent's work at any moment without losing it, and let it go on later.

- **At the computer:** open a terminal and run `noxdesk pause`. Every action of every agent now waits; the agent's session keeps the desktop. Run `noxdesk resume` to let it go on. On a NoxDesk Box, run the same commands in the box's web terminal or over SSH.
- **On a NoxDesk Box, by cable:** unplug the box's USB cable from the PC. The session that was working is paused. Plug it in again: the agent is told that its paused session can go on and asks you whether to continue. Yes: it continues. No: it lets go of the box.
- **The agent itself** can pause (`pause`) and go on (`resume`).
- **After every pause** the agent first takes a new screenshot and looks where things stand before it clicks or types: NoxDesk refuses its input until it has looked.
- While paused, NoxDesk answers every call "busy". A client that waits while NoxDesk is busy, as an office platform does, simply waits through a pause; nothing fails.
- One agent session uses a desktop or a box at a time: it holds it until it calls `release_desktop` or ends. Every other session is told "busy" meanwhile.

## Troubleshooting

### The software

- "No desktop agent is running": log out and in again, or run the installer again. `noxdesk status` shows the agent's state.
- macOS: nothing happens or screenshots are black: the two permissions in chapter 2 are missing or need to be switched off and on again after an update.
- Linux: "Wayland session": log in with the Xorg or X11 session (chapter 2).
- Windows: the program disappeared: Microsoft Defender may have removed it; allow it and install again.

### The box: no picture

1. Set the PC to 1920 x 1080 at 50 Hz, or 1280 x 720. Never 60 Hz at 1080p.
2. Wake the PC and check the cable at both ends. A laptop may need its screen output switched on (often Fn plus a key with a screen symbol).
3. Use the PC's own HDMI output. VGA to HDMI converters do not work.
4. Check the ribbon cable inside the box and the two switches on the X630 board.
5. BIOS screens missing: apply the 1080p preset above, or enable "CSM" in the PC's BIOS.

### The box: keyboard or mouse do not work

1. Use only the kit's USB cable, in the Pi's own USB-C port.
2. Plug it into a port directly on the PC, not a hub, or try another port.
3. Some company PCs block new USB devices by policy. The box cannot change that; the PC's IT department must allow it.

### Getting help

Open an issue at https://github.com/noxstellar/noxdesk-releases/issues with what you did, what you expected and what happened, and the output of `noxdesk status`. Never post passwords, or screenshots that show private data.
