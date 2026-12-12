# Zed configuration

This folder contains the current Zed `settings.json`.

The settings include the Cursor-style UI overrides and One Dark Pro syntax highlighting used by the current theme combination.

To import it on another Linux laptop:

```sh
mkdir -p "$HOME/.config/zed"
cp settings.json "$HOME/.config/zed/settings.json"
```

Run the command from inside this folder, or replace `settings.json` with the path to this file.

Zed extensions are separate from `settings.json`. To reproduce the referenced theme and icon theme, install the `Cursor`, `One Dark Pro Enhanced`, and `VSCode Icons` extensions once on the other laptop, then copy the settings file.
