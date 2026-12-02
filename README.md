# Basic Online Okey Game

A real-time 4-player online Turkish Okey desktop game built with **Python**, **PyQt5**, and a multi-threaded **TCP Client–Server** architecture.

## Features

- **4-Player TCP Server (`server.py`)**: Multi-threaded socket server (`127.0.0.1:5555` by default) using newline-delimited JSON messages, thread-safe `GameManager` locking, a 4-player waiting lobby, disconnect handling, and a 60-second turn timeout that auto-draws and auto-discards on inactivity.
- **Complete Okey Rule Engine (`game_logic.py`)**:
  - Standard 106-tile set (4 colors × 1–13 × 2 + 2 fake jokers).
  - Automatic indicator & Okey wildcard calculation (`_compute_okey`).
  - Dealing (15 tiles to the starting player, 14 to others), center draw pile, and left-neighbor discard pile pickup.
  - Recursive hand partition validator (`_validate_hand`, `_can_partition`) supporting valid sets and runs with Okey and fake-joker wildcards.
- **PyQt5 Desktop Client (`client.py`, `style.qss`)**:
  - Login screen, waiting lobby, and top-down green felt game table showing 3 opponents, draw/indicator/discard piles, and an in-game chat panel.
  - 2×11 wooden tile rack (`RackSlot`) with **drag-and-drop** tile reordering/swapping and custom `QPainter`-rendered tiles (`TileButton`).
- **Multi-Client Test Launcher (`main.py`)**: Convenience launcher GUI that spawns multiple independent client windows locally for quick 4-player testing.

## Tech Stack

- **Language**: Python 3.10+ *(uses PEP 604 union type syntax such as `dict | None`)*
- **GUI**: PyQt5 (`5.15.x`) + QSS (`style.qss`)
- **Networking**: Python standard library `socket`, `threading`, `json`

## Project Structure

```text
Basic-Online-Okey-Game/
├── server.py             # Multi-threaded TCP server & turn-timeout monitor
├── client.py             # PyQt5 client GUI & NetworkThread
├── game_logic.py         # 106-tile Okey engine & recursive hand validator
├── protocol.py           # Newline-delimited JSON message builders/parsers
├── config.py             # Network, game rules, timeout, and UI constants
├── main.py               # Local multi-client test launcher
├── style.qss             # Qt stylesheet
└── KURULUM_REHBERI.txt   # Detailed Turkish setup & LAN/VPN guide
```

## Getting Started

### Prerequisites

- Python 3.10+
- PyQt5

### Installation

```bash
git clone https://github.com/CoskunKaan1/Basic-Online-Okey-Game.git
cd Basic-Online-Okey-Game
pip install PyQt5
```

### Running Locally

1. **Start the server:**
   ```bash
   python server.py
   ```
2. **Start 4 clients** (either in 4 terminals or via the test launcher):
   ```bash
   python main.py
   ```
   Click **"YENİ OYUNCU EKLE"** 4 times to open 4 clients, or run `python client.py` directly.
3. Connect to `127.0.0.1` on port `5555` (the game starts automatically once all 4 players join).

### Playing Over LAN / VPN

To accept connections from other machines on a LAN or virtual LAN (e.g., Radmin VPN), update `HOST` in `config.py` (e.g., `0.0.0.0`) and have clients enter the host's IP address on the login screen. See `KURULUM_REHBERI.txt` for Turkish instructions.
