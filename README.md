# GDC RL Fixes

Workarounds for defects of the original Reforger Lobby (RL), until its authors fix them. Arma Reforger mod made by the Grèce de canards community, [published on the Workshop](https://reforger.armaplatform.com/workshop/67DDBE71BC69D657).

[Changelog](CHANGELOG.md) · [Backlog](https://github.com/GdC-Framework/GDC_AR_Mods/blob/main/BACKLOG.md), shared by the GDC mods

## Use

Load it wherever RL is loaded:

- in the Workbench, with **Open with Addons** (it brings RL with it);
- in the server mods of every RL mission, with RL and PSCore, **before GDC AR Lib**, which brings TILW.

Never load it with Reforger Lobby Community: the game would not start.

## What it fixes

- **Playable groups in the World Editor** ([RL issue #78](https://github.com/JiraF4/PlayableSelector/issues/78)): without this mod, opening a mission whose groups have "Set all characters playable" ticked shows a "NULL pointer" error, and their soldiers do not appear in the editor. The mission file is not changed.
- **TILW's lobby features**: respawn tickets, respawn of dead players, removal of open slots, lobby markers per faction. TILW only compiles this code when `PS_LOBBY` is defined, which only Reforger Lobby Community does; this mod defines it. TILW must be compiled after it, otherwise the server log says "GDC RL Fixes | TILW was compiled before Reforger Lobby". For the tickets, the faction must also be declared in the game mode (*Faction Respawn Count*, 0 tickets at the start).
- **Interface in Russian**: at the start of a game, RL switches the language of the hosting machine to Russian to write its statistics, and does not switch it back. This mod restores the original language at once.

When RL fixes a defect, remove its workaround; when none is left, stop loading this mod.

The tools to test and publish this mod are in [GDC_AR_Mods](https://github.com/GdC-Framework/GDC_AR_Mods): clone both in the same parent folder.

## License

[Arma Public License Share Alike (APL-SA)](LICENSE), © 2025-2026 tanin69 / Grèce de canards. When you reuse this work, credit **"tanin69 / Grèce de canards"**.

APL-SA in short (only the full text is binding): you may adapt and share this material if you credit the author, do not use it commercially, use it in Arma games only, and share what you build from it under the same license.

Exceptions:

- **CPC badge**, the GDC emblem, in the addon's `thumbnail.png`: derived from the *Canard PC* magazine and used with its permission. Do not reuse it without Canard PC's permission.
- **Bohemia Interactive content**: some files modify or build on Arma Reforger files. Our changes are under APL-SA; the original content remains Bohemia Interactive's, under its own terms.

## History

Until December 2026 this mod was in [GDC_AR_Mods](https://github.com/GdC-Framework/GDC_AR_Mods), with the other GDC mods. Its history was kept.
