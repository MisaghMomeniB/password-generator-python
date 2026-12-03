# Python Password Generator

A PyQt5 desktop utility for configurable password generation.

## Requirements

Python 3 and PyQt5; graphical desktop.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/password-generator-python.git
cd password-generator-python
python -m venv .venv
# Activate the environment
pip install PyQt5
python src/main.py
```

## Features and usage

Set length and character preferences, optionally exclude similar characters or select memorable/passphrase modes, then generate a password. The interface provides strength feedback, copy, save and reset actions.

## Project structure

src/main.py — GUI, generation logic and strength estimation; LICENSE — licensing terms.

## Limitations and operational notes

The strength indicator is heuristic, not a security guarantee. Avoid saving real credentials in unprotected files or sharing clipboard contents. Review every generation mode before security-critical use.

## Contributing

Open an issue with reproduction steps or submit a focused pull request describing the change and how it was validated. Follow the repository's existing licensing terms.
