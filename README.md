# Daily Scripts Collection

This repository contains scripts I use daily to simplify and automate repetitive or complex command-line tasks. My philosophy:
**If I have to type a complex command more than three times, or overwrite a default configuration more than once, I write a script for it.**

## Contents

Below is a list of scripts currently included in this repository:

### `conky`
Launches Conky on the right edge of the rightmost monitor, dynamically calculating the position using `xrandr`.
- Kills any running Conky instance before launching.
- Allows manual override for debugging.
- Automatically updates the `gap_x` parameter in the Conky config for multi-monitor setups.

**Prerequisites:**
- `conky` must be installed on your system.

### `md2pdf`
Converts Markdown files to PDF using Pandoc, with support for multiple PDF engines.
- Usage: `md2pdf <input.md> [-w] [-o output.pdf] [-e engine]`
- Options for overwriting, custom output filename, and engine selection (`pdflatex`, `xelatex`, `lualatex`, `wkhtmltopdf`, `weasyprint`, `typst`).
- Includes a help system for available engines and usage examples.

**Prerequisites:**
- `pandoc` must be installed.
- For LaTeX-based engines: `texlive-latex-base` and `texlive-latex-extra` must be installed.

## Usage

I recommend placing these scripts in your `~/bin` directory and adding it to the beginning of your `$PATH`:

```bash
export PATH="$HOME/bin:$PATH"
```

This allows you to override system commands (e.g., your own `conky` script) and ensures your custom scripts take precedence.

## Philosophy

- **Automate the tedious:** If a command is complex or repeated, make a script.
- **Override defaults:** If you need to change a system configuration more than once, script it.
- **Keep it simple:** Scripts are designed to be easy to use, modify, and extend.

## Contributing

Feel free to fork, submit pull requests, or suggest improvements.
If you have a script that makes your life easier, consider sharing it here!
