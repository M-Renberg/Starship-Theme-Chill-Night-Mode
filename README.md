# Chill Night - Starship Configuration 🌙

A sleek, Powerline-style [Starship](https://starship.rs/) prompt configuration using the **Chill Night** color palette. It features a clean, multi-segmented design with custom icons for various programming languages and environments.

![Starship Prompt](https://img.shields.io/badge/Prompt-Starship-orange?style=flat-square)
![License-MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

## Features

- **Chill Night Palette:** A custom dark-themed palette with vibrant pastel accents.
- **Powerline segments:** Smooth transitions using Nerd Font glyphs (``, ``, ``).
- **Smart Pathing:** Shows full directory paths with custom folder icons (e.g., for `repos`, `Documents`).
- **Developer Friendly:** Supports Python, Node.js, Rust, Go, C#, and more.
- **Optimized .NET Module:** Uses a custom command to trim long `.NET` preview version strings for a cleaner look.

## 📸 Preview

*Your terminal will look like a seamless bar of colors:*
`[ OS | User ][ Directory ][ Git ][ Python ][ Time ]`

## 🛠️ Installation

### 1. Prerequisites
- **Starship:** Install via `winget install starship` or your preferred package manager.
- **Nerd Fonts:** A Nerd Font is required for the icons. I recommend [Nerd Fonts](https://www.nerdfonts.com/font-downloads).

### 2. Setup Configuration
1. Create the configuration directory if it doesn't exist:
   ```bash
   mkdir -p ~/.config