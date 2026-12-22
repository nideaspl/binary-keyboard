# Binary Keyboard

**Type in binary. Read in text.**

A small Python experiment that turns keyboard input into characters using binary encoding. Enter a sequence of eight `0` and `1` keystrokes, and the program decodes the corresponding character and displays it in the terminal.

## Features

- Captures keyboard events using Python's `keyboard` library.
- Buffers binary input in groups of eight bits (one byte).
- Displays the current bit sequence as you type.
- Converts each completed byte into a character and clears the buffer for the next one.

## Getting Started

### Requirements

- Python 3
- [`keyboard`](https://pypi.org/project/keyboard/)

Windows is the intended environment for keyboard event suppression. The dependency also supports Linux (generally requiring elevated permissions), with experimental macOS support; suppression and compatibility may vary by platform.

### Installation

```bash
git clone https://github.com/nideaspl/binary-keyboard.git
cd binary-keyboard
python -m pip install keyboard
```

### Usage

```bash
python binary.py
```

Press `0` and `1` to enter a binary sequence. After eight bits, the decoded character appears in the terminal alongside its binary representation.

For example, entering `01000001` produces:

```text
Converted: A   Binary Sequence: 01000001
```

> **Note:** The current implementation requests suppression of normal keyboard events while listening. Run it in a controlled environment with an independent way to stop the process (such as an IDE stop button). It prints decoded characters to the terminal rather than inserting them into the active text field.

## Examples

| Binary | Decimal | Character |
| --- | ---: | --- |
| `01000001` | 65 | A |
| `01001000` | 72 | H |
| `01100101` | 101 | e |
| `01101111` | 111 | o |
| `00100000` | 32 | Space |
| `00110001` | 49 | 1 |

To represent **Hello**, enter these five bytes consecutively, without spaces:

```text
01001000 01100101 01101100 01101100 01101111
```

Each character is printed separately.

## How It Works

```text
Keyboard event → 0/1 filter → 8-bit buffer → Integer conversion → chr() → Terminal
```

The program collects key-down events, accepts only binary digits, and converts each complete eight-bit sequence using `int(sequence, 2)` and `chr()`.

Standard ASCII occupies values 0–127. The eight-bit buffer can also represent values 128–255, which Python maps to the corresponding Unicode code points.

## Project Structure

```text
binary-keyboard/
├── binary.py    # Keyboard listener and binary decoder
└── README.md    # Project documentation
```

## Why Binary Keyboard?

This is a playful, minimal exploration of how computers represent characters as numbers, how keyboard events are captured, and how an alternative input method can be constructed from just two keys. It is intended as an educational experiment rather than a production keyboard replacement.

---

Created by [Xinyi Chen](https://github.com/nideaspl).
