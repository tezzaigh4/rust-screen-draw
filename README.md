# Rust Screen Draw

Lightweight screen annotation overlay for Linux GNOME built with Rust, GTK4, and Cairo. Designed to stay smooth and lag-free during screen recording.

**Coder by tezzaigha**

![Rust Screen Draw Preview 1](https://github.com/user-attachments/assets/ee93f039-6df3-4e2f-9297-a72a96c34202)

![Rust Screen Draw Preview 2](https://github.com/user-attachments/assets/3884d372-60fb-4c89-9ef6-f962762b97bd)

## Features (v0.3.0)
- **100% Transparent Overlay** + Whiteboard & Blackboard toggle (`B`)
- **Drawing & Highlighter Tools**: Freehand (`F`), Translucent Highlighter/Stabilo (`S`), Arrow (`A`), Rectangle (`R`), Circle (`O`), Straight Line (`L`)
- **Presentation Tools**: Text Tool (`X`), Auto Step Badges (`N`), & Fading Laser Pointer (`P`)
- **Partial Eraser (`E`)**: Erase specific parts of strokes cleanly without clearing the whole screen
- **Click-Through Mode (`T`)**: Leave annotations on screen while clicking apps underneath (press `Super + D` to resume drawing)
- **Hold `Shift`**: Snap lines/angles and auto-shape freehand circles/squares
- **Bilingual UI**: Instant switch between Indonesian & English (`G`)
- **Auto Global Shortcut**: Automatically binds `Super + D` on GNOME upon installation
- **Show Toolbar** (press `?`) 

## Installation (Debian / Ubuntu)

### Option 1: Install via APT (Cloudsmith)

    curl -1sLf https://dl.cloudsmith.io/public/tezzaigha/screen-draw/setup.deb.sh | sudo -E bash
    sudo apt install rust-screen-draw

### Option 2: Manual .deb Download
Download the latest `.deb` file from the [Releases](https://github.com/tezzaigh4/rust-screen-draw/releases) page, then run:

    sudo apt install ./rust-screen-draw_0.3.0-1_amd64.deb

## Usage
Press **Super + D** anytime to start drawing on your screen, press **H** to toggle the toolbar, and press **?** inside the app for the full shortcut list.
