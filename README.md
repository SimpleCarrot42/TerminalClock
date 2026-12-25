# TerminalClock

A minimal terminal clock with a live CPU and RAM monitor, built with [Textual](https://textual.textualize.io/) and [psutil](https://github.com/giampaolo/psutil).

![Python](https://img.shields.io/badge/Python-202020?style=flat-square&logo=python&logoColor=white)
![Textual](https://img.shields.io/badge/Textual-TUI-202020?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-202020?style=flat-square)

<p align="center">
  <img width="860" alt="TerminalClock screenshot" src="https://github.com/user-attachments/assets/46cdd18c-dd0c-4b0f-a1c4-4f40d4e0ee18" />
</p>

## Features

- Large live clock (`HH:MM:SS`)
- CPU and RAM usage percentages, refreshed every second
- Color-coded load: white under 15%, green under 45%, orange under 85%, red at 85% and above
- Press `q` to quit

## Setup

```sh
git clone https://github.com/SimpleCarrot42/TerminalClock.git
cd TerminalClock
pip install textual psutil
python clock.py
```

## Customization

The color thresholds live in `color_for_percent()` in `clock.py`; edit the percentages or color names there to match your preferences.

## License

MIT — see [LICENSE](LICENSE).
