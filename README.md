# vscode-config

[![stars](https://img.shields.io/github/stars/sunebi/vscode-config?style=flat-square&colorA=121212&colorB=4d9375)](https://github.com/sunebi/vscode-config/stargazers) [![forks](https://img.shields.io/github/forks/sunebi/vscode-config?style=flat-square&colorA=121212&colorB=4d9375)](https://github.com/sunebi/vscode-config/forks) [![code style](https://img.shields.io/badge/code%20style-sunebi-4d9375?style=flat-square&colorA=121212)](https://github.com/sunebi/vscode-config)

> A minimal, privacy-first, flexible config

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/vscode-light.png">
  <img src="assets/vscode-dark.png" alt="VS Code with Vitesse Dark">
</picture>

> [!NOTE]
> This is first of all a **_personal config_**. Suggestions and ideas are very welcome, but I may decline changes that don't fit my setup. Feel free to fork it!

> [!TIP]
> Using Zed too? Try the matching [zed-config](https://github.com/sunebi/zed-config).

## Install

Copy `settings.json` to your VS Code user folder:

- Linux: `~/.config/Code/User/`
- macOS: `~/Library/Application Support/Code/User/`
- Windows: `%APPDATA%\Code\User\`

Then install the extensions. The theme and icons are extensions too. It needs the `code` command in your PATH (on macOS: Command Palette, "Shell Command: Install 'code' command in PATH").

```sh
# Linux / macOS
xargs -n 1 code --install-extension < extensions.txt
```

```powershell
# Windows (PowerShell)
Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }
```

Restart VS Code.

## AI

Off with `"chat.disableAIFeatures": true`. Delete the line to get it back.

## License

[MIT](./LICENSE) License © [Sunebi](https://github.com/sunebi)
