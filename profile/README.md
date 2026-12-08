Mods and tools for Nuclear Option and Minecraft, a backup tool for AMP game servers, and dark themes for TeamSpeak 3 and Craft CMS. Made by [Gerald Hofbauer](https://geraldhofbauer.net) in Austria.

## Nuclear Option

BepInEx 5 mods. Install them through NOMM (Nuclear Option Mod Manager), or download the zip from the repository's releases.

| Mod | What it does |
|---|---|
| [NO-RevokerECR](https://github.com/GeraldHofbauerWeb/NO-RevokerECR) | Adds the EA-12 Revoker ECR, an electronic warfare and SEAD variant of the FS-12 with jammer pods, better sensors and anti-radiation missiles, available at rank 4. The FS-12 itself stays unchanged. |
| [NO-AH90](https://github.com/GeraldHofbauerWeb/NO-AH90) | Adds the AH-90 Imp, an attack variant of the UH-90 Ibis with a chin turret, a 24-round AGM-48 launcher in the weapon bay, radar ECM and more pylon options, available at rank 3. The UH-90 itself stays unchanged. There is no release yet. |
| [NO-Callouts](https://github.com/GeraldHofbauerWeb/NO-Callouts) | Your side's AI aircraft call their missile shots and kills in the chat (`FOX 3`, `SPLASH`), and your AI Medusa reports new enemy contacts with BRAA. Type `picture` and it lists every bandit your side can see. |
| [NO-TargetArrowFix](https://github.com/GeraldHofbauerWeb/NO-TargetArrowFix) | The HUD arrow for an off-screen target sits on the side you need to turn to, also when the target is behind you. |

Seb designed the EA-12, the AH-90 and the callout format and tested all three in game.

## Minecraft

The mods are for NeoForge 1.21.1.

| Project | What it does |
|---|---|
| [VanillaPlusAdditions](https://github.com/GeraldHofbauerWeb/vanillaplusadditions) | 56 small fixes and additions in the spirit of vanilla. The lodestone compass keeps its target, for example, and a minecart on the chunk-loading rail keeps running while you are away. Every module can be switched off, and most also come as their own jar. |
| [World Switcher](https://github.com/GeraldHofbauerWeb/neoforge-world-switcher) | Server-side mod for several worlds on one server. Players switch with `/ws <world>`, admins import existing saves, and each world keeps its own inventory. Vanilla clients can join. |
| [NeoDirect](https://github.com/GeraldHofbauerWeb/neodirect-studio) | A director for scripted tutorial recordings. A timeline places blocks, moves the camera and shows cues in sync with pre-rendered narration, so after changing one sentence you re-run the take instead of performing it again. |
| [Instant Launcher](https://github.com/GeraldHofbauerWeb/instant-launcher) | Launcher and instance manager written in Go that opens in under a second. Instances share libraries, assets and Java runtimes, and it installs NeoForge, Forge, Fabric and Quilt itself. Linux, macOS and Windows. |

## Game servers

| Project | What it does |
|---|---|
| [better-amp-backup](https://github.com/GeraldHofbauerWeb/better-amp-backup) | Incremental, deduplicating backups for [CubeCoders AMP](https://cubecoders.com/AMP) instances. On a live NeoForge server, AMP's own backup wrote 9.7 GiB every hour; this one writes nothing when nothing changed and kept 14 snapshots in about 1.3 GiB. |

## Themes

| Project | What it does |
|---|---|
| [ts3-adwaita-theme](https://github.com/GeraldHofbauerWeb/ts3-adwaita-theme) | Dark style for the TeamSpeak 3 client after GNOME's libadwaita, with Papirus-Dark icons, in all ten GNOME accent colours or following the system accent. For Linux, with a Windows installer. |
| [Nightshift](https://github.com/GeraldHofbauerWeb/craft-nightshift) | Dark mode for the Craft CMS 5 control panel, switched with one button in the header. |
