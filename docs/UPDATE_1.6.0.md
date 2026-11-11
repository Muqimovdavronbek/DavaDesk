# DavaDesk 1.6.0

## Update on Linux

Quit the previous instance through Settings. Node.js 22+, npm, git and wmctrl are required.

```bash
cd ~/Downloads
git clone https://github.com/Muqimovdavronbek/DavaDesk.git DavaDesk-1.6.0
cd DavaDesk-1.6.0
bash install.sh
~/.local/share/davadesk/launch.sh
```

If that folder already exists, choose a new empty directory name. Run as your regular user. Check the version in Settings. Profile and workspace data are retained.

## Resize controls

- The square button expands the panel to the available desktop work area; pressing it again restores the previous size.
- Drag the bottom-right resize grip. Arrow keys work while the grip is focused.
- Automatic collapse pauses during resizing. The 12-pixel resize border is protected.
- After the pointer leaves the protected area, normal collapse resumes after about 0.6 seconds.
- Panel size and companion position are stored separately.

## Copy and paste

1. Copy an image or screenshot, or copy files in the file manager.
2. Open the desired provider and conversation.
3. Press Ctrl+V, Shift+Insert or the explicit Paste button.
4. Check that the provider accepted the attachment, then send your message.

Plain-text paste remains available. Context menus support copying/pasting text and images. Clipboard access occurs only when you paste; it is not monitored in the background. Copied files are duplicated into the workspace rather than moved or deleted.

Linux supports GNOME/Nautilus and URI-list file clipboard formats; Windows supports CF_HDROP and FileNameW. Copying a video URL supplies text, not the video file. Providers determine accepted formats and limits. The local handoff limit is 20 files, 100 MB each.

## Validation and package status

The earlier report records 54 automated tests and Chromium renderer interaction checks. Native GNOME/Windows clipboard operation and uploads to live providers were not tested in that environment.

The default-branch source is 1.6.0. Existing 1.5.0 releases are unchanged. The previous Windows portable package does not contain these fixes.
