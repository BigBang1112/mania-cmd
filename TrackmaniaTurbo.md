# Trackmania Turbo command line arguments

Command line arguments of `TrackmaniaTurbo.exe` (x86), found by reading its code in Ghidra. The executable's Windows build information reports version `3.3.0`, build `2016-11-07_16_15` (SVN `70987`). The code also contains an older build string, `2016-11-03_16_00` (SVN `70945`).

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
- [Internal](#internal)
- [Where this comes from](#where-this-comes-from)

How to read the descriptions:

- No mark: read directly from the code.
- *(not traced)*: the argument is read, but what happens afterwards wasn't followed.

## Quick reference

| Task | Arguments |
|---|---|
| [Open a map, replay or link](#opening-files-and-links) | `/file`, `/url` |
| [Select a profile or supply account information](#account) | `/profile`, `/login`, `/password`, `/validation`, `/nickname`, `/uplayemail`, `/uplaypassword` |
| [Join a server](#joining) | `/join`, `/spectate`, `/joinasreferee`, `/joinpassword`, `/serverpassword`, `/lan`, `/silent`, `/team` |
| [Host a server](#hosting) | `/server`, `/allowoutdatedlightmaps` |
| [Select or rebuild a title](#titles) | `/title`, `/testtitle`, `/startuptitle`, `/createpack` |
| [Validate replays](#validatepathpath) | `/validatepath` |
| [Generate the script API documentation](#generatescriptdocfile) | `/generatescriptdoc` |
| [Shoot a video](#shootvideoreplay) | `/shootvideo` |
| [Benchmark](#bench-benchfile) | `/bench`, `/list_benchs`, `/out` |
| [Compute shadows](#shadow-computation) | `/computeallshadows`, `/LmQuality`, `/titles`, `/collections`, `/folder`, `/user`, `/useronly`, `/fullcheck`, `/upgrademaps`, `/thumbnail`, `/only_embedded` |
| [Control the window and process](#window-and-process) | `/windowless`, `/kiosk`, `/singleinst`, `/windowtitle`, `/nodaemon` |
| [Change paths](#paths-and-files) | `/usecurrentdir`, `/config`, `/ini`, `/userdir`, `/noscancache`, `/checkdataintegrity` |
| [Change VR and input settings](#graphics-input-and-audio) | `/enablehmd`, `/oculus_vr`, `/steam_vr`, `/noxinput`, `/noopenvrinput`, `/MMOne` |
| [Change network settings](#network) | `/offline`, `/lan`, `/specdelay` |
| [Develop plugins or assets](#development) | `/editplugins`, `/skinchooser`, `/autoregendata` |
| [Control logs](#logging) | `/nologs`, `/logfilename` |
| [Internal startup options](#internal) | `/parsegbx`, `/hMapFileAC` |

## Syntax

```bat
TrackmaniaTurbo.exe /switch /name=value "/name=value with spaces"
```

- Names are case-insensitive.
- The name is everything before the first `=`, and it has to match completely.
- `/name value` doesn't work, the `=` is required.
- If an argument is repeated, **the first one wins**.
- Unknown arguments are silently ignored.
- Values with spaces are quoted, as either `"/name=a b"` or `/name="a b"`.

An argument without a `/` is converted:

| Argument | Becomes |
|---|---|
| Contains `://` | `/url=<argument>` |
| Has the `.gbx` extension | `/file=<argument>` |
| Anything else | Ignored |

A bare `#join=...` is not converted. Pass it as the value of `/url` instead.

### Types

| Type | Meaning |
|---|---|
| Switch | On when given, except with the values listed below |
| Presence | On whenever given, whatever the value is |
| Number | A natural number. The default is used if it can't be parsed. |
| Text | The value as a string |
| File | A file system path, converted to the game's format |

A switch is off if its value is `0`, `false`, `no`, `n`, `f` or starts with `disab` (case-insensitive). Anything else turns it on, including an empty value and `off`.

In this document, an argument shown without a value is a switch, unless it's described otherwise.

> [!WARNING]
> The game writes its whole command line to its log, so values given to `/password`, `/uplaypassword` and `/validation` end up there in plain text. This happens before the game reads `/nologs`. Check logs before sharing them.

## Opening files and links

### `/file=<path>`

Opens an existing file. The file handler returns to the main menu, then dispatches maps and replays to their respective screens. A file that isn't in one of the game's own locations is first copied to the cache.

### `/url=<link>`

Opens a `maniaplanet://` link, or a command starting with `#`. It also **forces the game into a window**.

| Command | Action |
|---|---|
| `#join=<server>` | Join as a player |
| `#spectate=<server>` | Join as a spectator |
| `#qjoin=<server>` | Join as a player, skipping the server confirmation screen |
| `#qspectate=<server>` | Join as a spectator, skipping the server confirmation screen |
| `#joinasreferee=<server>` | Join as a referee |
| `#addbuddy=<login>` | Add a buddy |
| `#invitebuddy=<login>` | Invite a buddy |
| `#addfavorite=<server>` | Add a favorite server. `#addfavourite=` works too. |
| `#mailto=<value>` | Write a message |
| `#score=<value>` | Start a direct score challenge |
| `#opponent=<value>` | Start the campaign against an opponent |
| `#campaign=<value>` | Play a campaign |
| `#openstore=<value>` | Open the store. A `:0`, `:1` or `:2` suffix selects the mode. |
| `#menustations=<value>` | Open the stations menu |
| `#menutitle=<value>` | Open a title's menu |

The table lists commands recognized by the dispatcher. It doesn't establish whether each destination or online service is available.

A `maniaplanet://` link without a command is opened as `http://<rest>`, or as `<rest>` unchanged if it starts with `:` (the colon is removed).

## Account

| Argument | Description |
|---|---|
| `/profile=<name>` | Profile to use |
| `/login=<login>` | Account login. It goes through the login character filter. |
| `/password=<password>` | Account password |
| `/validation=<code>` | Online account validation code, read into the startup account settings |
| `/nickname=<name>` | Nickname, ignored if empty |
| `/uplayemail=<email>` | Uplay email, stored at startup *(not traced)* |
| `/uplaypassword=<password>` | Uplay password, stored at startup *(not traced)* |

These reads don't establish which arguments can sign in to a current account through Ubisoft Connect.

## Joining and hosting

### Joining

Only one of these is used, in this order of priority:

1. `/join=<server>`: as a player
2. `/spectate=<server>`: as a spectator
3. `/joinasreferee=<server>`: as a referee

An empty value is skipped. `<server>` has this format, where the brackets mark optional parts:

```text
address[:password[:lanOrPort]][@titleId]
```

- `lanOrPort` as `1` or another true boolean turns on LAN.
- `lanOrPort` as a number above 1 turns on LAN and is appended to the address as the port.
- **`address:port` doesn't work**, as the port would be taken as the password. Leave the password empty instead: `192.168.1.10::2350`.
- Everything after the first `@` is the title ID, so a password in this format can contain neither `@` nor `:`. Use `/joinpassword` for those.

These go with it:

| Argument | Description |
|---|---|
| `/joinpassword=<password>` | Server password. Takes priority over the one in `<server>`. |
| `/serverpassword=<password>` | Used if `/joinpassword` is empty or missing |
| `/lan` | LAN mode. Also affects the network settings, see [Network](#network). |
| `/silent` | Skips the startup intro and the server confirmation screen when joining. Only read when there's a server to join. |
| `/team=<team>` | `0` or `blue`, `1` or `red`. The color names are case-insensitive. |

### Hosting

| Argument | Description |
|---|---|
| `/server` | Starts the flow of hosting a server. The three join arguments and both password arguments are then not read. |
| `/allowoutdatedlightmaps` | Lets the server accept maps it would reject with `Map lightmap is not up to date` |

## Titles

### `/title=<titleId>`

**Doesn't select a different title in this build.** The game reads the ID but replaces it with `TMTurbo@nadeolabs` before the normal title lookup. The argument is also tested earlier as a switch during startup, so the overwritten value doesn't mean the entire argument is ignored.

### `/testtitle=<name>`

Takes priority over `/title`. The loader normalizes the supplied path, appends `ManiaPlanetTitle.xml`, and looks it up on the mounted `Packs` drive. If it can't load the title, it shows `Could not load the Test Title.` and quits.

### `/startuptitle=<titleId>`

The title to select in the menu after startup. If it isn't installed, the store is opened with automatic installation. The value survives a relaunch through [NextCmdLine.txt](#nextcmdlinetxt).

### `/createpack=<titleId>`

Starts the title pack build flow after profile initialization and quits when it finishes. The editor reads the title ID again when selecting the pack to build.

## Tools and automated modes

### `/validatepath=<path>`

Validates a replay, a ghost or a folder of them instead of going to the menus, then exits. It only has to be present.

- An empty value or `.` validates the `Replays` folder of the user directory.
- A file can be given by its full name or one relative to `Replays`.
- A folder is looked up in the **root of the user directory** first, then in `Replays`. `ToCheck` finds `Replays\ToCheck`, unless there's also a non-empty `ToCheck` in the root.
- Results and a summary are written to `ValidateLog.txt` in the user directory, unless `/nologs` is given.
- In windowed mode the validation dialog can be canceled.

### `/generatescriptdoc=<file>`

Writes the ManiaScript API documentation to the file, then quits. A nonempty output filename also enables `/windowless`.

### `/shootvideo=<replay>`

Shoots the video of a replay without going through the menus, then exits. Forces a window.

The value is converted to ASCII. Put a single `[Login=...]` prefix before the replay path to select a player's ghost for the generated camera.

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

`/computeallshadows` computes the lightmaps of maps by title, then quits. It forces a window. Lightmaps have to be enabled in the settings and supported by the hardware.

The shadow tool tests this as a switch, so `/computeallshadows=0` doesn't run it. A separate startup check tests only for presence when deciding whether to show the menus, so omit the argument entirely for a normal launch.

By default, it only processes maps in the game's data location and skips those with up-to-date lightmaps. These options change that:

| Option | Description |
|---|---|
| `/LmQuality=<quality>` | `Very fast`, `Fast`, `Default`, `High` or `Ultra` (case-insensitive). Anything else means `Default`. |
| `/titles=<id,id>` | Titles to process, separated by commas. Used only when there's no selected title ID. |
| `/collections=<name,name>` | Only these collections, separated by commas (case-insensitive) |
| `/folder=<path>` | Only maps whose folder path starts with this (case-insensitive) |
| `/user` | Removes the restriction to the data location, so user maps are included |
| `/useronly` | Only maps that are loose files in the user location. Implies `/user`. |
| `/fullcheck` | Doesn't skip maps with up-to-date lightmaps |
| `/upgrademaps` | Turns on map fixing for all maps, not just those with a lightmap version below 7. Implies `/fullcheck`. |
| `/thumbnail` | Always takes a new thumbnail and saves the map |
| `/only_embedded` | Lowers the cache level from 2 to 1: only the small lightmap in the map is checked and updated, not the separate lightmap cache file |

> [!CAUTION]
> This mode saves over map files, and requests write access for read-only ones. Back up the maps first.

## Window and process

### `/windowless`

- Runs without a window and opens a console.
- Turns kiosk mode off.
- If the game exits with a non-zero code, the console **waits for a key press**, which matters in scripts. The corrupt-installation exit shows an error dialog instead.

### `/kiosk`, `/kiosk=<number>`

Kiosk mode is a restricted setup for shared computers, such as public demo stations where visitors can try the game.

`/kiosk=0` leaves kiosk mode off. Bare `/kiosk` selects mode `1`; `/kiosk=2` selects mode `2`. Values above `2` fall back to `1`. `/windowless` turns kiosk mode off.

### `/singleinst`

If a game window already exists, focuses it, sends it `/url` (or `/file` if there's no URL) and exits. It also exits if another instance is running without a window that can be found.

The app's constructor enables single-instance mode by default. The argument handler only sets the flag, so `/singleinst=0` doesn't clear it.

### `/windowtitle=<text>`

**Has no effect on the window title.** The value is stored, then replaced during initialization, before the window is created. The title is read from the `WindowTitle` INI setting. The argument can still supply the caption for an early startup error.

### `/nodaemon`

**Has no effect.** It clears a flag that is already off by default.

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

| Argument | Description |
|---|---|
| `/enablehmd` | Requests headset stereoscopy during game configuration |
| `/oculus_vr` | Allows the Oculus headset backend. On by default; use `/oculus_vr=0` to skip it. |
| `/steam_vr` | Allows the SteamVR headset backend. On by default; use `/steam_vr=0` to skip it. |
| `/noxinput` | Disables XInput |
| `/noopenvrinput` | Disables OpenVR input |
| `/MMOne=<text>` | Presence enables the motion-chair initialization path and passes the value to its setup helper *(not traced)* |

When creating a headset, the game tries Oculus first and SteamVR if Oculus didn't create one. It doesn't create a headset in windowless mode.

## Network

### `/offline`

Selects the offline path during network startup. The check is made **after** the connection-to-Internet routine returns, so this switch doesn't guarantee that the startup connectivity check is skipped.

### Other settings

| Argument | Description |
|---|---|
| `/specdelay=<milliseconds>` | Spectator interpolation delay in milliseconds. The built-in default is `500` ms online and `50` ms with LAN settings. The game reads the argument when it first calculates spectator timing. |
| `/lan` | Besides LAN joining, uses LAN network settings, where the default prediction delay is `50` ms |

## Development

### `/editplugins`

Shows the `ButtonEditPlugins` button in the system toolbar.

### `/skinchooser`

Sets the flag to open the skin chooser during title initialization.

### `/autoregendata`

Enables live asset reloading.

The executable also contains an importer with arguments such as `/MaxSize` and `/NoWeld`, but the caller located here is an in-game mesh import dialog. Those switches weren't found on the main game command-line path.

## Logging

### `/nologs`

Disables some application and network logging and suppresses `ValidateLog.txt`. It doesn't prevent the startup command line from being sent to the logger.

### `/logfilename=<file>`

Stores a file name in the application settings *(not traced)*. The main log setup opens its output with an empty filename parameter; the stored value wasn't found in that call.

## NextCmdLine.txt

During an updater relaunch, the game saves `/startuptitle` to `Config\NextCmdLine.txt` in the user directory. The writer only carries over that option, as a string in the engine's text archive format.

The next launch reads and deletes the file after the initial application setup. The reader splits the stored string using Windows command-line rules and appends only tokens that start with `/`. Arguments already present on the real command line still win, and the file is read too late to replace the first pass of early startup settings.

## Internal

| Argument | Description |
|---|---|
| `/parsegbx` | Presence is checked in a branch that changes console and daemon settings. No GBX parsing or JSON output handler was found for this argument in the executable. |
| `/hMapFileAC=<handle>` | Reads a Windows handle value as a pointer during early startup *(not traced)* |

## Where this comes from

| Address | Function or code | What it reads or does |
|---|---|---|
| `1c665e4`, `753a40` | PE version resource and build info reader | Build string read by Windows startup |
| `854290` | `WinMainInternal` | Raw command-line logging, Windows splitting, file/link conversion, single-instance routing and console exit |
| `73f7f0`, `73f9a0`, `73fa10` | `CSystemCommandLine` argument routines | Name/value split, first-match lookup and switch values |
| `851900`, `851f20` | `CGbxApp` constructor and application argument handler | Application defaults and early options |
| `401840`, `401d40`, `4025e0` | Game argument handler, initialization and window check | Benchmark, video, script docs, internal handle and shadows |
| `89ae70`, `89ae00` | File lookup and `CGameCtnApp::CmdLineFile_Open` | Cache copy, map and replay dispatch |
| `8749c0`, `875290`, `876020` | URL dispatcher, setter and scheme check | Game links and commands |
| `874700`, `890f10`, `a15210` | Join parser and network startup | Account arguments, join precedence and hosting |
| `9a6fe0`, `99d930`, `162eb60` | Title startup and descriptor name initializer | Fixed retail title, test title, packs and video prefix |
| `e72a10`, `e702a0` | Validation dispatch and `CTrackMania::ReplayValidatePath` | Replays, ghosts and validation output |
| `a4aad0`, `a4b450`, `a4b980` | Benchmark and output routines | Benchmark modes, list rewrites and result files |
| `998d40`, `8a9a40` | Shadow runner and menu suppression check | Options, update rules and the separate presence check |
| `747010`, `748dc0`, `74b180` | Path and system configuration routines | Game root, user directory and launcher settings |
| `74a0e0`, `402820` | Window title initialization | INI title and replacement of the startup caption |
| `797560`, `896410`, `bbd920` | Headset and hardware setup | VR choice, stereoscopy and motion-chair startup |
| `888c37`, `9cd1c0`, `c98300` | Network startup and prediction | Offline selection, LAN settings and spectator delay |
| `9b28e8`, `877444`, `ac9b76` | Overlay setup, game startup and editor import | Plugin editing, asset reload and the in-game importer |
| `853470`, `7461e0`, `9c3ae1` | Log setup and log switches | Main log setup, application and network flags |
| `853a50`, `853d20`, `8561b0`, `a2d893` | Next-command-line file routines and updater | One-shot relaunch arguments |

The list comes from string references, decompiled consumers and a byte-by-byte scan of executable code for direct calls to the argument getters. The scan found calls outside recognized functions, including the force-windowed check at `402627`. It can miss argument names built at runtime or read by a different parser. Some transferred function names don't match the code, so the table identifies those routines by address and observed role.
