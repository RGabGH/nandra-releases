<p align="center">
  <img src="assets/nandra-mascot.svg" alt="Nandra, the PLC assistant" width="170" />
</p>

<h1 align="center">Nandra</h1>

<p align="center">
  <b>AI assistant for Omron Sysmac Studio</b><br/>
  Describe the change, Nandra writes it into your project: Ladder, ST, variables, NA HMI pages and alarms.<br/>
  In collaboration with Claude Code, with a preview before anything is saved.
</p>

<p align="center">
  <a href="https://github.com/RGabGH/nandra-releases/releases/latest/download/Nandra-Setup.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/RGabGH/nandra-releases/releases/latest">What's new</a>
  &nbsp;·&nbsp;
  <a href="https://www.nandra-ai.com">Website</a>
</p>

<p align="center">
  <a href="https://github.com/RGabGH/nandra-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/RGabGH/nandra-releases?label=latest&color=1f6feb" /></a>
  <img alt="Windows" src="https://img.shields.io/badge/platform-Windows-1f6feb" />
  <img alt="Requires Claude Code" src="https://img.shields.io/badge/requires-Claude%20Code-d97757" />
</p>

---

Nandra lets Omron NJ/NX PLC and NA HMI programmers change Sysmac Studio projects by talking to Claude. Ask in plain
words for a new rung, variable declarations, an HMI page or an alarm: Nandra reads the project, prepares the change on
a copy and shows it to you before writing anything.

This repository hosts the **Windows installer** and the **release notes**. The source code is not public.

## See it at work

One request, *"Add a low oil level alarm: new input OIL_LOW, alarm active after 2 s, reset with PB_RESET like the
others, HMI alarm text in Italian, English and Turkish"*. Nandra finds a free input, adds the rung next to the other
alarms, writes the HMI texts in three languages and tells you what to check. Nothing is written yet: the change waits
in the right panel for **Apply** or **Discard**.

<p align="center">
  <img src="assets/screenshot-chat.png" alt="Nandra chat: the request, the steps on the project, the answer and the change waiting for Apply" width="900" />
</p>

Before applying, the change preview shows exactly what changes, in Sysmac terms: variables added and removed, the new
rung, the HMI alarm.

<p align="center">
  <img src="assets/screenshot-preview.png" alt="Change preview: global variables, the new rung in section Allarmi and the changed HMI alarm" width="900" />
</p>

## Download

**[Download Nandra for Windows](https://github.com/RGabGH/nandra-releases/releases/latest/download/Nandra-Setup.exe)**
(latest version)

Older versions are under [Releases](https://github.com/RGabGH/nandra-releases/releases). What changed in each version
is listed in [CHANGELOG.md](CHANGELOG.md).

## What it does

- **Understands the project**: structure, tasks, programs, POUs, where a variable is used, which alarms fire, with exact
  references such as `Program0/Alarms#33`.
- **Ladder and ST**: adds and edits rungs, sections and ST programs, declares variables, reuses your function blocks.
- **NA HMI pages**: creates and edits pages, buttons, fields and lamps.
- **Alarms and texts**: HMI alarms, multilingual texts and their translations.
- **Works from your files**: attach an I/O list, a spec or a list of alarm texts (Excel, CSV, text) and ask for the
  variables or the alarms of every row. Repetitive work is done on all the rows, not on a sample.
- **Follows your rules**: write your team's standards once (*System rules*) and the choices of each project
  (*Project rules*); Nandra applies them to every request.
- **Shows the work**: while it works you see what it is doing and every step on the project; the answer appears as it
  is written.
- **Preview, checks and backups**: every change is shown before it is written, checked for consistency, and the project
  is backed up before every write. Nothing is written if Sysmac Studio saved the project in the meantime.

The app is in English; you can write your requests in your own language.

## Requirements

- Windows 10 or 11 (64-bit).
- [Claude Code](https://claude.com/claude-code) installed and signed in, with a Claude account that includes Claude
  Code (not included in the Nandra license). The app checks it at the first start.
- Sysmac Studio is **not** required on the same PC: you can open a `.smc2` archive instead. To rebuild the project and
  transfer it to the PLC you still need Sysmac Studio, on any PC.

## Install

1. Download `Nandra-Setup.exe` from the link above.
2. Run it. The installer is per-user and needs no administrator rights.
   The installer is not yet code-signed, so Windows SmartScreen may show "Windows protected your PC": click
   **More info › Run anyway**.
3. Start **Nandra** from the Start menu. A console window (the local server) and your browser open; closing the
   console window stops the app.

To update, download and run the new installer: your settings, chats and rules (`%LOCALAPPDATA%\nandra`) are kept. To
uninstall, use **Settings › Apps** in Windows.

## License

Installing Nandra is free, and reading and explaining projects is free. Changing projects needs a license, one per PC.

To get a license, write to **[support@nandra-ai.com](mailto:support@nandra-ai.com?subject=Nandra%20-%20License)**:
you receive the key by email, then activate it in the app from the **MCP** badge in the side bar. More PCs or a whole
company? Ask for a quote at the same address.

- [Terms of Service](https://www.nandra-ai.com/terms.html)
- [Privacy Policy](https://www.nandra-ai.com/privacy.html)
- [Refund Policy](https://www.nandra-ai.com/refund.html)

## Privacy

Nandra runs locally. Your project files stay on your PC: Claude only receives the parts of the project it needs, through
your own Claude Code. Neither the app nor the license server receives your project files.

## Support

Write to [support@nandra-ai.com](mailto:support@nandra-ai.com), or open an
[issue](https://github.com/RGabGH/nandra-releases/issues) for bugs (please never attach customer projects or license
keys to a public issue).

---

<sub>
© 2026 Shanghai Zhongying Network Technology Co., Ltd.
Sysmac and Sysmac Studio are trademarks of OMRON Corporation. Nandra is an independent product, not affiliated with or
endorsed by OMRON. Claude is a trademark of Anthropic.
</sub>
