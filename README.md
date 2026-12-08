<p align="center"><img src="build/rmo-1024.png" width="120" alt="RMO logo"></p>

# BF2 SERVER OVERLAY v1.4

Always-on-top popup showing live Battlefield 2 server info from [bf2hub.com](https://www.bf2hub.com) — see who's playing without alt-tabbing to a browser.

![screenshot](docs/screenshot.png)

## What it shows

- **UNRANKED · DOGFIGHT** — CONDORITO DOGFIGHT first, then the deranked dogfight servers and the heli 2v2 servers, shown only while someone is on them (name + BF2Hub's own player count, so bots and filler names never count; hover to see every name)
- **RANKED · POPULATED** — every ranked server with players, busiest first: name, players (e.g. 34/64), current map
- **FIND PLAYER** — type all or part of a nickname (2+ letters) and it lists every matching pilot online on BF2Hub with the server they're on and its player count. Case, clan tags, spaces and symbols don't matter (`ace pilot` finds `[ABC]Ace_Pilot7`). It reads every populated ranked and unranked server, leaves AI bots out, and shows names without a BF2Hub account in grey italics. Hover a result to see that server's teams
- **Hover any server** — a panel pops up beside the overlay (whichever side has room) listing the players on both teams, live from that server's page; idle/placeholder entries shown dimmed
- Auto-refreshes every 30 seconds, with a countdown and a manual refresh button

## Install (Windows)

1. Download **BF2-SERVER-OVERLAY-Setup-1.4.exe** from [Releases](../../releases)
2. Run it. First run installs the app to `%LOCALAPPDATA%\Programs\BF2 Server Overlay` and creates a Desktop shortcut, then opens the overlay.

> Windows SmartScreen will warn because the exe is unsigned — click **More info → Run anyway**. No Python or anything else needed; the exe is fully self-contained.

## Use

- Drag it anywhere by the title bar — it remembers its position
- `⟳` = refresh now · `✕` or `Esc` = close (`Esc` inside the search box just clears it)
- `logs` (bottom right) opens the folder with `usage.log` and `crash.log`; they stay on your PC
- Stays on top of other windows (shows over BF2 in windowed/borderless mode)
- Single-instance: launching it again just focuses the overlay that's already open

## Run from source

Pure Python 3.12 standard library — no packages, no API keys.

```
python overlay.py                        # the overlay
python overlay.py --once                 # console selftest (prints parsed server data)
python overlay.py --players IP:PORT      # console selftest (prints a server's team lists)
python overlay.py --find NAME            # console player search (all or part of a nickname)
```

Rebuild the exe:

```
python -m PyInstaller --onefile --noconsole --name "BF2 SERVER OVERLAY" --icon "<absolute path>\build\icon.ico" overlay.py
```

## Logo

RMO · Ribby Map Overlay — a dot-matrix R inside a dotted radar ring. Generator and render pipeline in `build/logo-explore/gen.html` + `build/render.cjs`.

---

Made by ribbycag3 - free to share 2026 · MIT license
