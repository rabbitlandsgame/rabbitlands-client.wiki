# Project Identity and Legacy Names

> **Documentation baseline:** October 15, 2026.

**Rabbit Lands**, abbreviated **RL**, is the software and game product. The canonical domain is `rabbitlandsgame.com`. The project has no official affiliation with Eternal Lands or its developers.

## Product and world names

Application titles, launchers, distributions, and repository names use Rabbit Lands. **Eloria** remains a world or lore name. **Nymara** remains in the existing region, creature, Exchange, and other authored content names. A lore reference is not an instruction to install an older product.

## Brand artwork and screenshots

<img src="https://raw.githubusercontent.com/wiki/rabbitlandsgame/rabbitlands-client/media/rabbitlands-mark.png" alt="Rabbit Lands compact rabbit-ear RL mark" width="96">

The current development artwork adapts the selected Discord crest, with gold and silver lettering and blue accents.

Use the checked-in [Rabbit Lands branding kit](https://github.com/rabbitlandsgame/rabbitlands-client/blob/3c9e82504c55c1c4a67f470959a63d386797b703/godot-client/assets/branding/README.md) for new product artwork.

| Asset | Use |
| --- | --- |
| [`rabbitlands-logo.png`](https://github.com/rabbitlandsgame/rabbitlands-client/blob/3c9e82504c55c1c4a67f470959a63d386797b703/godot-client/assets/branding/rabbitlands-logo.png) | Transparent full wordmark for login, launch, and promotional layouts |
| [`rabbitlands-mark.png`](https://github.com/rabbitlandsgame/rabbitlands-client/blob/3c9e82504c55c1c4a67f470959a63d386797b703/godot-client/assets/branding/rabbitlands-mark.png) | Compact mark where the full name would be unreadable, such as the HUD |
| `rabbitlands-icon.png`, `rabbitlands-icon.ico`, `rabbitlands-icon.icns` | Application and distribution icons in their platform formats |

Keep the supplied proportions and transparent background. Use sufficient contrast and the full Rabbit Lands name when a compact mark alone could be ambiguous. Do not stretch, recolor, or replace the artwork with an old product crest. Use descriptive alt text such as “Rabbit Lands logo” or “Rabbit Lands compact mark”. The kit's README is the source for approved variants and export sizes.

New gameplay screenshots should show the current Rabbit Lands interface and record their actual capture date. Older captures keep their pre-rebrand captions until replaced with newly recorded media; a renamed caption does not make old pixels current. Eloria and Nymara world names, original historical evidence, and required third-party credits remain valid.

## Retained file names

Some `eloria` and `ELORIA_*` names remain because they identify stable resources, protocol messages, data formats, or settings. The asset directory is still `eloria-assets`, and Godot user data remains under `app_userdata/Eloria` to preserve settings and notes. Use the actual paths in [Troubleshooting](Troubleshooting).

Do not rename a retained resource or move saved data merely to make its spelling match the new title. Rebranding does not itself reset characters, inventories, or progress. Round-specific wipe announcements remain separate.

## History and development

The current repositories begin with a fresh migration snapshot. Historical QA labels can refer to old stages rather than commits reachable in the new history. Current contributor instructions and source links use the new repositories.

The project began as a client fork; the older C client and its data formats were removed in September 2026. The current client is the Godot project. Required upstream notices and third-party credits remain applicable. See [Credits and licensing](Credits-and-Licensing) and [Development history](Development-History).

## Source references

- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/PROJECT-IDENTITY.md)
- [README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/README.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
