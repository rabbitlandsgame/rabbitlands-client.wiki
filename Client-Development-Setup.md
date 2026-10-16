# Client Development Setup

> **Documentation baseline:** October 15, 2026.

The public client repository contains the Godot project and its asset sources. Player packages do not require this setup; contributors use it to run and inspect the client.

If your goal is to play using your own build, start with [Build and run from source](Build-from-Source). It covers Windows and Linux using the stable branch; this contributor guide uses develop.

## Check out and open

```sh
git clone https://github.com/rabbitlandsgame/rabbitlands-client.git
cd rabbitlands-client
git switch develop
godot --editor --path godot-client
```

Use **Godot 4.7.2 stable**, with matching export templates for packaging. Keep `godot-client` and `eloria-assets` together: the project reads asset sources through `res://../eloria-assets/`. Let the first import complete before judging missing resources.

```sh
godot --path godot-client
```

The login screen accepts the server's connection settings. The client always uses verified TLS for normal connections and never falls back to plain TCP. For a local development server without TLS, use the developer option, which defaults to `127.0.0.1:2000` and is never saved as a preference:

```sh
godot --path godot-client -- --dev-plain-tcp
```

`--server=HOST` and `--port=PORT` can be added to point it at another plain local server.

A compatible server must be running. Access to the private server source and internal setup is handled by the maintainers; this public guide does not provide credentials or a bundled public backend.

## Line endings

On Windows, turn off newline conversion for the client checkout, either while cloning or in an existing clone:

```sh
git clone -c core.autocrlf=false https://github.com/rabbitlandsgame/rabbitlands-client.git
git config core.autocrlf false
```

Git for Windows enables `core.autocrlf` system-wide by default, which checks out CRLF for text files not marked `-text`; files already checked out that way keep CRLF until they are checked out again. With `false`, the bytes on disk are the committed bytes. Most text files are LF, some are CRLF or mixed, and hash-bound inputs such as map sources are marked `-text` in `.gitattributes`. Check a file before rewriting it:

```sh
git ls-files --eol godot-client/README.md
```

`i/` is the committed newline and `w/` the one on disk, for example `i/lf w/lf`. Write with the newline the file already has; Python's default text mode on Windows writes CRLF.

## Work on a change

`master` is the stable default; ongoing work uses `develop`. In the prepared workspace, develop tracks local master and pushes to origin/develop. Inspect your branch configuration before pulling. Use explicit review and merges for releases rather than assuming a push to develop publishes a player build.

Run the focused checks for the area you change. The migrated repositories do not ship GitHub Actions workflows or automatic merge gates; existing tests remain available for manual use. Start with [Client architecture](Client-Architecture) and [Testing and packaging](Client-Testing-and-Packaging).

## Source references

- [README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/README.md)
- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/godot-client/README.md)
- [docs/PROJECT-IDENTITY.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/5e59372487a396974668bed4486e1015bb495fcd/docs/PROJECT-IDENTITY.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
