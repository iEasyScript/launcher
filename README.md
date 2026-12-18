# Project X Launcher

Release builds of the Project X launcher for RuneScape 3. This repository only
carries the downloads, so the links below stay stable across versions.

## Download

Always-current links, which keep working across versions:

| Platform | Link |
|---|---|
| Windows (x86-64) | [project-x-launcher-windows-x86_64.exe](https://github.com/iEasyScript/launcher/releases/latest/download/project-x-launcher-windows-x86_64.exe) |
| Linux (x86-64) | [project-x-launcher-linux-x86_64.tar.gz](https://github.com/iEasyScript/launcher/releases/latest/download/project-x-launcher-linux-x86_64.tar.gz) |

Or browse [all releases](https://github.com/iEasyScript/launcher/releases).

Every asset ships with a `.sha256` beside it. To check a download:

```bash
sha256sum -c project-x-launcher-windows-x86_64.exe.sha256
```

## Running it

On Windows, run the `.exe`; on Linux, extract the archive and run
`project-x-launcher`. The launcher keeps itself and the engine up to date.

- **Sign in** through Jagex's own login page. Your password goes to Jagex, not
  to the launcher, which only receives tokens.
- **Play** a character, or tick several and launch them one after another.
- **Clients** shows every running game client, with Inject, Uninject and
  Reload for the engine.
- **Scheduler** runs script plans across your characters.
- **Store** installs the scripts you own from the
  [Project X store](https://xclient.dev/rs3/store), and
  [script-api](https://github.com/iEasyScript/script-api) is where writing
  your own starts.

On Windows the launcher keeps its last five logs under
`%APPDATA%\project-x-launcher\data\logs\`, which is the first place to look
when something goes wrong.

## Licence

The launcher contains code from [project-undercut/engine](https://gitlab.com/project-undercut/engine) and is licensed
under the **GNU General Public License, version 3**. The full text is in [`LICENSE`](LICENSE). From 1.97.0, every
release carries the launcher's source as `launcher-source.tar.gz`, beside the downloads.

Releases up to 1.96.0 are licensed under the GPL as a whole, engine included. Their source is free for anyone who asks:
tell us the version on [Discord](https://discord.gg/UUwfkXFcub).
