# Live streaming toolkit

Python and OBS, private code. On-screen chat, donation alerts read aloud in Thai, and a scene switcher that follows the window I'm using.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/streaming-architecture-dark.png">
  <img alt="Chat, donations, the window in use and my voice go through a Python bridge to what viewers see" src="../images/streaming-architecture-light.png">
</picture>

## On screen

![On-screen chat and a donation alert with sample messages](../images/streaming-program.png)

## Workflow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/streaming-workflow-dark.png">
  <img alt="What happens when someone donates and when I switch windows" src="../images/streaming-workflow-light.png">
</picture>

## Code

![The code that decides which scene viewers see](../images/streaming-code.png)

<details>
<summary>Copy this code</summary>

```python
def _fills_monitor(hwnd) -> bool:
    r = wt.RECT()
    if not user32.GetWindowRect(hwnd, ctypes.byref(r)):
        return False
    mon = user32.MonitorFromWindow(hwnd, 2)  # MONITOR_DEFAULTTONEAREST
    mi = _MONITORINFO()
    mi.cbSize = ctypes.sizeof(_MONITORINFO)
    if not user32.GetMonitorInfoW(mon, ctypes.byref(mi)):
        return False
    m = mi.rcMonitor
    return r.left <= m.left and r.top <= m.top and r.right >= m.right and r.bottom >= m.bottom


def classify(fg: dict | None, cfg: dict) -> str:
    """'ignore' (OBS, nothing focused, the desktop shell while alt-tabbing), 'game', 'browser' or 'other'."""
    if not fg:
        return "ignore"
    exe = fg["exe"].lower()
    if exe in cfg["ignore_exes"] or fg["cls"] in cfg["ignore_classes"]:
        return "ignore"
    if exe in cfg["game_exes"]:
        return "game"
    if exe in cfg["browser_exes"]:
        return "browser"
    if fg.get("fills_monitor") and fg["cls"] not in ("Progman", "WorkerW"):
        return "game"  # borderless or fullscreen game (the "other games" scene)
    return "other"


def target_scene(kind: str, revealed: bool, home: str, cfg: dict) -> str | None:
    if kind == "ignore":
        return home if revealed else None  # Ctrl+Alt+C in OBS: take the cover off
    if kind == "game":
        return home
    if revealed:
        return cfg["browser_scene"]  # the focused window itself, full screen
    return cfg["cover_scene"]
```

</details>

[Back to my profile](https://github.com/BananaSpaGetti)
