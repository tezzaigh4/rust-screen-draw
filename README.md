# Rust Screen Draw

Lightweight screen annotation overlay for Linux GNOME built with Rust, GTK4, and Cairo. Designed to stay smooth and lag-free during screen recording.

**Coder by tezzaigha**

## Features
- 100% Transparent Overlay + Whiteboard & Blackboard toggle (B)
- Drawing Tools: Freehand (F), Arrow (A), Rectangle (R), Circle (O), Straight Line (L)
- Hold Shift: Snap angles & auto-shape freehand circles/squares
- Bilingual UI: Instant switch between Indonesian & English (G)
- Auto Global Shortcut: Super + D on GNOME

## Installation (Debian / Ubuntu)

### Option 1: Install via APT (Cloudsmith)

    curl -1sLf 'https://dl.cloudsmith.io/public/tezzaigha/screen-draw/setup.deb.sh' | sudo -E bash
    sudo apt install rust-screen-draw

### Option 2: Manual .deb Download
Download the latest .deb file from the [Releases](https://github.com/tezzaigh4/rust-screen-draw/releases) page, then run:

    sudo apt install ./rust-screen-draw_0.1.0-1_amd64.deb

## Usage
Press **Super + D** anytime to start drawing on your screen, and press **?** inside the app for the full shortcut list.
