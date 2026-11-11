# DavaDesk

**An animated desktop companion with quick access to 11 AI services.**

![DavaDesk cover](docs/images/cover.webp)

[Installation](docs/INSTALL.md) · [Screenshots](docs/SCREENSHOTS.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

## Features

- Movable companion, edge snapping and always-on-top controls.
- ChatGPT, Claude, Gemini, Copilot, Perplexity, DeepSeek, Grok, Le Chat, Qwen, Kimi and Poe.
- File and image handoff to the selected service.
- Editable local profile and a configurable workspace for Codex tasks.
- Resizable panel, saved dimensions and explicit clipboard paste in source version 1.6.0.
- `Ctrl+Alt+Space` shortcut when available.

![DavaDesk home screen](docs/images/home.webp)

## Download

[Windows and Linux packages](https://github.com/Muqimovdavronbek/DavaDesk/releases/tag/v1.5.0)

| Platform | Package | Start |
| --- | --- | --- |
| Windows 10/11 x64 | `DavaDesk_Windows_x64_v1.5.0.zip` | Extract the entire folder and open `DavaDesk.exe`. |
| Linux desktop | `DavaDesk_Linux_v1.5.0.zip` | Install Node.js 22+, npm and wmctrl, extract, then run `bash install.sh`. |

**Version status:** the source is 1.6.0; existing release archives are 1.5.0. The Windows portable package does not automatically include the newer fixes. [Update instructions](docs/UPDATE_1.6.0.md).

## Linux quick start

```bash
git clone https://github.com/Muqimovdavronbek/DavaDesk.git
cd DavaDesk
bash install.sh
~/.local/share/davadesk/launch.sh
```

Run as your regular desktop user. Linux uses X11/XWayland and wmctrl where available. Fullscreen apps and window managers may affect visibility.

## Usage

Enter a name on first launch, click the companion, choose a provider and sign in. Drag a file onto the companion or use the paste controls. Check the provider's upload result before sending your message.

Each provider maintains its own login, subscription, quotas and accepted file types. DavaDesk can start an attachment upload; it does not automatically press Send.

On Windows, enable **Win+Tab → right-click DavaDesk → Show this window on all desktops**. Use Settings to edit your profile or fully quit the application.

## Development

Node.js 22 or newer:

```bash
npm install
npm run check
npm test
npm start
```

The earlier 1.6.0 report records 54 automated tests and renderer interaction checks. Native OS behavior and uploads to live provider accounts remain separate validation tasks. Screenshots show the real renderer with sample local state.

## License

Project source: [MIT](LICENSE). Third-party software retains its existing notices. DavaDesk is an independent project.
