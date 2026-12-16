# 1MoreBlock.com | CMI Global Commands

**Version 1.0.2 · Build 005 · 16 December 2026**

A CMI CustomAlias by Floris (mrfloris) for [1MoreBlock.com](https://1moreblock.com/).

Use `/gcmd` to run a preset action for everyone currently online. For example, staff can send event instructions that players can read again after chat scrolls past.

**[Download 1MB-gcmd.yml](https://raw.githubusercontent.com/mrfdev/CMI/master/Resources/Add-ons/globalcommand/1MB-gcmd.yml)** · [View the YAML](./1MB-gcmd.yml) · [Installation](#installation-instructions)

## Send a 24-hour event reminder

```text
/gcmd mail Meet at /santa for the gift hunt. Bring an empty inventory slot!
```

Each player online when you run the command gets an individual message in `/mail`. Players who join later are excluded. The message expires **24 hours after sending**, even if the recipient logs out. Everything after `mail` is the message, so leave the duration out of your command.

CMI uses [`allPlayers!`](https://www.zrips.net/cmi/commands/specialized/) to fill in each recipient’s name and [`mail sendtemp`](https://www.zrips.net/cmi/commands/) to set the 24-hour expiry. This leaves the retention period for other mail unchanged.

## Commands

Type `/gcmd` for the syntax, use `/gcmd help` for in-game help, or press Tab after `/gcmd ` for suggestions. Every action below targets **all online players**.

| Command | What it does |
| --- | --- |
| `/gcmd mail <message>` | Sends a message to each player's mailbox for 24 hours. An empty message shows the usage hint. |
| `/gcmd msg <message>` | Sends an immediate private chat message with the server prefix. |
| `/gcmd tfly <seconds>` | Grants temporary flight. |
| `/gcmd tgod <seconds>` | Grants temporary invulnerability. |
| `/gcmd kit <kit>` | Gives the named CMI kit to each player. |
| `/gcmd exp add <amount>` | Adds experience. Use `10` for points or `10L` for levels. |
| `/gcmd exp take <amount>` | Removes experience. |
| `/gcmd exp set <amount>` | Sets each player's experience to the specified amount. |
| `/gcmd exp clear` | Clears every online player's experience. |
| `/gcmd launch` | Launches players into the air with CMI's `-nodamage` option. |
| `/gcmd mobs <type>` | Spawns three mobs near each player and targets that player. Tab suggests `creeper`, `zombie` and `blaze`. |

## Permission

Grant **`cmi.customalias.gcmd`** only to trusted staff. The alias uses `Perm: true` and runs actions as console. Anyone with access to the mail option also has access to the other presets, including `exp clear`.

To grant access to one staff member with LuckPerms, replace `<uuid>` with their server UUID.

```text
/lp user <uuid> permission set cmi.customalias.gcmd true
```

## Installation instructions

The 1MoreBlock.com server runs Minecraft **26.3**, Paper **26.3 build 277**, CMI **9.8.12.2** and CMILib **1.6.1.5**. These versions describe the server at the time of this release.

1. Back up your existing alias if you have one. Save [1MB-gcmd.yml](https://raw.githubusercontent.com/mrfdev/CMI/master/Resources/Add-ons/globalcommand/1MB-gcmd.yml) in `plugins/CMI/CustomAlias/`. Keep only one definition of `gcmd`.
2. Review the presets and the [permission](#permission) before granting access.
3. Restart the server to register the alias and tab suggestions. For an existing alias, you can run `/cmi reload` to pick up edits. If suggestions are stale, check again after a restart.
4. Run `/gcmd help` and type `/gcmd ` followed by Tab. To check the mail syntax without messaging anyone, run `/gcmd mail` with no text.

## Customizing the alias

Edit `Cmds` and `CustomTabs` together so the help and suggestions match your presets. Keep a copy of local changes before updating. See the [video walkthrough](https://youtu.be/acZS_Ci88uo) for an introduction to this add-on. Suggestions and pull requests are welcome.

## Release notes

- **1.0.2 build 005 · 16 December 2026** — Added `/gcmd mail` with a 24-hour expiry, usage hint, help and tab completion. Added the versioned 1MoreBlock.com header and documented the kit and experience commands.
- **1.0.1 build 004 · 17 June 2022** — First public beta, credited to FlorisCMIBot.
