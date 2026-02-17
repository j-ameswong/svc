# svc

A terminal UI for managing systemd services. Built as a student project and my first experiment with vibe coding — using AI-assisted development (Claude Code) to go from idea to working TUI in a single session.

This is a learning project that gave me hands-on experience with systemd, terminal interfaces, and the process of directing an AI to build something useful.

## Demo

```
 svc — systemd service manager [system]
 /i Filter │ j/k ↑↓ │ g/G Top/Btm │ ^U/^D Half-pg │ l/Enter Select │ Tab Usr/Sys │ ^A All │ q Quit
 > bluetooth  (2/147)
 ● bluetooth.service                       (running)      Bluetooth service
 ○ bluetooth-mesh.service                  (dead)         Bluetooth Mesh service
```

## Features

- **Fuzzy search** — type to filter services by name, ranked by match quality
- **Vim-style navigation** — `j`/`k`, `g`/`G`, `Ctrl+U`/`Ctrl+D`, and arrow keys
- **Modal input** — normal mode for navigation, insert mode (`/` or `i`) for filtering
- **Service actions** — start, stop, restart, enable, disable, reload from a single menu
- **Journal viewer** — scrollable log viewer with follow mode (`f`) for live tailing
- **User/system toggle** — `Tab` switches between `--user` and system services
- **Zero dependencies** — Python 3 standard library only (`curses`, `subprocess`, `argparse`)

## Installation

```bash
# Clone and run — no pip install, no virtualenv
git clone https://github.com/j-ameswong/svc.git
cd ez-systemctl
chmod +x svc
./svc
```

### Options

```
./svc              # system services (active only)

# Toggleable from within the app
./svc --user       # user services
./svc --all        # include inactive services
```

## Controls

### Service list (normal mode)

| Key              | Action                          |
|------------------|---------------------------------|
| `j`/`k`, arrows  | Navigate up/down               |
| `g`/`G`          | Jump to top/bottom             |
| `Ctrl+U`/`Ctrl+D`| Half-page up/down             |
| `PgUp`/`PgDn`    | Full page up/down             |
| `l`, `Enter`     | Select service (action menu)   |
| `/` or `i`       | Enter filter mode              |
| `Tab`            | Toggle user/system services    |
| `Ctrl+A`         | Toggle showing inactive services|
| `q`              | Quit                           |

### Filter mode (insert)

| Key              | Action                          |
|------------------|---------------------------------|
| Type             | Fuzzy filter services           |
| `Esc`            | Back to normal mode             |
| `Backspace`      | Delete character (or exit if empty) |

### Action menu

| Key              | Action                          |
|------------------|---------------------------------|
| `s`/`S`          | Start / Stop                   |
| `r`/`R`          | Restart / Reload               |
| `e`/`d`          | Enable / Disable               |
| `j`              | Open journal viewer            |
| `l`, `Enter`     | Open journal viewer            |
| `h`/`q`, `Esc`   | Back to service list           |

### Journal viewer

| Key              | Action                          |
|------------------|---------------------------------|
| `j`/`k`, arrows  | Scroll line by line            |
| `g`/`G`          | Jump to top/bottom             |
| `Ctrl+U`/`Ctrl+D`| Half-page up/down             |
| `f`              | Toggle follow mode (live tail) |
| `h`/`q`, `Esc`   | Back to action menu            |

## Technical Decisions

A few choices I made (or approved) during development and why:

- **Python `curses` over Textual/Rich** — I wanted to understand how terminal UIs actually work at a low level rather than hiding behind a framework. `curses` is the standard library's direct interface to the terminal, which meant learning about screen buffers, colour pairs, and input handling from scratch.

- **Single-file architecture** — The entire app is one file (`svc`). For a ~600 line tool this keeps things simple: no package structure, no imports between modules, easy to read top-to-bottom. It would need splitting up if it grew significantly, but for this scope it's the right call.

- **Vim-style modal input** — Separating navigation mode from filter/insert mode avoids the problem of every keypress needing modifier keys. It also made the implementation cleaner: each mode has its own input handler with no ambiguity about what a keypress means.

- **Shelling out to `systemctl`/`journalctl`** — Rather than using D-Bus bindings (`pydbus`, `dasbus`), I call the CLI tools directly via `subprocess`. This means zero external dependencies and the output matches what users already see in their terminal. The trade-off is parsing text output, but `systemctl` has `--no-legend --plain` flags that make this straightforward.

- **Fuzzy matching with scoring** — Instead of simple substring matching, the filter uses a character-by-character fuzzy algorithm that scores matches based on character clustering and word boundary alignment. This means typing `bt` finds `bluetooth.service` before `dbus-org.bluez.service`.

## What I Learned

- **systemd internals** — How units, targets, and service lifecycles work. The difference between `enable` (symlink into a target's `.wants/` directory) and `start` (activate now). How `--user` services run in a separate instance per login session.

- **curses programming** — Terminal colour pairs, the `addnstr` boundary guard pattern (the bottom-right cell write error is a real thing), non-blocking input with `timeout()`, and why you need `curses.wrapper()` to restore terminal state on crash.

- **TUI design patterns** — Modal input handling, scroll offset management, the relationship between data (service list), view (visible window), and selection state. How follow mode in log viewers works (periodic refresh + auto-scroll).

- **Directing AI effectively** — Vibe coding isn't "type a prompt and accept everything." The useful skill is breaking a feature into specific, implementable steps and reviewing whether the generated code actually does what you described. I planned the architecture, chose the interaction patterns, and iterated on the details. The AI wrote the code faster than I could have, but the design decisions were mine.

## What I'd Do Differently

- **Add tests** — The fuzzy scoring function and service list parsing are pure functions that are easy to unit test. I skipped this because of the experimental nature of the project, but for anything I'd maintain long-term, tests would come first.

- **Error handling for missing tools** — The app assumes `systemctl` and `journalctl` exist. A friendlier approach would detect non-systemd systems and exit with a clear message instead of a traceback.

- **Configurable log line count** — The journal viewer fetches 100 lines. A flag or runtime option to adjust this would be useful for services with verbose logging.

- **Search within journal logs** — The viewer supports scrolling but not searching. Adding `/` search in the journal viewer (like `less`) would make it much more practical for debugging.

## Learning Resources

These are resources for understanding the technologies this project is built on:

### systemd & service management
- [DigitalOcean — How To Use systemctl to Manage Systemd Services and Units](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units) — Practical, hands-on guide to `systemctl`

### Python curses & TUI development
- [Python docs — Curses Programming with Python](https://docs.python.org/3/howto/curses.html) — Official tutorial covering windows, input, and colour
- [DevDungeon — Curses Programming in Python](https://www.devdungeon.com/content/curses-programming-python) — Practical examples and patterns
- [awesome-tuis](https://github.com/rothgar/awesome-tuis) — Curated list of TUI projects for inspiration

## Built With

This project was built using [Claude Code](https://claude.ai/claude-code) (Anthropic's CLI coding agent). I directed the architecture, interaction design, and feature decisions; Claude generated the implementation. Every commit in the git history reflects a feature I planned and reviewed — the AI was the typist, not the architect.

## License

MIT
