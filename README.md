# vscode-config

> A minimal, privacy-first, flexible config

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/vscode-light.png">
  <img src="assets/vscode-dark.png" alt="VS Code with Vitesse Dark">
</picture>

> [!NOTE]
> This is first of all a **_personal config_**. Suggestions and ideas are very welcome, but I may decline changes that don't fit my setup. Feel free to fork it!

## Install

Copy `settings.json` to your VS Code user directory:

- Linux: `~/.config/Code/User/`
- macOS: `~/Library/Application Support/Code/User/`
- Windows: `%APPDATA%\Code\User\`

Then install the extensions (needs the `code` command in PATH):

```sh
# Linux / macOS
xargs -n 1 code --install-extension < extensions.txt
```

```powershell
# Windows (PowerShell)
Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }
```

## License

[MIT](./LICENSE) License © [Sunebi](https://github.com/sunebi)
