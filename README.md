# scrnShot releases

![scrnShot: select a region, then copy, save or edit the screenshot](scrnShot-hero.png)

Builds of **scrnShot**, a small screenshot tool for Windows 10 and 11 by Marek Veselý. This repository holds only the
released files, no source code.

## Download

Get `scrnShot.exe` from the [latest release](https://github.com/marktvark/scrnshot-releases/releases/latest), run it
and choose **Install**. No admin rights are needed. It needs the
[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0).

Windows may warn that the file isn't commonly downloaded (it isn't code-signed): choose **More info → Run anyway**.

## Usage

scrnShot runs as an icon next to the clock. Left-click it to capture a region, right-click it for the menu and Settings.

| Action | Default hotkey |
|---|---|
| Capture region | PrtSc |
| Capture last region | Shift+PrtSc |
| Capture active window | Alt+PrtSc |
| Capture window (pick with mouse) | Ctrl+Alt+PrtSc |
| Capture full screen (current monitor) | Ctrl+PrtSc |
| Capture all monitors | Ctrl+Shift+PrtSc |

You can change the hotkeys in **Settings**. If another app already uses one of them, scrnShot tells you which.

After a capture, a menu opens at the mouse pointer: open the screenshot in the editor, copy it, save it or open it in
another app. Closing the menu throws the screenshot away.

### While selecting a region

Drag with the mouse, or use the keyboard:

| Key | Action |
|---|---|
| Arrow keys | Move by 1 pixel (with Ctrl by 10) |
| Enter | Set the first corner, then finish |
| Shift (hold) | Move in one direction only |
| Space | Switch between a region and a window |
| Z | Magnifier on or off |
| C | Copy the color under the pointer (`#RRGGBB`) |
| Esc, right-click | Cancel |

### In the editor

| Shortcut | Action |
|---|---|
| Ctrl+R | Crop |
| Ctrl+D | Add a shadow |
| Ctrl+B | Add a border |
| Ctrl+Z | Undo |
| Ctrl+C | Copy to the clipboard |
| Ctrl+S | Save as PNG |
| Ctrl+Shift+S | Save as… |
| Ctrl+scroll, Ctrl+0 | Zoom, back to 100 % |
| Esc | Close |

### In Explorer

Right-click an image and choose **Open in scrnShot** or **Add shadow (scrnShot)**. On Windows 11 they are under **Show
more options**. With several images selected, the shadow is added to all of them and the originals go to the Recycle Bin
(on drives without one they stay next to the new images).

## Updates

The installed scrnShot looks for a new release here, downloads it in the background and offers **Restart to update**.
Nothing is installed without your click. Every [release](https://github.com/marktvark/scrnshot-releases/releases)
says what it brings. Every release's `latest.yml` is signed with the author's key, and scrnShot
ignores a release without a valid signature.
