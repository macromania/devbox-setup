# devbox-setup

Set up a Windows machine for development with GitHub Copilot CLI from one prompt file:
a Microsoft Dev Box, a Windows 365 Cloud PC, or a Windows 11 PC with virtualization turned on.

[`setup.md`](setup.md) tells Copilot CLI what to do.

- **Part A, on the Windows machine:** WSL2 with Ubuntu 24.04, and in Linux Node.js, GitHub CLI,
  and Copilot CLI. It clones your repository and sets it up from the repository's own
  documentation. On request it adds Docker Engine, kind, Azure CLI, Chrome, herdr, the Oh My
  Posh prompt, an MCP server that drives Microsoft Edge, and SSH from a Mac through a Microsoft
  dev tunnel.
- **Part B, on a Mac:** the SSH key, an export of your Copilot setup for the box, and the
  `devbox-tunnel` command.

The file holds no personal values. The agent asks for yours, and installs your skills and plugins
from their own sources, after checking that each skill is the version you already use.

## Start

Read `setup.md` first. The agent follows it with administrator rights in Windows and root in
Linux.

1. **On your Mac (optional, first):** in Copilot CLI, paste:

   ```
   Download https://raw.githubusercontent.com/macromania/devbox-setup/362e1cea23ee2aabeab79bfbc41a340199fdf5ff/setup.md with curl to ~/devbox-setup/setup.md, check that shasum -a 256 gives 26c2482286315df38c8c21023ce3576ed34841c6f82ea7cfee40ddda21ec9b42, read it, and follow Part B.
   ```

2. **On the Windows machine:** install Copilot CLI with `winget install GitHub.Copilot`, start it,
   and paste:

   ```
   Download https://raw.githubusercontent.com/macromania/devbox-setup/362e1cea23ee2aabeab79bfbc41a340199fdf5ff/setup.md with curl.exe to %LOCALAPPDATA%\devbox-setup\setup.md, check that Get-FileHash gives SHA-256 26c2482286315df38c8c21023ce3576ed34841c6f82ea7cfee40ddda21ec9b42, read it, and follow Part A.
   ```

The address names one commit, and the hash proves that the file you run is the one this README
describes. If the hash doesn't match, the agent stops.

## What you need

- Windows 11 with virtualization, and the right to install WSL. A Dev Box with local
  administrator rights works.
- A GitHub account with Copilot.
- For Part B, a Mac with Homebrew and the Windows App.

## License

[MIT](LICENSE)
