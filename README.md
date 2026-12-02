# Safenv

Safenv checks your project's `.gitignore` for `.env` so environment files are less likely to be committed.

## Install

Requires Python 3.11 or later.

```sh
pip install safenv
```

## Use

Run from the project root:

```sh
safenv safe-env
```

If a `.gitignore` exists, Safenv adds `.env` when it is missing. If there is no `.gitignore`, it prompts for your project's language and downloads a matching template.

## License

[MIT](LICENSE)
