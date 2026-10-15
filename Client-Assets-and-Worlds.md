# Client Assets and World Integration

> **Documentation baseline:** October 15, 2026.

Runtime assets must satisfy both their file contracts and their appearance in the production client. Keep source experiments, accepted models, and installed runtime assets distinguishable.

## World packages

Map loading uses registered world packages, including GLB geometry, metadata, and collision data. A visible surface is not proof of server walkability. Coordinate changes, origin shifts, collision revisions, streaming boundaries, and crossings need matching exported data and a compatible server.

Read the repository's [streaming reference](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/exterior-streaming.md) and [continent integration notes](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/continent-cohesion.md). Historical rollout notes describe their recorded stage, not guaranteed current deployment status.

## Actors and equipment

Character bodies share a rig and clip library. Model acceptance includes deformation, attachment position, clothing fit, animation transitions, and visibility across representative views. NPC profiles in `godot-client/data/actors/npc_characters.json` tie a compatible actor identity to appearance and equipment.

Combat presentation maps actions such as attacks, casting, defending, bow draw, hold, and release to the existing animation resources. Presentation responds to server results; visual timings must not change damage or resource rules. New creature art needs the appropriate runtime clips and validation in a real scene, not just an isolated model viewer.

## Provenance and contribution

Keep source and licence records with contributed assets. Preserve publication checksums and generated-resource contracts. Do not remove an attribution because it contains an author's name. [Credits and licensing](Credits-and-Licensing) separates code, project artwork, and third-party audio.

Private provider credentials, paid-generation records, and internal production decisions are maintained outside this public wiki. Publish only the approved asset contract and contribution guidance here.

## Source references

- [docs/exterior-streaming.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/exterior-streaming.md)
- [docs/luminous-glb-runtime.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/luminous-glb-runtime.md)
- [docs/combat-presentation.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/combat-presentation.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
