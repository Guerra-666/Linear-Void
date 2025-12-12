![Linear Void Logo](./Examples/LinearVoid.png)

![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)
![Style](https://img.shields.io/badge/Style-Minimal%20%2F%20One--Liner-black?style=for-the-badge)
![Platform](https://img.shields.io/badge/OS-Arch_Linux-1793d1?style=for-the-badge&logo=arch-linux&logoColor=white)

> A strict, one-liner layout for Firefox.

**Linear Void** is a CSS customization designed to minimize visual footprint and maximize screen real estate.

While it was crafted on **Arch Linux** to complement tiling window managers (like Hyprland or Sway), it works beautifully on any setup where focus is the priority.

## Screenshots

![Example 1](./Examples/example.png)
_Clean home page with minimal UI_

![Example 2](./Examples/example2.png)
_TypeScript website with adaptive colors_

![Example 3](./Examples/example3.png)
_Vercel website showing seamless integration_

- **Distraction-Free:** Navigation buttons and window controls are hidden to reclaim space. Ideally suited for setups where you control windows via your OS or WM.
- **Dynamic Integration:** Designed to work with adaptive color extensions, allowing the interface to blend seamlessly with the website you are visiting.
- **Typography First:** Metrics are optimized for **JetBrains Mono Nerd Font**, ensuring perfect alignment.
- **Keyboard-Centric:** The layout encourages a workflow that relies less on the mouse and more on keyboard shortcuts, keeping your hands on the home row.

## Requirements

1.  **Firefox** (Obviously).
2.  **Font:** [JetBrains Mono Nerd Font](https://www.nerdfonts.com/font-downloads).
3.  **Extension:** [Adaptive Tab Bar Color](https://addons.mozilla.org/en-US/firefox/addon/adaptive-tab-bar-colour/) (Highly recommended for the transparent/colored effect shown in previews).

## Installation

### 1. Enable Customization

Go to `about:config` in your address bar, search for:
`toolkit.legacyUserProfileCustomizations.stylesheets`
Set it to **`true`**.

### 2. Locate Profile

Go to `about:support` and look for "Profile Folder" (or "Directory"). Click "Open Directory".

### 3. Install the CSS

Inside your profile folder, create a folder named `chrome`. Copy the `userChrome.css` file from this repository into that folder.

```bash
# Assuming you are in the Voidline directory
cp userChrome.css ~/.mozilla/firefox/<your-profile-folder>/chrome/
```

### 4\. Restart

Restart Firefox to see the changes.

## Workflow & Cheat Sheet

Since Voidline hides most UI elements, mastering keyboard shortcuts is essential. Here is a comprehensive list to control Firefox entirely from your keyboard:

### 🟢 Tab Management

| Shortcut             | Action                               |
| :------------------- | :----------------------------------- |
| `Ctrl + T`           | Open new tab                         |
| `Ctrl + W`           | Close current tab                    |
| `Ctrl + Shift + T`   | Reopen last closed tab               |
| `Ctrl + Tab`         | Switch to next tab                   |
| `Ctrl + Shift + Tab` | Switch to previous tab               |
| `Ctrl + PgDn`        | Switch to next tab (Alternative)     |
| `Ctrl + PgUp`        | Switch to previous tab (Alternative) |
| `Ctrl + M`           | Mute/Unmute audio in tab             |

### 🔵 Navigation & Page Control

| Shortcut               | Action                     |
| :--------------------- | :------------------------- |
| `Ctrl + L` / `Alt + D` | Focus Address Bar (URL)    |
| `Alt + Left`           | Go Back                    |
| `Alt + Right`          | Go Forward                 |
| `Alt + Home`           | Go to Home Page            |
| `F5` or `Ctrl + R`     | Reload page                |
| `Ctrl + Shift + R`     | Hard Reload (Bypass cache) |
| `Esc`                  | Stop loading               |
| `Ctrl + F`             | Find in page               |

### 🟡 Zoom & Display

| Shortcut   | Action            |
| :--------- | :---------------- |
| `Ctrl + +` | Zoom In           |
| `Ctrl + -` | Zoom Out          |
| `Ctrl + 0` | Reset Zoom        |
| `F11`      | Toggle Fullscreen |

### 🔴 Windows & Tools

| Shortcut                | Action                 |
| :---------------------- | :--------------------- |
| `Ctrl + N`              | Open New Window        |
| `Ctrl + Shift + P`      | Open Private Window    |
| `Ctrl + J`              | Open Downloads         |
| `Ctrl + H`              | Open History Sidebar   |
| `Ctrl + Shift + A`      | Open Add-ons Manager   |
| `Ctrl + Shift + Delete` | Clear Browsing Data    |
| `Ctrl + Shift + I`      | Toggle Developer Tools |
| `Ctrl + Shift + Q`      | Quit Firefox           |

> **Pro Tip:** Combine this theme with extensions like **Vimium** or **Tridactyl** for a true mouse-less experience.

---

**Made with caffeine and frustration on Arch Linux.**
