# `mk` — VS Code Makefile Target Runner

A lightweight Visual Studio Code extension that discovers `.PHONY:` targets across all `Makefile`s in your workspace and lets you run them from the status bar.

## Features

- Automatically scans all `Makefile` files across single-root and multi-root workspaces for `.PHONY:` targets (including multi-line backslash-continued declarations).
- Displays an **mk** button in the status bar whenever `.PHONY:` targets are found.
- Clicking **mk** opens a *QuickPick* list of all targets prefixed by their project path, and executes the selected target with `make` in VS Code's integrated terminal.
- Localized UI in English, French, Spanish, Italian, and German.

## Packaging

Update the `"version"` field in `package.json` if needed, then build the `.vsix` package:

```bash
npm run package
```

## Installing Locally

```bash
npm run install
```
