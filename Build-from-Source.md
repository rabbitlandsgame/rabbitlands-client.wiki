# Build and Run from Source

> **Reviewed develop:** October 24, 2026. Use the matching client and server announced for your testing round.

You can build the public Rabbit Lands client on Windows or Linux and connect it to a compatible server. The quickest route is to run the project in Godot. You can also create a standalone game folder and archive for your own use.

These instructions use the stable **master** branch and 64-bit x86 Windows/Linux builds. If a testing round specifies a client commit or branch, use that revision instead. Building the client does not start a server or grant access to a restricted playtest; obtain the round's connection details separately.

Go to [Windows](#windows) or [Linux](#linux), then read [updates and build selection](#updates-and-build-selection) when rebuilding later.

## What you need

| Tool or resource | Run from source | Create a standalone package |
| --- | --- | --- |
| Git and a complete clone of the public client repository | Required | Required; shallow clones and downloaded source ZIPs do not provide the full build history |
| Godot 4.7.2 stable, Standard editor for your operating system | Required | Required |
| Matching Godot 4.7.2 Standard export templates | Not needed | Required for the target platform |
| Python 3.11 or newer | Not needed | Required; the Windows example uses Python 3.13 |
| NumPy, Pillow, and zstandard in a Python virtual environment | Not needed | Installed below for the map-texture packaging step and its cache |
| Free disk space | Checkout and Godot import cache | Also a separate build checkout, texture cache, game folder, and archive |

Use the [official Godot 4.7.2 download page](https://godotengine.org/download/archive/4.7.2-stable/) and choose **Standard**, since Rabbit Lands uses GDScript. The game does not require compiling the Godot engine. Get Git from its [official downloads](https://git-scm.com/downloads/).

The repository includes a large asset collection. Let cloning and the first import finish. Keep `godot-client` and `eloria-assets` together inside the checkout: the client reads both directories.

## Windows

### Install the tools

Install Git for Windows, then reopen PowerShell so `git --version` works. Download the **Windows x86_64 Standard** Godot 4.7.2 ZIP and extract the entire editor folder. This example uses `C:\Tools\Godot-4.7.2`; change the path if you extracted it elsewhere.

```powershell
$RabbitLandsGodot = 'C:\Tools\Godot-4.7.2\Godot_v4.7.2-stable_win64_console.exe'
& $RabbitLandsGodot --version
```

Confirm the version begins with **4.7.2.stable**. Use the console executable in these commands so import and build messages are visible.

### Download and run the client

Use a fresh folder. If you already have a checkout, use the updating instructions below instead of cloning on top of it.

```powershell
$RabbitLandsSourceRoot = Join-Path $env:USERPROFILE 'Games\RabbitLandsSource'
New-Item -ItemType Directory -Path $RabbitLandsSourceRoot -Force | Out-Null
Set-Location $RabbitLandsSourceRoot
git clone --config core.longpaths=true --branch master https://github.com/rabbitlandsgame/rabbitlands-client.git
Set-Location rabbitlands-client
git rev-parse HEAD
& $RabbitLandsGodot --editor --path godot-client
```

The editor opens the project and imports assets. Wait for that work to settle, then press **F5 / Run Project** to open the game. You can also close the editor and run directly from the same PowerShell window:

```powershell
& $RabbitLandsGodot --path godot-client
```

Enter the supplied host, port, and TLS setting on the login screen. If a server enforces packaged build declarations, use the standalone route below or its supplied package rather than expecting an editor launch to satisfy that policy.

### Create a standalone Windows package

Install **64-bit Python 3.13** from [Python's Windows downloads](https://www.python.org/downloads/windows/) and confirm `py -3.13 --version`. In Godot, open **Editor → Manage Export Templates** and install the matching 4.7.2 Standard templates, including Windows x86_64. [Godot's export guide](https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html) explains template installation.

Close the game and editor. From the `rabbitlands-client` folder, in the same PowerShell session with `$RabbitLandsGodot` set:

```powershell
py -3.13 -m venv ..\build-tools
$RabbitLandsBuildPython = (Resolve-Path ..\build-tools\Scripts\python.exe).Path
& $RabbitLandsBuildPython -m pip install numpy Pillow zstandard
& $RabbitLandsBuildPython godot-client/tools/package_client.py --platform windows --ref HEAD --godot $RabbitLandsGodot --no-client-updates
```

This creates a folder named `RabbitLands-Windows-<date>-<commit>` and a ZIP under `..\dist`, beside the source checkout. Use the exact output path printed at the end. Open that folder and double-click **RabbitLands.bat**. Keep `app`, `eloria-assets`, and the launchers together. A ZIP must be fully extracted before playing.

The script uses a separate build checkout and generates the export settings itself. Use this packaging route so loose models, external world assets, credits, and build identity are included. Exporting only an executable or PCK from the editor is not the complete Rabbit Lands package.

## Linux

### Install the tools

Install Git and an archive extractor through your distribution. On Debian/Ubuntu, the following also installs the optional packaging prerequisites:

```sh
sudo apt update
sudo apt install git unzip python3 python3-venv
```

Download the **Linux x86_64 Standard** Godot 4.7.2 ZIP from the official version page. Extract it into a user-owned folder and make the editor executable:

```sh
mkdir -p "$HOME/Applications/Godot-4.7.2"
unzip "$HOME/Downloads/Godot_v4.7.2-stable_linux.x86_64.zip" -d "$HOME/Applications/Godot-4.7.2"
rabbitlands_godot="$HOME/Applications/Godot-4.7.2/Godot_v4.7.2-stable_linux.x86_64"
chmod +x "$rabbitlands_godot"
"$rabbitlands_godot" --version
```

Adjust the download location if your browser used a different folder. Confirm **4.7.2.stable**. A distribution's `godot` package may be a different version; these commands deliberately use the downloaded editor's full path.

### Download and run the client

```sh
mkdir -p "$HOME/Games/RabbitLandsSource"
cd "$HOME/Games/RabbitLandsSource"
git clone --branch master https://github.com/rabbitlandsgame/rabbitlands-client.git
cd rabbitlands-client
git rev-parse HEAD
"$rabbitlands_godot" --editor --path godot-client
```

Wait for the asset import, then press **F5 / Run Project**. Alternatively, close the editor and run from the same terminal:

```sh
"$rabbitlands_godot" --path godot-client
```

Use the testing round's login settings. Keep **Encrypted connection (TLS)** enabled when its endpoint requires it. A public client checkout does not include the private server or a local account database.

### Create a standalone Linux package

Check `python3 --version` is **3.11 or newer**. In Godot, use **Editor → Manage Export Templates** to install the matching 4.7.2 Standard templates, including Linux x86_64. Close the game and editor, then run from the `rabbitlands-client` folder:

```sh
python3 -m venv ../build-tools
../build-tools/bin/python -m pip install numpy Pillow zstandard
../build-tools/bin/python godot-client/tools/package_client.py --platform linux --ref HEAD --godot "$rabbitlands_godot" --no-client-updates
```

The output is `../dist/RabbitLands-Linux-<date>-<commit>` and a `.tar.gz` archive. Open the exact folder printed by the tool. From inside that game folder:

```sh
chmod +x RabbitLands.sh app/RabbitLands.x86_64
./RabbitLands.sh
```

The tarball preserves executable permissions when extracted with the usual Linux tools. Keep the full folder together. The packaging tool's current automatic Linux startup check expects **WSL Ubuntu-24.04** and can be skipped on a native Linux host. Launch the resulting game yourself and confirm its login screen and connection to the intended server; do not count a skipped check as successful runtime testing.

## Updates and build selection

`--ref HEAD` packages the current **committed** checkout. It does not package uncommitted edits. The commands explicitly select `HEAD` because the tool's own default is `origin/develop`.

Personal packages use **`--no-client-updates`**. This creates an ordinary manual-update package without requiring the project's private release signing key. When the server requires a newer client, update the source and rebuild, or install the supplied official package. It still declares its build history and remains subject to the server's compatibility policy.

For an unmodified master checkout, close the client/editor, then update from the repository root:

```sh
git switch master
git pull --ff-only origin master
```

Reopen Godot to import changed assets, or repeat your platform's packaging command. If staff specify a release commit instead, check out that exact client commit before packaging. If Git reports local edits or a merge problem, resolve those deliberately rather than discarding your work.

## Common problems

| Symptom | What to check |
| --- | --- |
| Git, Python, or Godot cannot be found | Reopen the terminal after installation. Verify the commands and the full editor path; on Windows set `$RabbitLandsGodot` again in a new PowerShell session. |
| Linux Python has no venv module | Install your distribution's `python3-venv` package and repeat virtual-environment creation. |
| Export templates are missing | Install 4.7.2 Standard templates for the selected target in the same user account running the build. |
| Packaging requests a signing key | Include `--no-client-updates` for this personal-build route. |
| Shallow history or no Git metadata | Clone normally with Git; a source ZIP or shallow clone is insufficient for packaging. |
| Windows reports a path is too long | Use a shorter checkout location. The Windows clone command enables Git's long-path support for this checkout; Godot and other tools can still have their own limits. |
| The output already exists | The package tool protects existing output. Use its help and choose a separate output folder when preserving an earlier build. |
| Import errors identify JPEG data in PNG files | This is a known source-asset issue in the migrated snapshot. See [Client testing and packaging](Client-Testing-and-Packaging); include the exact files in a report. |
| Blank/blue world or a renderer failure | Try Compatibility rendering and read [Troubleshooting](Troubleshooting). |
| Login rejects the version | Use the client commit supplied for that round. An editor run without generated build metadata may need replacing with a packaged build. |

To try OpenGL Compatibility directly, add `--rendering-method gl_compatibility --rendering-driver opengl3` before any game arguments, for example:

```powershell
& $RabbitLandsGodot --path godot-client --rendering-method gl_compatibility --rendering-driver opengl3
```

```sh
"$rabbitlands_godot" --path godot-client --rendering-method gl_compatibility --rendering-driver opengl3
```

For packaging failures, retain the build logs under `../dist/.build/logs`. Review personal paths before sharing them. Include `git rev-parse HEAD`, operating system, Godot/Python versions, the failed step, and its exact error in [a problem report](Reporting-Problems).

## Contribute on develop

Use master for the stable source baseline and the revision announced by a testing round for compatibility. For client development, inspect your branch state, then choose develop deliberately. A develop push does not itself publish a playable client.

Run focused checks for the changed area. The current develop tree includes master-triggered and manually dispatched desktop release workflows; historical test suites remain optional rather than mandatory merge gates. Release signing, private server rollout and key custody are maintainer operations.

[Architecture](Client-Architecture) · [UI and controls](Client-UI-and-Controls) · [Assets and worlds](Client-Assets-and-Worlds) · [Networking](Client-Networking) · [Testing and packaging](Client-Testing-and-Packaging)

### Line endings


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

## Source references

- [README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/README.md)
- [godot-client/README.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/godot-client/README.md)
- [godot-client/tools/package_client.py](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/godot-client/tools/package_client.py)
- [godot-client/tools/client_release.py](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/godot-client/tools/client_release.py)
- [godot-client/tools/build_vram_textures.py](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/godot-client/tools/build_vram_textures.py)

---

[Wiki home](Home) · [Project identity](Project-Identity)
