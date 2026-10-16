# Client Testing and Packaging

> **Documentation baseline:** October 16, 2026.

Use focused checks for the code or assets you change, then inspect the real client where presentation matters. Historical suites remain available for optional manual work; the migration does not configure automatic GitHub Actions or merge gates.

## Useful checks

From the client checkout:

```sh
godot --headless --path godot-client --script res://tests/test_protocol.gd
python -m pytest tests
```

The first command checks protocol framing and fixtures. The Python suite covers shared asset contracts and needs its test dependencies. Select narrower files when working on a particular subsystem. UI, model deformation, map navigation, and rendered effects also need the relevant live scene or integration capture.

Before running headless tests on a fresh checkout or worktree, import the project once:

```sh
godot --headless --path godot-client --import
```

The `godot-client/.godot/` cache and, apart from a few kept exceptions, the `.import` files are ignored by Git. Without an import, `class_name` scripts fail to parse and assets report "No loader found". `--import` can exit 0 before it has finished; re-run it until the number of files under `godot-client/.godot/imported` stops growing.

- A SceneTree test whose `_run` raises a `SCRIPT ERROR` can still print PASS, or never reach `quit()` and hang. Pass `--log-file`, search the log for `SCRIPT ERROR`, and run tests under a timeout.
- Tests that change settings write `user://eloria_hud.cfg`. On Windows, point `APPDATA` at a scratch folder for test runs so your own settings are untouched, and give each concurrent run its own folder.

Inspect `src/dev/model_validation.tscn` and `src/dev/world_validation.tscn` with Godot for representative model and world loading. Combat and spell showcase scenes are presentation reviews, not substitutes for an encounter against an authoritative server.

## Known source import issue

The migrated source retains sixty textures whose files contain JPEG data under PNG names. A cold asset import encountered those files; the migration preserved their original bytes. The startup/render smoke check passed, but a complete clean import was not certified. Report the exact import error and affected file when reproducing this issue, and review a format correction as a separate asset change.

## Build a player package

Use Godot 4.7.2 with matching export templates and a full Git history for the new repository. The updater packages a complete ancestor declaration and refuses shallow history. A new repository with one initial commit is still complete history when it is not shallow.

The public entry tool is `godot-client/tools/package_client.py`. It supports Windows and Linux packages and optional installer/update artifacts. Choose a compatible source commit and inspect the tool's help and [packaging reference](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/client-updates.md) for the current options. Do not insert signing keys or credentials into source, packages, or wiki examples.

For a personal standalone build, use the platform-specific [source-build instructions](Build-from-Source) with `--no-client-updates`. That route does not need the project's private release signing key.

Artifact publication, signing-key custody, server release policy, and production rollout are controlled maintainer procedures. Building locally does not publish a release or make the default hostname live. Player instructions are in [Updates and recovery](Updates-and-Recovery).

## Build and upload both release downloads

Maintainers use `godot-client/tools/build_release.py` on Windows with Godot 4.7.2, both x86_64 export templates, Inno Setup 6, WSL Ubuntu-24.04, and the existing private update signing key outside the repositories. The Python environment needs NumPy, Pillow, and zstandard.

```powershell
python godot-client/tools/build_release.py build --ref master `
  --update-signing-key "C:\path\to\private\signing-private.pem"
```

This freezes one committed revision, exports and smoke-tests both platforms, and prepares a small Windows online installer, Linux archive, signed updates, checksums, release notes, and combined server policy under `../dist/releases/client-<full-client-commit>/`. Windows setup downloads and verifies the signed runtime files during installation. Players need an internet connection and do not manually collect installer slices. Raw source assets alone lack the imported resources and texture caches needed by the exported client. Large downloads use bounded GitHub-supported parts. Local master is the stable default; commit and promote the desired changes deliberately before selecting a release ref.

Push the chosen client commit through the project SSH identity. Then, with GitHub CLI authenticated as **rabbitlandsgame**, upload the generated bundle:

```powershell
python godot-client/tools/build_release.py upload --bundle "C:\rabbitlands\dist\releases\client-<full-client-commit>\release.json"
```

The upload reuses **one current client release entry**, starting as a draft. Once all replacement files are verified, it removes the previous compiled downloads. Review the draft, then repeat with **`--publish`** to publish it. Each build still records its source commit and uses a matching tag for signed update URLs; compiled version history is not retained on GitHub. The script refuses an unrelated API account, a conflicting tag, or changed local assets. It uploads only the listed player assets and leaves server rollout separate. The [packaging reference](https://github.com/rabbitlandsgame/rabbitlands-client/blob/272cefd9253ad13a9f720f2fcc63e4299356137a/docs/client-updates.md#build-both-desktop-downloads) describes prerequisites and recovery in detail. No GitHub Actions workflow is added.

The player-facing [installation guide](Access-and-Installation) links to [client Releases](https://github.com/rabbitlandsgame/rabbitlands-client/releases) and explains the Windows online setup and split Linux downloads. A draft setup's public downloads become available after the release is published; validate its signed payload locally before publication.

## Source references

- [docs/client-updates.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/272cefd9253ad13a9f720f2fcc63e4299356137a/docs/client-updates.md)
- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
