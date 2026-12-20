# Venturi for Windows

This is my personal Windows port of [Venturi](https://github.com/VenturiVideo/Venturi), a video editor written in Rust.

I use Linux on my laptops and Windows on my desktop, and wanted to keep using the same editor on both. This fork is here to make that possible; it is not an official Venturi release.

I made this port entirely with OpenAI Codex. I'm new to software development—just a programming nerd who enjoys building projects—so I can't promise it will be stable. I do intend to keep it updated.

## Download

Download the latest Windows installer from [Releases](https://github.com/TonnoConsorzio/Win-Venturi/releases). Windows builds are experimental. The MSI is currently unsigned, so Windows may display a publisher warning. Report Windows-specific problems in this fork's [Issues](https://github.com/TonnoConsorzio/Win-Venturi/issues).

GitHub Actions checks the upstream repository every six hours, merges source updates into this fork, and publishes a new Windows build when updates are available. This fork keeps its own workflow files. Merge conflicts stop the update and require review.

## Upstream project

The original project, its full feature list, architecture, and documentation are maintained by [VenturiVideo](https://github.com/VenturiVideo/Venturi). This fork builds on their work and keeps the original [GPL-3.0-or-later licence](LICENSE).
