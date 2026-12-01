# NoxDesk

Let any AI model operate a computer. NoxDesk is an MCP server: it takes screenshots, moves and clicks
the mouse, drags, presses keys and shortcuts, types text and sees every window and app, on **Windows, macOS and Linux**. Or plug
the **NoxDesk Box** into any PC and nothing has to be installed on that PC at all.

NoxDesk is mechanical: it never talks to any AI model. Your agent's own model reads the screenshots
and decides what to do; NoxDesk carries it out.

**Website:** https://noxstellar.github.io/noxdesk-releases/ ·
**Setup guide (PDF):** [NoxDesk-Setup-Guide.pdf](https://github.com/noxstellar/noxdesk-releases/releases/latest/download/NoxDesk-Setup-Guide.pdf) ·
**Guide online:** [docs/SETUP.md](docs/SETUP.md)

The compiled programs are published here. The source repository is private.

## Install

No administrator rights and no account. The installer checks the download's SHA-256 against the
release's `SHA256SUMS`, installs NoxDesk for your user and starts its desktop agent at login.

**Windows 10 and 11** (PowerShell):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://github.com/noxstellar/noxdesk-releases/releases/latest/download/install.ps1 | iex"
```

**macOS and Linux** (Terminal):

```sh
curl -fsSL https://github.com/noxstellar/noxdesk-releases/releases/latest/download/install.sh | sh
```

Then add it to your agent: Claude Code, Codex, OpenClaw or any MCP client:

```sh
claude mcp add --scope user noxdesk -- noxdesk serve
codex mcp add noxdesk -- noxdesk serve
openclaw mcp add noxdesk --command noxdesk --arg serve
```

Every step, the NoxDesk Box, and what to do when something does not work: the
[setup guide](https://github.com/noxstellar/noxdesk-releases/releases/latest/download/NoxDesk-Setup-Guide.pdf).

## Downloads

Each [release](https://github.com/noxstellar/noxdesk-releases/releases/latest) holds:

| File | For |
|---|---|
| `noxdesk-windows-x86_64.exe`, `noxdesk-windows-arm64.exe` | Windows 10 and 11 |
| `noxdesk-macos-arm64`, `noxdesk-macos-x86_64` | macOS on Apple silicon, on Intel |
| `noxdesk-linux-x86_64`, `noxdesk-linux-arm64`, `noxdesk-linux-armv7` | Linux, static builds for any distribution (ARM64 also runs on the NoxDesk Box) |
| `install.ps1`, `install.sh` | the installers |
| `SHA256SUMS` | the checksums the installers check |
| `NoxDesk-Setup-Guide.pdf` | the setup guide |

## The NoxDesk Box

A Raspberry Pi 4 in a Geekworm KVM-A3 kit running PiKVM OS. The PC sees a normal USB or Bluetooth keyboard
and mouse; the box receives the PC's HDMI picture, finds the pointer in it, opens the system's window overview
to see every window, and wakes a sleeping PC. It works on login screens and in the BIOS, with any
operating system, and installs nothing on the PC. NoxDesk runs on the box and your agent reaches it
over SSH. Parts and setup: chapters 4 to 8 of the guide.

## Safety, designed in

- Every input action is written to a local action log before it happens.
- A stop file (`~/.noxdesk/STOP`) refuses every action while it exists.
- One agent session holds the desktop at a time.
- Pause and resume: `noxdesk pause` at the computer, or unplugging the box's USB, pauses the agent's session; `noxdesk
  resume`, or plugging in again (the agent asks you first), lets it go on after a fresh screenshot.
- Text read from the screen is marked untrusted.
- Passwords are typed from the caller's own secret store, never logged or returned.
- Screenshots go only to the MCP client that asked for them. NoxDesk calls no service.

## Status of 0.3.4

| Where | State |
|---|---|
| Windows 10 and 11 (ARM64, x64) | In daily use. |
| Linux desktops, X11 (x86_64, ARM64, ARMv7) | New in 0.3.1. Tested on a virtual X11 display. Wayland sessions are not driven yet. |
| macOS (Apple silicon, Intel) | Built and tested in code; its first run on a real screen is next. |
| NoxDesk Box | Tested against a simulated box (USB and Bluetooth, pointer, overview, PC companion, wake); its first run on the hardware is next. |

## License

See [LICENSE](LICENSE). All rights reserved; the licence terms are published with the first public
release.
