# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Clipboard in containers: while Herdr is connected, `xclip`, `xsel`,
  `wl-copy`, `wl-paste`, `pbcopy` and `pbpaste` in the container read and
  write the host's clipboard (text and PNG images) on Linux, WSL, Windows and
  macOS, so Claude Code's image paste, Neovim's `"+` and scripts work there.
  `HC_DEVCONTAINER_CLIPBOARD=0` turns them off.
- Daily rebuild workflow opens a PR when Herdr releases.
- Demo video (2x) and a full-window preview from neutral demo containers.
- README: how to add Containers to a layout you already use.

### Changed

- Clones rebuilt for Herdr 0.1.21.
- The Disconnected agent label uses the sheet's 11 px trailing detail size.
- Containers follows Herdr's sheet design (0.1.19+): no panel surface or top rule, sheet headings and group
  headings, 30 px rows with 7 px corners and the `selected` background for the shown space, theme status colors,
  outlined buttons with a solid one for the action that goes ahead, and detail lines aligned under the name.

- Clones rebuilt for Herdr 0.1.18.
- Spaces and Settings patch anchors match Herdr 0.1.16+ (the space name's
  new width props, the Settings `notify` import); daily rebuilds had failed
  since 0.1.16.
- Clones rebuilt for Herdr 0.1.15.
- Clones rebuilt for Herdr 0.1.14.
- Clones rebuilt for Herdr 0.1.13.
- Clones rebuilt for Herdr 0.1.12.
- Dev containers start and connect the way VS Code opens them, through the
  Dev Containers CLI when `devcontainer` is on PATH: `initializeCommand`,
  lifecycle commands split by `waitFor` as VS Code does, dotfiles and Git
  config personalization, `known_hosts` and `gh` login, `REMOTE_CONTAINERS`,
  `userEnvProbe`, full `remoteEnv`, `remoteUser` and the workspace folder.
  VS Code's user settings switch them. The engine is VS Code's own bundled
  copy when VS Code is installed, else `@devcontainers/cli`. Plain containers attach through the
  CLI too. Without the CLI, and on Windows, the helper keeps `docker exec`.
- Published as a herdr.dev mod with topic `herdr-mod`; removed the
  `main-containers` layout.
- Ctrl+Shift+Y is now a global binding.

### Fixed

- Git in containers uses the host's credentials, like VS Code's credential
  helper: a `credential.helper` added to the container's git config hands
  each request to the host's `git credential` through `serve`, so HTTPS
  `git push` uses your host sign-in and credentials typed in the container
  are saved on the host. VS Code's
  `dev.containers.gitCredentialHelperConfigLocation` picks `global`,
  `system` or `none`. Sign-in windows such as Git Credential Manager's
  open even when core runs outside the desktop session: the helper keeps
  the session's display, bus and WSL variables from the app's runs. When the
  host can't answer, git in the container prints why.
- Links from containers open on the host like in VS Code, including from
  WSL: `BROWSER` hands URLs to the host's browser and the container's
  listening ports are forwarded to the same host ports, so `localhost` links
  and login callbacks reach it. Needs a core restart to set `BROWSER`.
- Windows: the panel runs the helper through `cmd` and the new
  `requirements/windows` launchers (`hc-devcontainer.cmd` for the app, and an
  `hc-devcontainer` sh script for core's via under Git for Windows), since
  Windows can't start the Python script by name. Docker Desktop being down
  reads as "Docker isn't running". When core refuses `--via` on Windows,
  Connect and Repair say so.
- Dev containers made by Docker Desktop on Windows find their workspace, folder
  and machine name: the helper matches Windows folder labels to Docker
  Desktop's and WSL's mount paths, ignoring case.
- The helper on Windows runs `docker exec` as a child and passes its exit code;
  `os.exec*` there would end the connection at once.
- Terminals in containers start the user's passwd shell interactively instead
  of always using `/bin/sh`.
- Terminals in dev containers receive the config's `remoteEnv`, like VS Code.
- Spaces and tabs opened in a dev container without a folder start in its
  workspace instead of `/`. Repos cloned into a volume (VS Code's Clone
  Repository in Container Volume) are found too. A container whose Herdr Core
  is already running keeps the old folder until that core restarts: rebuild or
  restart the container, or run `hc machine update <machine>`.

## [0.1.0] - 2026-10-30

### Added

- `herdr-containers` layout package for Herdr app 0.1.9: Containers sidebar,
  four cloned mods, a layout key, and footer Settings → Containers controls.
- Dev container connect/start, plain container inline confirmation, Repair,
  Gone/Forget, and optimistic Disconnect.
- Resilience for stopped or deleted containers, Docker outages, host core
  restarts, and dev container rebuilds. The optional Herdr Core Feature
  1.1.0 preserves core state across rebuilds.
- `hc-devcontainer` host helper, package builder, drift test, and checks.
