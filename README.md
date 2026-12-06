<div align="center">

# ⛩️ .dotfiles

_A modular, aesthetic, and portable development environment for WSL Ubuntu, Arch Linux, and Windows._

[![OS](https://img.shields.io/badge/OS-WSL2%20%7C%20Arch%20Linux%20%7C%20Windows-blueviolet?style=flat-square)]()
[![Theme](https://img.shields.io/badge/Theme-Catppuccin-flair?style=flat-square&color=catppuccin)]()
[![Shell](https://img.shields.io/badge/Shell-Bash%20%2B%20Starship-brightgreen?style=flat-square)]()

</div>

---

## 🗂️ Repository Structure

```text
.dotfiles/
├── install.sh               # Root interactive setup menu
├── README.md                # Documentation
│
├── wsl-ubuntu/              # WSL Ubuntu Development Environment
│   ├── install.sh           # Standalone WSL installer
│   ├── .bashrc              # Custom Bash config & integrations
│   └── fastfetch/
│       ├── config.jsonc     # Kanji box-layout system fetch
│       └── custom.gif       # Anifetch wide-symbol animation
│
├── archlinux/               # Arch Linux Environment (Hyprland / Nvim / Waybar)
│   ├── install.sh           # Standalone Arch symlink installer
│   ├── hypr/
│   ├── nvim/
│   └── waybar/
│
└── windows/                 # Windows Host Environment
    ├── install.sh           # Standalone Windows config synchronizer
    ├── vscode/
    └── powershell/
```
