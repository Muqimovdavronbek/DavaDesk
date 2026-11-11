# DavaDesk installation

## Windows 10/11 x64

1. Download `DavaDesk_Windows_x64_v1.5.0.zip` from the repository's Releases page.
2. Right-click the ZIP and select **Extract All**.
3. Open `DavaDesk.exe` from the extracted folder.
4. Enter a display name, open AI Services and sign in to the service you want to use.
5. Optionally run `Create-Desktop-Shortcut.cmd`.

Keep the executable, DLLs and `resources/` together. No separate Node.js or WSL installation is required for this portable package. It is not intended for ARM or 32-bit Windows.

To show the application on all virtual desktops, open Task View with **Win+Tab**, right-click the DavaDesk window and choose **Show this window on all desktops**. Enable always-on-top in Settings if desired.

### Update or remove

Quit through Settings; the window's close button only collapses the panel. Extract a new package into a separate directory and update the shortcut. To remove the portable app, quit it and delete its directory and shortcuts. User profiles and work files may be stored separately.

The existing Windows package is version 1.5.0. The 1.6.0 source fixes are not automatically included.

## Linux

Requirements: a graphical desktop, internet, Node.js 22+, npm and wmctrl. X11 or XWayland is recommended; pure Wayland can restrict window placement.

```bash
sudo apt update
sudo apt install nodejs npm wmctrl unzip
node -v
npm -v
```

Confirm Node.js is version 22 or later. Distribution packages may be older; use a compatible Node.js installation before continuing.

### Install current source

```bash
git clone https://github.com/Muqimovdavronbek/DavaDesk.git
cd DavaDesk
bash install.sh
~/.local/share/davadesk/launch.sh
```

Do not run the installer or application with sudo. The installer downloads Electron and Codex dependencies. If `XDG_DATA_HOME` is customized, use the location printed by the installer.

### Update

Quit the old instance through Settings, download the new source into a separate folder and run `bash install.sh` again. Application files are updated; workspace files and provider sessions are retained.

### Uninstall

```bash
bash ~/.local/share/davadesk/uninstall.sh
```

Enter `y` when prompted. Profile and workspace data are retained.

## Daily use

| Action | How |
| --- | --- |
| Open panel | Click the companion |
| Move companion | Drag it |
| Collapse panel | Move the pointer outside and wait about 0.6 seconds |
| Quick access | Ctrl+Alt+Space, if available |
| Change name | Settings → Profile |
| Attach a file | Choose a provider and drop a file onto the companion |
| Local task | Tasks → sign in → choose workspace and permissions |
| Quit | Settings → Quit DavaDesk |

File dialogs, dragging and first-run name entry temporarily suspend automatic collapse. The handoff accepts up to 20 files, 100 MB each; providers can impose smaller limits. ZIP contents are not extracted. DavaDesk does not automatically send the message.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Old version opens | Quit the old process; launch from the new directory and update shortcuts |
| Missing Windows DLL | Extract the complete ZIP; do not move the EXE alone |
| Linux Electron download fails | Run the repair commands below |
| Missing on virtual desktops | Check wmctrl, X11/XWayland and always-on-top |
| Provider login fails | Use the provider's external-browser control; browser sessions are separate |
| Attachment fails | Sign in, retry, then attach manually if needed |

```bash
cd ~/.local/share/davadesk
bash repair-electron.sh
bash launch.sh
```

For downloaded release archives, compare SHA-256 against the release manifest:

```powershell
Get-FileHash .\DavaDesk_Windows_x64_v1.5.0.zip -Algorithm SHA256
```

```bash
sha256sum DavaDesk_Linux_v1.5.0.zip
```

Automated checks do not establish native Windows/Wayland behavior or successful uploads to live provider accounts.
