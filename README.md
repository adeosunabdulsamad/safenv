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

With one `.gitignore`, Safenv adds `.env` if it is missing. Without one, it prompts for your project's language and downloads a matching template. If multiple `.gitignore` files are found, Safenv reports them without modifying them.

## License

MIT
