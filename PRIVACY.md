# Planetes Command Palette extension privacy policy

Effective date: November 16, 2026

This policy covers **Planetes - Game Launcher for Command Palette**, published by **matteomejia**.
The extension helps you find and launch games installed through Steam and Epic Games Launcher.

## Information processed on your device

The extension and its bundled scanner read local launcher metadata to identify installed games. This includes
game titles, store game identifiers, installation and manifest paths, icons, artwork, and available last-played
and playtime information. Steam metadata may be read from the local configuration of accounts used on your PC.
No Steam or Epic sign-in is requested, and the extension does not read account passwords or authentication tokens.

Search results and game details are provided locally to Microsoft PowerToys Command Palette for display.
The developer does not receive your searches, installed-game list, installation paths, playtime, or launch history.
The extension has no advertising, analytics, or automatic telemetry reporting to the developer.

## Local storage and retention

The extension saves game identifiers and timestamps when Windows accepts a launch request. These timestamps
are used to display recent activity; the extension does not monitor how long you play or confirm that a game
finished starting. It can also read launch timestamps saved by the Planetes desktop app.

It stores downloaded artwork and generated preview images locally to avoid repeated downloads and image processing.
The normal data locations are:

- `%APPDATA%\Planetes\command-palette-history.json`: extension launch timestamps.
- `%APPDATA%\Planetes\history.json`: desktop launch timestamps read by the extension, when present.
- `%APPDATA%\Planetes\settings.json`: local preferences, including artwork-download settings.
- `%LOCALAPPDATA%\Planetes\art`: artwork cache shared with the desktop app.
- `%LOCALAPPDATA%\Planetes\command-palette-previews`: generated preview images.

Windows may redirect application-data locations for packaged apps. Local files have no automatic expiration
and may remain after uninstallation. Close Planetes and Command Palette before deleting their cached images
or history files. Deleting these files does not delete games or their store-managed play records; cached images
can be recreated when the extension is used again.

## Network requests and other services

Steam discovery and artwork use local files. When Epic artwork is missing, the extension can download it over
HTTPS from Epic Games' own content delivery servers. Epic and its delivery providers receive the requested
artwork URL, your IP address, and ordinary connection/request information needed to serve the image. The request
identifies the artwork being fetched. Your full game library, searches, and launch history are not uploaded.

To disable new artwork downloads, set `"download_art": false` in the Planetes `settings.json` file. Existing cached
artwork remains available. No third-party artwork service or account connection is required.

When you choose to launch a game, the extension sends that game's launch identifier to the installed Steam or
Epic client through its registered Windows URI handler. Those clients may connect to their own services.
PowerToys, Windows, Microsoft Store, Steam, Epic Games, and the games themselves operate under their own privacy
policies. Their independent data processing is outside this extension's control.

## Your choices and support

You can disable artwork downloads, inspect or delete the local files described above, disable the extension
in Command Palette, or uninstall it through Windows. The developer does not hold a remote copy of your local
library or launch history to retrieve or delete.

For privacy questions, contact the maintainer through
[the Planetes issue tracker](https://github.com/matteomejia/Planetes/issues).
GitHub issues are public. If you submit a report, share only information you are comfortable making public;
avoid posting raw manifests, account identifiers, credentials, or private file paths. GitHub handles information
you submit to it under its own privacy policy.

## Changes to this policy

This policy will be updated when the extension's data practices change. The effective date above identifies
the current revision. Updated versions will be published in this repository.
