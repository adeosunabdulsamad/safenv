# Safenv

Safenv is a small command-line utility that helps keep `.env` files out of version control by checking your project's `.gitignore`. Run it from the project root to verify or set up a Git ignore file.

> **Scope:** Safenv manages `.gitignore` setup. It does not scan source code, detect exposed API keys, or validate secrets.

## Features

- Checks whether a `.gitignore` exists in the project tree.
- Adds `.env` to a single existing `.gitignore` when the text is not already present.
- If no `.gitignore` is found, prompts you to select a language and downloads the matching template from GitHub's `gitignore` repository.
- Reports when multiple `.gitignore` files are found instead of choosing one automatically.

## Requirements

- Python 3.11 or later
- Internet access when creating a `.gitignore` from a GitHub template

## Installation

Install Safenv from PyPI:

```sh
python -m pip install safenv
```

Confirm that the command is available:

```sh
safenv --help
```

## Quick start

Change to your project root and run:

```sh
safenv safe-env
```

Safenv uses the current working directory; it does not accept a project path argument. Run it from the directory you want to configure.

## What to expect

- **One `.gitignore` found:** Safenv checks its contents for `.env`. If that text is absent, it appends an `.env` entry. If it is already present, no change is made.
- **No `.gitignore` found:** Safenv prompts for a language and downloads the corresponding template into the current directory. Review the resulting file to confirm it ignores `.env` before committing environment files.
- **Multiple `.gitignore` files found:** Safenv reports the situation and does not modify any of them. Review the files and decide which one should contain the `.env` rule.

## Security guidance

A `.gitignore` rule helps prevent untracked files from being added to Git, but it does not remove a file that has already been committed or protect secrets exposed elsewhere. Do not commit credentials. If a secret was exposed, revoke or rotate it and follow your hosting provider's guidance for removing it from repository history.

## Contributing

Bug reports and contributions are welcome. Open an issue to report a problem or propose a change, and submit a pull request for contributions.

## License

Safenv is distributed under the MIT license.
