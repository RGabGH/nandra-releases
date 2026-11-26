# Nandra · AI assistant for Omron Sysmac Studio

Nandra lets Omron NJ/NX PLC and NA HMI programmers change Sysmac Studio projects by talking to Claude. Ask in plain
words for a new rung, variable declarations, an HMI page or an alarm: Nandra reads the project, prepares the change on
a copy and shows it to you before writing anything.

This repository hosts the **Windows installer** and the **release notes**. The source code is not public.

Website: https://white-bay-0e2cdd403.3.azurestaticapps.net

## Download

**[Download Nandra for Windows](https://github.com/RGabGH/nandra-releases/releases/latest/download/Nandra-Setup.exe)**
(latest version)

Older versions are under [Releases](https://github.com/RGabGH/nandra-releases/releases). What changed in each version
is listed in [CHANGELOG.md](CHANGELOG.md).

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

To update, download and run the new installer: your settings and data (`%LOCALAPPDATA%\nandra`) are kept. To uninstall,
use **Settings › Apps** in Windows.

## What it does

- **Understands the project**: structure, tasks, programs, POUs, where a variable is used, which alarms fire, with exact
  references such as `Program0/Alarms#33`.
- **Ladder and ST**: adds and edits rungs, sections and ST programs, declares variables, reuses your function blocks.
- **NA HMI pages**: creates and edits pages, buttons, fields and lamps, with a preview drawn as in Sysmac.
- **Alarms and texts**: HMI alarms, multilingual texts and their translations.
- **Preview, checks and backups**: every change is shown before it is written, checked for consistency, and the project
  is backed up before every write. Nothing is written if Sysmac Studio saved the project in the meantime.

The app interface is in Italian for now; you can write your requests in English.

## License and pricing

Installing Nandra is free, and reading and explaining projects is free. Changing projects needs a license (one per
PC), bought from inside the app: open the license card in the side bar and pick a monthly or yearly plan. Orders are
processed by Paddle.com, our merchant of record.

- [Terms of Service](https://white-bay-0e2cdd403.3.azurestaticapps.net/terms.html)
- [Privacy Policy](https://white-bay-0e2cdd403.3.azurestaticapps.net/privacy.html)
- [Refund Policy](https://white-bay-0e2cdd403.3.azurestaticapps.net/refund.html)

## Privacy

Nandra runs locally. Your project files stay on your PC: Claude only receives the parts of the project it needs, through
your own Claude Code. Neither the app nor the license server receives your project files.

## Support

Write to [gabriraf@gmail.com](mailto:gabriraf@gmail.com), or open an
[issue](https://github.com/RGabGH/nandra-releases/issues) for bugs (please never attach customer projects or license
keys to a public issue).

---

© 2026 Shanghai Zhongying Network Technology Co., Ltd.
Sysmac and Sysmac Studio are trademarks of OMRON Corporation. Nandra is an independent product, not affiliated with or
endorsed by OMRON. Claude is a trademark of Anthropic.
