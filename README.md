# Muni Calculator (Blood)

A notepad-style calculator written in [Blood](https://github.com/anomalyco/blood), with exact base-10 `Decimal` arithmetic (`pkg/decimal`), a shared core engine, and three frontends:

- **`core/` (`muni`)** — Pure Blood expression parser, unit/currency/percentage evaluator, result formatter, syntax highlighter, `*` → `×` auto-formatter, and multi-tab document model.
- **`cli/` (`muni_cli`)** — Command-line evaluator for plain-text UTF-8 files, stdin, or `-e` expressions (aligned notepad output, `--results-only`, `--total`, `--color`).
- **`tui/` (`muni_tui`)** — Full-screen interactive terminal notepad (`pkg/tui`) with split editor & live results sidebar, syntax highlighting, clickable results & `Total` (OSC 52 clipboard), tabs (`Ctrl+T`), and UTF-8 file save (`Ctrl+S`).
- **`gui/` (`muni_gui`)** — Native GPU desktop app (`pkg/ui` + `pkg/ui/app`) for macOS, Linux, and Windows with tabbed documents (`⌘T` / `Ctrl+T`), split editor & aligned tabular-mono results sidebar, syntax highlighting, click-to-copy via native system pasteboard, and bottom running `Total` bar.

## Quick Start

```sh
# Check, test, and lint the whole workspace
blood check
blood test
blood lint

# CLI mode: evaluate the built-in sample note with syntax highlighting
blood run muni_cli.main -- --sample --color

# CLI mode: evaluate a file or inline expression
blood run muni_cli.main -- -e $'hourly rate = $45\nhours worked = 8\nhourly rate * hours worked'

# Interactive Terminal UI (macOS & Linux)
blood run muni_tui.main -- [file1.txt file2.txt]

# Native Desktop GUI (macOS with Xcode CLT 16.3+, or Linux with Vulkan + wgpu-native v29)
blood run muni_gui.main -- [file1.txt file2.txt]
```

## Build Standalone Binaries

```sh
blood build muni_cli.main -o dist/muni-cli
blood build muni_tui.main -o dist/muni-tui
blood build muni_gui.main -o dist/muni-gui
```
