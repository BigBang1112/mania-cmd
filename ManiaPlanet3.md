# ManiaPlanet 3 command line arguments

Command line arguments of `ManiaPlanet_logs.exe` (32-bit), game version `3.3.0`, Windows build `2015-07-03_17_43` (SVN `62711`). The regular `ManiaPlanet.exe` in the same installation is build `2015-06-18_15_10` (SVN `62401`). The descriptions come from reading the logging build in Ghidra, with selected startup checks compared against the regular executable. The examples weren't run.

- [Quick reference](#quick-reference)
- [Syntax](#syntax)
- [Opening files and links](#opening-files-and-links)
- [Account](#account)
- [Joining and hosting](#joining-and-hosting)
- [Titles](#titles)
- [Tools and automated modes](#tools-and-automated-modes)
- [Shadow computation](#shadow-computation)
- [Window and process](#window-and-process)
- [Paths and files](#paths-and-files)
- [Graphics, input and audio](#graphics-input-and-audio)
- [Network](#network)
- [Development](#development)
- [Logging](#logging)
- [NextCmdLine.txt](#nextcmdlinetxt)
- [Where this comes from](#where-this-comes-from)

## Quick reference

| Task | Arguments |
|---|---|
| [Open a map, replay or link](#opening-files-and-links) | `/file`, `/url` |
| [Select a profile or supply account details](#account) | `/profile`, `/login`, `/password`, `/validation`, `/nickname` |
| [Join a server](#joining) | `/join`, `/spectate`, `/joinasreferee`, `/joinpassword`, `/serverpassword`, `/lan`, `/silent`, `/team` |
| [Host a server](#hosting) | `/server`, `/allowoutdatedlightmaps` |
| [Start in a title](#titles) | `/title`, `/testtitle`, `/startuptitle` |
| [Validate replays](#validatepathpath) | `/validatepath` |
| [Stored replay-tool paths](#checksolorecordsfile-and-buildofficialreplayspath) | `/checksolorecords`, `/buildofficialreplays` |
| [Generate the script API documentation](#generatescriptdocfile) | `/generatescriptdoc` |
| [Shoot a video](#shootvideoreplay) | `/shootvideo` |
| [Benchmark](#bench-benchfile) | `/bench`, `/list_benchs`, `/out` |
| [Compute shadows](#shadow-computation) | `/computeallshadows`, `/LmQuality`, `/titles`, `/collections`, `/folder`, `/user`, `/useronly`, `/fullcheck`, `/thumbnail`, `/only_embedded` |
| [Control the window and process](#window-and-process) | `/windowless`, `/kiosk`, `/singleinst`, `/windowtitle`, `/nodaemon` |
| [Change paths](#paths-and-files) | `/usecurrentdir`, `/config`, `/ini`, `/userdir`, `/noscancache`, `/checkdataintegrity` |
| [Change graphics and audio](#graphics-input-and-audio) | `/enablehmd`, `/Oculus` |
| [Develop plugins or reload assets](#development) | `/editplugins`, `/skinchooser`, `/autoregendata` |
| [Control logs](#logging) | `/nologs`, `/logfilename` |

## Syntax

```bat
ManiaPlanet_logs.exe /switch /name=value "/name=value with spaces"
```

- Names are case-insensitive.
- The name is everything before the first `=`, and it has to match completely.
- `/name value` doesn't work, the `=` is required.
- If an argument is repeated, **the first one wins**.
- Unknown arguments are silently ignored.
- Values with spaces are quoted, as either `"/name=a b"` or `/name="a b"`.

An argument that doesn't start with `/` can be converted:

| Argument | Becomes |
|---|---|
| Contains `://` | `/url=<argument>` |
| Has the `.gbx` extension | `/file=<argument>` |
| Anything else | Ignored |

### Types

| Type | Meaning |
|---|---|
| Switch | On when given, except with the values listed below |
| Presence | On whenever given, whatever the value is |
| Number | A natural number. The default is used if it can't be parsed. |
| Text | The value as a string |
| File | A file system path, converted to the game's format |

A switch is off if its value is `0`, `false`, `no`, `n`, `f` or starts with `disab` (case-insensitive). Anything else turns it on, including an empty value and `off`.

A bare argument and one with an empty value both supply an empty string. A presence check can still act on that argument. For example, `/bench=` starts benchmarking, but `/validatepath=` doesn't start validation.

> [!WARNING]
> The game logs its whole command line before applying `/nologs`. Values given to `/password`, `/validation` and the server password arguments can appear in plain text. Check logs before sharing them.

## Opening files and links

### `/file=<path>`

Opens a map or replay at startup. The game identifies the file by its Gbx class. It sends a map to the play-map flow and a replay to the replay flow. Use a full path when opening a file outside the game's directories.

### `/url=<link>`

Opens a ManiaPlanet link. The `maniaplanet://` handler recognizes these commands:

| Command | What the game does with it |
|---|---|
| `#join=<server>` | Join as a player |
| `#spectate=<server>` | Join as a spectator |
| `#qjoin=<server>` | Join as a player, skipping the server confirmation screen |
| `#qspectate=<server>` | Join as a spectator, skipping the server confirmation screen |
| `#joinasreferee=<server>` | Join as a referee |
| `#addbuddy=<login>` | Send a buddy request |
| `#invitebuddy=<email>` | Invite someone by email |
| `#addfavorite=<server>` | Mark a server as a favorite and refresh its information. `#addfavourite=` works too. |
| `#mailto=<login>` | Pass the login to the messenger flow |
| `#score=<value>` | Pass the score and map details to the direct-score flow |
| `#opponent=<value>`, `#campaign=<map>@<title>` | Open the official-campaign flow |
| `#menutitle=<page>@<title>` | Load the title and select a page of its menu |
| `#menustations=<page>` | Select a page of the stations menu |
| `#openstore=<value>` | Open the title purchase flow |

A ManiaPlanet link without a command is turned into an HTTP address for the in-game browser. If the part after `maniaplanet://` starts with `:`, the extra colon is removed and the rest is used without adding `http://`.

## Account

| Argument | Description |
|---|---|
| `/profile=<name>` | Profile to use |
| `/login=<login>` | Account login. It goes through the login character filter. |
| `/password=<password>` | Account password |
| `/validation=<code>` | Online account validation code |
| `/nickname=<nickname>` | Nickname to use, ignored if empty |

## Joining and hosting

### Joining

Only one of these is used, in this order of priority:

1. `/join=<server>`: as a player
2. `/spectate=<server>`: as a spectator
3. `/joinasreferee=<server>`: as a referee

`<server>` has this format, where the brackets mark optional parts:

```text
address[:password[:lanOrPort]][@titleId]
```

- `lanOrPort` as `1` or another true boolean turns on LAN.
- `lanOrPort` as a number above 1 turns on LAN and is appended to the address as the port.
- **`address:port` doesn't work**, as the port would be taken as the password. Leave the password empty instead: `192.168.1.10::2350`.
- Everything after the first `@` is the title ID, so a password in this format can contain neither `@` nor `:`. Use `/joinpassword` for those.

| Argument | Description |
|---|---|
| `/joinpassword=<password>` | Server password. Takes priority over the one in `<server>`. If both are nonempty and differ, the game raises an assertion before applying the override. |
| `/serverpassword=<password>` | Used if `/joinpassword` is empty or missing |
| `/lan` | LAN mode. Also affects the network settings, see [Network](#network). |
| `/silent` | Skips the server confirmation screen when joining. It's read when a join target is present. |
| `/team=<team>` | `0` or `blue`, `1` or `red`. The color names are case-insensitive. |

### Hosting

| Argument | Description |
|---|---|
| `/server` | Starts the flow of hosting a server. The three join arguments and both password arguments are then not read. |
| `/allowoutdatedlightmaps` | Lets the server accept maps it would reject with `Map lightmap is not up to date` |

## Titles

### `/title=<titleId>`

Starts in single title mode. This is a title ID, not a window title. Use `/testtitle` for a title being edited.

### `/testtitle=<name>`

Starts in single title mode with a local work title. Takes priority over `/title`. If it can't be loaded, an error is shown and the game quits.

### `/startuptitle=<titleId>`

Sets the startup title selection separately from single title mode. The value survives a relaunch through [NextCmdLine.txt](#nextcmdlinetxt).

## Tools and automated modes

### `/validatepath=<path>`

Validates a replay or a folder of replays at startup, then exits. A relative filename is looked up in `Replays`. Use `/validatepath=.` for the whole `Replays` folder. An empty value doesn't start validation.

The folder scan looks for replay records, not standalone ghosts. Results and a summary are written to `ValidateLog.txt` in the user directory. The validator opens this file itself; it doesn't check `/nologs` there.

### `/checksolorecords=<file>` and `/buildofficialreplays=<path>`

Both arguments are read as file paths and copied into separate game-object fields *(no reader found)*. The startup and replay-validation code inspected doesn't use either field to run a check, build replays, or write a result file.

Neither is a switch or a modifier for [`/validatepath`](#validatepathpath). The validator starts when its own path field is nonempty and receives that path, not either of these values.

### `/generatescriptdoc=<file>`

Writes the ManiaScript API documentation to the named file during initialization. A relative filename is opened against the process's working directory. **An existing output file can be overwritten.**

The game continues normal startup after the export. If the file can't be opened, it skips the write and still continues startup. This argument doesn't quit the game or make it windowless.

### `/shootvideo=<replay>`

Shoots the video of a replay without going through the menus, then exits. Forces a window.

- The name is either a full one or relative to `Replays`.
- Several replays can be given, separated by `;`. Quote the argument in shells where `;` has a meaning.

Put a single `[Login=...]` prefix before the first replay path. It tells the generated camera which player's ghost to follow in every replay in the list.

```bat
ManiaPlanet_logs.exe "/shootvideo=[Login=somelogin]First.Replay.Gbx;Second.Replay.Gbx"
```

The entire value, including the login and replay paths, is converted to ASCII.

### `/bench`, `/bench=<file>`

Runs benchmark mode and exits when it finishes.

- With `/bench=<file>`, the game benchmarks that replay. Give a full path or one relative to `Replays`. For example, `/bench=0` looks for a replay file named `0`.
- With `/bench` or `/bench=` and no `/list_benchs` filename, the game forces windowed mode and runs the graphics benchmark. It saves the result to `GfxDevicePerfs.txt`.

### `/list_benchs=<file>`

Benchmarks the replays in a text file with one name per line. Lines starting with `//` are skipped. A file given to `/bench` takes priority over the list.

> [!CAUTION]
> **The list file is overwritten.** It's written back with the results added as `//` comments, even if it was read-only. Use a copy.

### `/out=<file>`

The file name for the results of `/bench=<file>`, inside the `Bench` folder. The default is `Bench000.txt` and so on. It isn't used with a list.

## Shadow computation

`/computeallshadows` computes the lightmaps of maps by title, then quits. Lightmaps have to be enabled in the settings and supported by the hardware.

By default, it only processes maps in the game's data location and skips those with up-to-date lightmaps. These options change that:

| Option | Description |
|---|---|
| `/LmQuality=<quality>` | `Very fast`, `Fast`, `Default`, `High` or `Ultra` (case-insensitive). Anything else means `Default`. |
| `/titles=<id,id>` | Titles to process, separated by commas |
| `/collections=<name,name>` | Only these collections, separated by commas (case-insensitive) |
| `/folder=<path>` | Filters maps by folder path |
| `/user` | Removes the restriction to the data location, so user maps are included |
| `/useronly` | Only maps that are loose files in the user location. Implies `/user`. |
| `/fullcheck` | Doesn't skip maps with up-to-date lightmaps |
| `/thumbnail` | Takes a new thumbnail and saves the map |
| `/only_embedded` | Lowers the cache level from 2 to 1: only the small lightmap in the map is checked and updated, not the separate lightmap cache file |

> [!CAUTION]
> This mode saves over map files, and requests write access for read-only ones. Back up the maps first.

## Window and process

### `/windowless`

Runs without a game window and opens a console. Some automated tools still require graphics. If the game exits with a non-zero code, the console can **wait for a key press**, which matters in scripts.

### `/kiosk`, `/kiosk=<number>`

Selects kiosk mode. `/kiosk=0` leaves it off, bare `/kiosk` selects mode `1`, and `/kiosk=2` selects mode `2`. Values above `2` trigger an assertion and fall back to `1`.

### `/singleinst`

If a game window already exists, focuses it, sends it `/url` (or `/file` if there's no URL) and exits.

### `/windowtitle=<text>`

Sets the early startup caption. Normal initialization also reads `WindowTitle` from the INI, so the argument isn't a reliable way to override the caption of the game window.

### `/nodaemon`

Clears the daemon flag. No Windows detach or fork controlled by this flag was found in the entry point.

## Paths and files

| Argument | Description |
|---|---|
| `/usecurrentdir` | Uses the current directory instead of the executable's |
| `/config=<file>` | Selects the `.SystemConfig.Gbx` file for launcher settings such as graphics and audio. The path is relative to `Config` in the user directory. `/config=Low` selects `Low.SystemConfig.Gbx`. The default is `Default.SystemConfig.Gbx`. |
| `/ini=<file>` | Replaces `Nadeo.ini`. Appended to the root, so it has to be a **relative path**. If it can't be used, startup fails. |
| `/userdir=<path>` | User directory, see below |
| `/noscancache` | Doesn't use the file scan cache |
| `/checkdataintegrity` | Makes the updater verify the checksums of files |

Values of `/userdir`:

| Value | User directory |
|---|---|
| Empty or `userdocs` | The one from the ini file (the default) |
| `exe` | `<root>\UserData`, and the common directory becomes `<root>\CommonData` |
| Anything else | That path |

## Graphics, input and audio

`/enablehmd` is read by the graphics and OpenAL configuration paths. `/Oculus` is checked separately by the VR code. These checks don't establish that a current headset or runtime will work with this build.

## Network

`/lan` selects LAN joining and makes the game use LAN network settings. The command-line login and server selection are separate from the network tunnel's internal `/hMapFileAC=<handle>` parameter, which reads a shared-memory handle rather than a path.

## Development

| Argument | Description |
|---|---|
| `/editplugins` | Enables the plugin-editing button in the system overlay. Also affects the permission check for privileged Manialink script APIs. |
| `/skinchooser` | Opens the skin editor menu once after startup |
| `/autoregendata` | Enables live asset reloading at startup |

## Logging

### `/nologs`

Skips the separate `Logs\ConsoleLog.<pid>.txt` file and changes network logging. It doesn't stop the early command-line entry in the main diagnostic log or prevent replay validation from opening `ValidateLog.txt`.

### `/logfilename=<file>`

A fixed name for the log file, instead of `ManiaPlanetLog-<date>.txt`. This also skips the cleanup that keeps the number of old logs at 10. The normal log location is the user directory.

## NextCmdLine.txt

After the early initialization, the game reads and deletes `Config\NextCmdLine.txt` in the user directory, then appends the stored arguments.

- The real command line takes priority, as the first occurrence of an argument wins.
- Only arguments starting with `/` are taken, without the conversion of files and links.
- Arguments that are read earlier don't work from this file, such as `/windowless` or the paths.

The game itself only writes `/startuptitle` to it, when it exits to run the launcher. The contents are a string in the engine's text archive format.

## Where this comes from

| Address | Function or code | What it reads or does |
|---|---|---|
| `775850`, `8b26b0` | Windows build information readers | Reads the build from the executable's version resource |
| `8b2d50`, `75af00`, `75b040`, `75b0e0` | `WinMainInternal` and argument parser | Command-line logging, file and URL conversion, name matching and switch values |
| `8afe10`, `401cc0`, `402e90` | Application argument handling and game initialization | Process settings, automated modes, video login prefix and script documentation writer |
| `4033b8`, `4033f6`, `8c98f0`, `8ca2c0` | Replay-tool path copies and `CGameApp` constructor/destructor | Writes and cleanup for the string fields at offsets `0xc4` and `0xcc`; the validator uses the separate field at `0xbc` |
| `403751`, `71cbc0`, `4039e8`, `8b3a9d` | Script documentation export and normal startup | Writes the API descriptions, calls the game's normal start routine, then enters the Windows main loop |
| `8cc510`, `8cc7f0`, `8cd1e0`, `8eec10` | File and URL handlers | Join syntax, registered URL commands and Gbx file dispatch |
| `b449c0`, `aad000`, `a66250` | Startup account and network command handlers | Profile, login, join/host precedence and LAN settings |
| `a30b00`, `a2b750` | Title startup and shadow computation | Title overrides and lightmap processing |
| `b3c3e0`, `b3b620`, `b656b0`, `b664e0`, `b66a90`, `ec0270`, `ebde90` | Game loop, replay tools and benchmark writers | Video sequencing, benchmark priority and output, replay validation |
| `763440`, `7675a0`, `900660`, `ac6070` | Path, configuration and cache setup | Root, INI, user directory, scan cache and integrity checks |
| `8b07f0`, `8b1b60`, `8b2500`, `8b2790`, `8b51a0` | Log and relaunch file routines | Output files, rotation, next-launch argument read and write |

Addresses are for the logging executable (SHA-256 `3a18f4cd78a340cd89a7a5aa217313039e636a46dbc101b78931ed910886c917`). Both executables also contain the older compiled-in build string `2015-06-16_18_00` (SVN `61962`); the Windows startup reads the build from the version resource.

The inventory comes from string references, decompiled consumers and direct cross-references to the argument getters. It can miss dynamically built names and options that use another parser. The regular executable (SHA-256 `1399f76621c6cc3f3f3a3a84abf8b62dee6b7ff1cbce1398bcfb8eb99cef37b0`) was checked for the main startup argument reads, not for every downstream behavior.

For the two stored replay-tool paths, the search checked references to the argument names, followed the copies into the game object, and inspected direct field accesses in the application and game code, including startup and replay validation. That search can't rule out an indirect reader.
