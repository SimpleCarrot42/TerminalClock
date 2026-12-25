<div align="center">

# 🕒 TerminalClock

**A minimal terminal clock with a live, color-coded CPU and RAM monitor.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Textual](https://img.shields.io/badge/Textual-TUI-1F2937?style=for-the-badge)
![psutil](https://img.shields.io/badge/psutil-metrics-2EA043?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

</div>

A terminal UI built with [Textual](https://textual.textualize.io/) that shows the current time in large bold digits and keeps an eye on system load.

<p align="center">
  <img width="1920" height="1048" alt="TerminalClock screenshot" src="https://github.com/user-attachments/assets/46cdd18c-dd0c-4b0f-a1c4-4f40d4e0ee18" />
</p>

## ✨ Features

- Large live clock (`HH:MM:SS`)
- CPU and RAM usage percentages, refreshed every second
- Color-coded load: white under 15%, green under 45%, orange under 85%, red at 85% and above
- Press `q` to quit

## 🚀 Setup

### 1. Clone the repository

```sh
git clone https://github.com/SimpleCarrot42/TerminalClock.git
cd TerminalClock
```

### 2. Install dependencies

```sh
pip install textual psutil
```

### 3. Run it

```sh
python clock.py
```

## ⚙️ Customization

The color thresholds live in `color_for_percent()` in `clock.py`; edit the percentages or color names there to match your preferences.

## 📄 License

MIT — see [LICENSE](LICENSE).
