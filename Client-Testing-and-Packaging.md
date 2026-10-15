# Client Testing and Packaging

> **Documentation baseline:** October 15, 2026.

Use focused checks for the code or assets you change, then inspect the real client where presentation matters. Historical suites remain available for optional manual work; the migration does not configure automatic GitHub Actions or merge gates.

## Useful checks

From the client checkout:

```sh
godot --headless --path godot-client --script res://tests/test_protocol.gd
python -m pytest tests
```

The first command checks protocol framing and fixtures. The Python suite covers shared asset contracts and needs its test dependencies. Select narrower files when working on a particular subsystem. UI, model deformation, map navigation, and rendered effects also need the relevant live scene or integration capture.

Inspect `src/dev/model_validation.tscn` and `src/dev/world_validation.tscn` with Godot for representative model and world loading. Combat and spell showcase scenes are presentation reviews, not substitutes for an encounter against an authoritative server.

## Known source import issue

The migrated source retains sixty textures whose files contain JPEG data under PNG names. A cold asset import encountered those files; the migration preserved their original bytes. The startup/render smoke check passed, but a complete clean import was not certified. Report the exact import error and affected file when reproducing this issue, and review a format correction as a separate asset change.

## Build a player package

Use Godot 4.7.2 with matching export templates and a full Git history for the new repository. The updater packages a complete ancestor declaration and refuses shallow history. A new repository with one initial commit is still complete history when it is not shallow.

The public entry tool is `godot-client/tools/package_client.py`. It supports Windows and Linux packages and optional installer/update artifacts. Choose a compatible source commit and inspect the tool's help and [packaging reference](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/client-updates.md) for the current options. Do not insert signing keys or credentials into source, packages, or wiki examples.

For a personal standalone build, use the platform-specific [source-build instructions](Build-from-Source) with `--no-client-updates`. That route does not need the project's private release signing key.

Artifact publication, signing-key custody, server release policy, and production rollout are controlled maintainer procedures. Building locally does not publish a release or make the default hostname live. Player instructions are in [Updates and recovery](Updates-and-Recovery).

## Source references

- [docs/client-updates.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/client-updates.md)
- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
