# Ferreto Editor

Claude edits the videos on your computer: it cuts the pauses and adds titles, captions and motion. You watch the result
in a page on your computer, tell Claude what to change, and export an MP4. Your video is not uploaded.

This repository holds the install files. The source code is not here.

## Install

| Computer | File |
|---|---|
| Mac with an M chip | [ferreto-editor-mac-arm64.mcpb](https://github.com/marcus-legia/ferreto-editor/releases/latest/download/ferreto-editor-mac-arm64.mcpb) |
| Mac with an Intel chip | [ferreto-editor-mac-x64.mcpb](https://github.com/marcus-legia/ferreto-editor/releases/latest/download/ferreto-editor-mac-x64.mcpb) |
| Windows (x64) | [ferreto-editor-windows-x64.mcpb](https://github.com/marcus-legia/ferreto-editor/releases/latest/download/ferreto-editor-windows-x64.mcpb) |

In Claude Desktop, download the file for your computer, double-click it and choose Install.

This is an early release. **The Mac and Windows files have not been tested on real computers yet.** If one does not
work, please open an issue and include the message you see.

The first run downloads the browser and tools that draw the effects (about 110 MB), and a speech model (about 60 MB) if you ask
for captions. Later versions install themselves when you restart Claude, unless the page asks for a new download.

## Licence

Free to use, for commercial videos too. You may not sell it or pass on a changed copy. Each file carries the full text
in `LICENSE.txt`, and the licences of the programs inside it in `THIRD-PARTY.md`.
