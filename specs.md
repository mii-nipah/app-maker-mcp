# AppMaker MCP

## Overview
Basically this is for agents to be able to see and control native applications.

Currently it's only for linux and works only in non-wayland native apps, but other platforms may be supported in the future.

## Plan
Use an isolated fake X11 display.
- Xephyr: visible nested X11 display for live debugging.
  - Uses a software cursor so humans can watch the agent's pointer movement inside the nested display.
- fluxbox: tiny window manager inside the fake display.
- xdotool: mouse/keyboard/window control.
- scrot or ImageMagick import: screenshots.

Validated behavior:
- Apps launched with `DISPLAY=:99` run inside the fake display.
- The fake display does not touch the real KDE/Wayland desktop.
- Screenshots of the fake display work.
- Mouse and keyboard input can be sent into the fake display.
- A raylib .NET app successfully ran inside the fake display.
- Killing `Xephyr :99` safely tears down the fake session and its apps.

Main limitation:
- This backend controls X11-compatible apps, not pure native Wayland-only apps.
- That is acceptable for MVP because many toolkits/apps can be forced into X11 mode:
  - Qt: `QT_QPA_PLATFORM=xcb`
  - GTK: `GDK_BACKEND=x11`
  - Chromium/Electron: `--ozone-platform=x11`

## Ideals
The mcp tool should be well encapsulated and easy to use, the agent should not have to worry about the details of X11 or the fake display, or leaky implementation details.

### Tools
- `appmaker-start`: starts the fake display and window manager, returns the DISPLAY value to use for apps.
- `appmaker-stop`: stops the fake display and all its apps.
- `appmaker-screenshot`: takes a screenshot of the fake display, saves it to a file, and returns image content directly to the MCP client. Optionally paints a synthetic cursor marker into PNG screenshots with `show_cursor=true`; the marker changes style when a mouse button is currently held through AppMaker tools.
- `appmaker-send-keyboard`: sends keyboard input to the fake display.
- `appmaker-send-click`: gradually moves the pointer and sends paced mouse click input to the fake display (requires position and mouse button).
- `appmaker-send-double-click`: gradually moves the pointer and sends a paced double-click.
- `appmaker-send-mouse-down`: gradually moves the pointer and presses a mouse button without releasing it.
- `appmaker-send-mouse-up`: releases a mouse button at the current pointer position.
- `appmaker-send-drag`: drags from one position to another with a held mouse button.
- `appmaker-send-scroll`: moves the pointer and sends mouse wheel scroll events.
- `appmaker-send-move`: gradually sends mouse move input to the fake display (requires position).
- `appmaker-list-windows`: lists visible top-level application windows in the fake display.
- `appmaker-focus-window`: focuses a specific window in the fake display (requires window ID or title).
- `appmaker-kill-window`: kills a specific window in the fake display (requires window ID or title).
- `appmaker-run`: runs a command inside the fake display (sets DISPLAY and runs the command).

All of them should provide the agent with a simple to use interface that's opaque to the underlying X11 implementation. DISPLAY will be an abstract concept that in this case maps directly to X11 display numbers, but could map to a virtual list in case of a future implementation for wayland or even windows/mac.
