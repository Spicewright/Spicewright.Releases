# Spicewright downloads

**Forge the impossible. Keep the save recoverable.**

Official compiled previews of Spicewright for Dune: Awakening. Application source
code is maintained privately and is not included in this repository or its releases.
Spicewright is independent and is not affiliated with or endorsed by the game publishers.

## Choose an edition

| Edition | Runs on | Purpose |
| --- | --- | --- |
| Solo | Windows x64 | Local Solo saves, equipment designers, recovery snapshots and local INI settings |
| Server | Linux x64 or Windows x64 | Self-hosted browser portal with administrator/player accounts and assigned characters |

Downloads appear under [Releases](https://github.com/Spicewright/Spicewright.Releases/releases).
Drafts are visible only to repository maintainers; an empty public release list
means nothing has been published yet. Check the version-specific release notes,
platform and SHA-256 checksums before installing. The automatic GitHub "Source code"
archives contain this documentation, not an application installer or private source.

Players on a self-hosted server only need their operator's portal address and login;
they do not need to install Solo. Server operators should read [Server setup](SERVER_SETUP.md).
Solo users should read [Solo setup](SOLO_SETUP.md). The new Solo parity preview
includes the same four equipment designers and seven character grant abilities
as Server, plus build revisions/import-export and native augment visuals. Solo's
local INI/save workflows and Server's account/global administration remain
edition-specific. Older release assets do not automatically gain these features.

## Preview status and safety

- Back up independently before changing a save or enabling Server writes. Preview
  software and experimental augment values can behave differently after game updates.
- Solo save writes require the game to be closed. Server grants require the assigned
  character to be Offline with logout timers expired; online delivery is not supported.
- Never expose Solo's local API or the game database to the internet.
- Windows previews are unsigned; code-signing/SmartScreen reputation is not claimed.
- The earlier Nexus upload is isolated pending Nexus staff review. The reason has
  not been confirmed; these downloads are not represented as Nexus-approved or as
  a confirmed false-positive resolution. Keep any existing security protection on.

## Support

Use this repository's Issues for bug reports. Include the edition, version,
operating system and a redacted error message. Never attach passwords, tunnel
tokens, private connection files, portal databases/keyrings, world saves or backups.

Spicewright remains proprietary. See [binary-use permission](BINARY-LICENSE.txt).
Third-party notices are included with the relevant download. Dune artwork and
other third-party material remain the property of their respective owners.
