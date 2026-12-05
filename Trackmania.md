# Trackmania command line arguments

Command line arguments of `Trackmania.exe` (x64), found by reading its code in Ghidra. The executable identifies itself as version `3.3.0`, build `2026-01-28_13_00` (`128130-6dda3728e91`). None of the arguments were tested by running the game.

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
- [Open questions](#open-questions)
- [Where this comes from](#where-this-comes-from)

How to read the descriptions:

- No mark: read directly from the code.
- *(inferred)*: based on names or surrounding code.
- *(not traced)*: the argument is read, but what happens afterwards wasn't followed.

## Quick reference

| Task | Arguments |
|---|---|
| [Open a map, replay or link](#opening-files-and-links) | `/file`, `/url`, `/directlink` |
| [Select a profile or supply account information](#account) | `/profile`, `/login`, `/password`, `/validation`, `/nickname`, `/uplayemail`, `/uplaypassword` |
| [Join a server](#joining) | `/join`, `/spectate`, `/joinpassword`, `/serverpassword`, `/lan`, `/silent`, `/team` |
| [Host a server](#hosting) | `/server`, `/game_settings`, `/match_settings`, `/start_map_index`, `/serverplugin`, `/consolededicatedserver`, `/allowoutdatedlightmaps` |
| [Select or rebuild a title](#titles) | `/title`, `/startuptitle`, `/createpack` |
| [Read a Gbx as JSON](#parsegbxfile) | `/parsegbx`, `/parsegbxoptions`, `/outfile` |
| [Resave a Gbx or process a pack or skin](#resavegbxfile) | `/resavegbx`, `/optimizeskin`, `/strippack`, `/outfile`, `/maxsize` |
| [Validate replays](#validatepathpath) | `/validatepath`, `/checksolorecords` |
| [Generate the script API documentation](#generatescriptdocfile) | `/generatescriptdoc`, `/editplugins` |
| [Shoot a video or benchmark](#shootvideoreplay) | `/shootvideo`, `/bench`, `/list_benchs`, `/out` |
| [Compute shadows](#shadow-computation) | `/computeallshadows`, `/LmQuality`, `/titles`, `/collections`, `/folder`, `/fullcheck`, `/upgrademaps`, `/thumbnail`, `/only_embedded`, `/author_nadeo` |
| [Control the window and process](#window-and-process) | `/windowless`, `/inputless`, `/kiosk`, `/singleinst`, `/windowtitle`, `/nodaemon` |
| [Change paths](#paths-and-files) | `/usecurrentdir`, `/config`, `/ini`, `/userdir`, `/noscancache`, `/checkdataintegrity`, `/forceupdaterfiles` |
| [Change graphics, input and audio](#graphics-input-and-audio) | `/viewport`, `/enablehmd`, `/noxinput`, `/noopenvrinput` |
| [Change network settings](#network) | `/offline`, `/proxy`, `/ubiservices_proxy`, `/lan`, `/loopback` |
| [Develop plugins or run a startup script](#development) | `/editplugins`, `/additionalpluginurl`, `/StartupScript`, `/forcestationurl`, `/skinchooser`, `/autoregendata` |
| [Control logs](#logging) | `/nologs`, `/logfilename` |
| [Internal startup options](#internal-startup-options) | `/smoketest`, `/record_session`, `/videosource`, `/videosource_only_screenblocks`, `/ads_score`, `/ads_staging`, `/ads_dev`, `/ads_debuglog` |

## Syntax

```bat
Trackmania.exe /switch /name=value "/name=value with spaces"
```

- Names are case-insensitive.
- The name is everything before the first `=`, and it has to match completely.
- `/name value` doesn't work, the `=` is required.
- If an argument is repeated, **the first one wins**.
- Unknown arguments are silently ignored.

An argument without a `/` is converted:

| Argument | Becomes |
|---|---|
| Contains `://` | `/url=<argument>` |
| Starts with `#` | `/url=<argument>` |
| Has the `.gbx` extension | `/file=<argument>` |
| Anything else | Ignored |

The argument reader also skips tokens that start with `//`. Quote the whole argument if the value has spaces.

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
> The system configuration code logs the parsed command line. It replaces values with `REDACTED` for names containing `password`, but not for `/validation`, `/uplayemail` or a password embedded in `/join` or `/url`. Check logs before sharing them.

## Opening files and links

### `/file=<path>`

Opens an existing file. The game recognizes replay and map classes and sends them to the replay and map flows, respectively. If the file isn't in one of the game's own locations, the game first tries to copy it into its cache.

### `/url=<link>`

Opens a `trackmania://` link, or a command starting with `#`. It also accepts `maniaplanet://` as a link scheme and **forces the game into a window**.

| Command | Action |
|---|---|
| `#join=<server>` | Join as a player |
| `#spectate=<server>` | Join as a spectator |
| `#qjoin=<server>` | Join as a player, skipping the server confirmation screen |
| `#qspectate=<server>` | Join as a spectator, skipping the server confirmation screen |
| `#addbuddy=<login>` | Add a buddy |
| `#invitebuddy=<login>` | Invite a buddy |
| `#addfavorite=<server>` | Add a favorite server. `#addfavourite=` works too. |
| `#score=<value>` | Start a direct score challenge |
| `#opponent=<value>` | Start the campaign against an opponent |
| `#campaign=<value>` | Play a campaign |
| `#openstore=<value>` | Open the store. A `:0`, `:1` or `:2` suffix selects the mode. |
| `#menustations=<value>` | Open the stations menu |
| `#menutitle=<value>` | Open a title's menu |
| `#channel=<value>` | Open a channel |
| `#channel_server=<value>` | Join a channel server |
| `#channel_server_spectate=<value>` | Spectate a channel server |

These are the commands the dispatcher recognizes, not a guarantee that every destination is available in this build. Server links use the same address parser as [Joining](#joining).

A `trackmania://` link without a command is opened as `http://<rest>`, or as `<rest>` unchanged if it starts with `:` (the colon is removed).

### `/directlink=<value>`

The startup helpers read this as text, separately from `/url`. They can save it into `directlink.txt` or read that file when the option is empty. The later handling of the value wasn't fully traced.

## Account

| Argument | Description |
|---|---|
| `/profile=<name>` | Profile to use |
| `/login=<login>` | Account login, read into the startup account settings |
| `/password=<password>` | Account password |
| `/validation=<code>` | Validation code, stored at startup *(not traced)* |
| `/nickname=<name>` | Nickname, read into the startup account settings |
| `/uplayemail=<email>` | Uplay email. If given without a password, the startup code can prompt for one. |
| `/uplaypassword=<password>` | Uplay password, read into the startup account settings *(not traced)* |

These reads don't establish which arguments can sign in to a current account through Ubisoft Connect.

## Joining and hosting

### Joining

Only one of these is used, in this order of priority:

1. `/join=<server>`: as a player
2. `/spectate=<server>`: as a spectator

`<server>` has this format, where the brackets mark optional parts:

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
| `/silent` | Makes joining silent. The join code only reads it when windowless or when there's a server to join. Other startup code also reads it, including GPU cache installation. |
| `/team=<team>` | `0` or `blue`, `1` or `red`. The color names are case-insensitive. |

`/inputless` makes joining silent without `/silent`. An explicit `/offline` also sets the LAN flag for this join path.

### Hosting

| Argument | Description |
|---|---|
| `/server` | Starts the flow of hosting a server |
| `/game_settings=<file>` | Fallback name for the match settings file |
| `/match_settings=<file>` | Match settings file. Takes priority over `/game_settings` when both are given. |
| `/start_map_index=<number>` | Sets the next map index after the hosting settings are loaded |
| `/serverplugin=<script>` | Reads a server plugin script name in the network configuration |
| `/allowoutdatedlightmaps` | Lets the server accept maps it would reject with `Map lightmap is not up to date` |
| `/consolededicatedserver` | Selects dedicated-server handling in network initialization *(not traced)* |

## Titles

### `/title=<titleId>`

**Doesn't select a different title in this build.** The game reads the ID into its startup title field, then overwrites that field with `Trackmania`.

### `/startuptitle=<titleId>`

Reads a separate title ID for startup and applies the game's title ID remapping. This doesn't change the fixed `Trackmania` title above.

### `/createpack=<titleId>`

Starts the title pack creation flow after profile initialization. The editor code reads the title ID and looks up the pack before rebuilding it. This isn't one of the standalone file tools below.

## Tools and automated modes

The four early file tools run before normal game startup. If more than one is present, the first one in this list runs: `/parsegbx`, `/resavegbx`, `/optimizeskin`, `/strippack`. They are selected by presence, not by the boolean value of the argument.

### `/parsegbx=<file>`

Reads one `.Gbx` file or one `.Pack.Gbx` title pack, and prints a JSON summary to standard output, then exits before normal game startup. The input is opened read-only. Give an absolute path or a path relative to the process's working directory. Quote the whole argument if the path contains spaces.

Use `/outfile=<file>` to write the result to a file instead. Leaving it empty or using `/outfile=stdout` sends the JSON to standard output. The exit code is `0` on success and `1` for input or output errors. Diagnostics such as an unsupported file type go to standard error.

Every JSON summary has `ClassId`, an eight-digit hexadecimal string, and `ClassName`. The code adds map metadata (including medal times, lightmap version and lap count), a `Ghosts` array for replays, and a `Dependencies` array for supported classes. Packs have a `TitlePack` object with pack metadata and can include `IncludedPacks`, `TitleDescXml` and `PublishedFiles`.

`/parsegbxoptions=<text>` can select an alternate text export for a ghost Gbx. Both modes use the same `/outfile` setting. They don't return the normal JSON summary.

| Option text | Output |
|---|---|
| `MLData` | Ghost data as text, including numeric rows and a keyboard/controller label |
| `Inputs` | Recorded input samples as comma-separated rows for gas, brake, steer and steerlock |

The tool checks for `MLData` before `Inputs`. Both branches reject other Gbx classes.

### `/resavegbx=<file>`

Loads a Gbx, serializes it again, and writes the result. Use `/outfile=<file>` to send the result to a different file.

> [!CAUTION]
> Without a separate output file, the resave path writes back to the input. Work on a copy if you need to keep the original.

### `/optimizeskin=<file>`

Opens a skin ZIP and rebuilds it. The optimizer skips unsupported files, corrupt images and some oversized entries. `/outfile=<file>` selects the output. `/maxsize=<number>` caps the texture size passed to the image importer, in pixels. If omitted, it adds no cap beyond the optimizer's own limits.

### `/strippack=<file>`

Builds a stripped version of a `.Pack.Gbx`. `/outfile=<file>` selects the output. Without it, the tool adds `-stripped` before the pack extension.

### `/validatepath=<path>`

Validates a replay, a ghost or a folder of them instead of going to the menus, then exits. It only has to be present.

- An empty value or `.` validates the `Replays` folder of the user directory.
- A file can be given by its full name or one relative to `Replays`.
- A folder is looked up in the **root of the user directory** first, then in `Replays`.
- Results and a summary are written to `ValidateLog.txt` in the user directory, unless `/nologs` is given.
- With `/windowless`, progress is printed to the console. Otherwise it's shown in a dialog that can be canceled.

### `/checksolorecords`

This switch is read by the replay validator. It changes how validation treats the recorded race settings *(not traced)*. It doesn't start validation by itself.

### `/generatescriptdoc=<file>`

Writes the ManiaScript API documentation to the file, then quits. Implies `/windowless` and `/inputless`. Add `/editplugins` to include the `nadeointernal` classes.

### `/shootvideo=<replay>`

Shoots the video of a replay without going through the menus, then exits. Forces a window.

- The name is either a full one or relative to `Replays`.
- Several replays can be given, separated by `;`. Quote the argument in shells where `;` has a meaning.

Put a single `[Login=...]` prefix before the first replay path. It tells the generated camera which player's ghost to follow in every replay in the list.

```text
"/shootvideo=[Login=somelogin]First.Replay.Gbx;Second.Replay.Gbx"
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

The file name for the results of `/bench=<file>`, inside the `Bench` folder. The default is `Bench000.txt` and so on. It isn't used with a list. This is separate from the `/outfile` used by the early file tools.

## Shadow computation

`/computeallshadows` computes the lightmaps of maps by title, then quits. The argument only has to be present and forces a window. Lightmaps have to be enabled in the settings and supported by the hardware.

| Option | Description |
|---|---|
| `/LmQuality=<quality>` | Selects the lightmap quality |
| `/titles=<id,id>` | Titles to process, separated by commas, when the routine is not already using a selected title |
| `/collections=<name,name>` | Only these collections, separated by commas (case-insensitive) |
| `/folder=<path>` | Only maps whose folder path starts with this (case-insensitive) |
| `/fullcheck` | Doesn't skip maps with up-to-date lightmaps. **On by default** in this build. Use `/fullcheck=0` to turn it off. |
| `/upgrademaps` | Turns on map fixing for all maps, not just those with a lightmap version below 7. Implies `/fullcheck`. |
| `/thumbnail` | Requests thumbnail updates. The routine also sets this flag when full checking is on. |
| `/only_embedded` | Lowers the cache level from 2 to 1: only the small lightmap in the map is checked and updated, not the separate lightmap cache file. **On by default**. |
| `/author_nadeo` | Turns on the Nadeo author filter |

The value of `/computeallshadows=<path>` is used as the default for `/folder`.

> [!CAUTION]
> This mode saves over map files, and requests write access for read-only ones. Back up the maps first.

## Window and process

### `/windowless`

- Runs without a window, using a null viewport, and opens a console.
- Implies `/inputless` and turns kiosk mode off.
- On the console error exit path, the game can **wait for a key press** before quitting.

### `/inputless`

Runs without input. Also makes joining a server silent.

### `/kiosk`, `/kiosk=<number>`

Kiosk mode is a restricted setup for shared computers, such as public demo stations where visitors can try the game.

`/kiosk=0` disables the option. The numeric value is stored as the kiosk mode, with values above `2` falling back to `1`. `/windowless` turns kiosk mode off.

### `/singleinst`

Sets the single-instance flag. The startup handoff to an existing process wasn't fully traced.

### `/windowtitle=<text>`

**Has no effect on the window title.** The value is stored, then replaced during initialization, before the window is created. The title comes from `WindowTitle` in `Nadeo.ini`, or is `Trackmania`.

### `/nodaemon`

Clears the application's daemon flag. Whether this changes normal startup wasn't traced.

## Paths and files

| Argument | Description |
|---|---|
| `/usecurrentdir` | Selects the current-directory mode during startup |
| `/config=<file>` | Selects the system configuration name read during startup |
| `/ini=<file>` | Replaces `Nadeo.ini`. The name is appended to the executable directory, so use a **relative path**. |
| `/userdir=<path>` | User directory, see below |
| `/noscancache` | Doesn't use the file scan cache |
| `/checkdataintegrity` | Makes the updater verify the checksums of files |
| `/forceupdaterfiles` | Presence. Triggers the updater's full file-check path. |

Values of `/userdir`:

| Value | User directory |
|---|---|
| Empty or `userdocs` | The one from the ini file (the default) |
| `exe` | `<root>\UserData`, and the common directory becomes `<root>\CommonData` |
| Anything else | That path |

## Graphics, input and audio

| Argument | Description |
|---|---|
| `/viewport=null` | Uses the null viewport. Other values do nothing. |
| `/enablehmd` | Read by the weather renderer and the audio configuration. Allows HRTF audio outside safe mode. |
| `/noxinput` | Disables XInput |
| `/noopenvrinput` | Disables OpenVR input |

## Network

### `/offline`

Sets the startup offline flag. The explicit switch also sets the LAN flag used by the direct join flow. It isn't a system-wide network block.

### Other settings

| Argument | Description |
|---|---|
| `/proxy=<url>` | Forced HTTP proxy |
| `/ubiservices_proxy` | Sets a separate switch for the Ubisoft services proxy *(not traced)* |
| `/lan` | Besides LAN joining, selects LAN network settings |
| `/loopback` | Sets the loopback mode in the network configuration *(not traced)* |

## Development

### `/editplugins`

Enables the system plugin editing controls and includes internal classes when generating the script API docs.

### `/additionalpluginurl=<url>`

Loads a ManiaScript system plugin into the client's UI. The loader accepts an HTTP or HTTPS URL or a game-relative path. It checks `/additionalpluginurl` first, then `/additionalpluginurl0` through `/additionalpluginurl9`. A gap in the numbering doesn't stop the scan.

### `/StartupScript=<file>`

Loads a startup script from `Scripts\` in the user directory. The game tries to read the file, falls back to a game file lookup, then compiles and creates the script instance.

| Argument | Description |
|---|---|
| `/forcestationurl=<url>` | Overrides the station URL used by the stations menu |
| `/skinchooser` | Starts the skin chooser during title initialization |
| `/autoregendata` | Enables live asset reloading |

### Internal startup options

| Argument | Description |
|---|---|
| `/smoketest` | Enables smoke-test handling and defaults the profile name to `smoketest` |
| `/record_session` | Passes a session recording flag to the startup recorder |
| `/videosource`, `/videosource=<text>` | Enables the video source path in startup. The value is read separately from the presence check. |
| `/videosource_only_screenblocks` | Changes screen-block handling with `/videosource` |
| `/ads_score` | Presence. Changes ad-related startup settings *(not traced)*. |
| `/ads_staging`, `/ads_dev`, `/ads_debuglog` | Presence. Set ad environment or logging flags only if an account feature is enabled. If both environments are given, `/ads_dev` takes priority. |

## Logging

### `/nologs`

Turns off application logging and also changes the network logging setting. Suppresses `ValidateLog.txt` when validating replays. The system configuration routine still constructs and sends its command-line message to the logger before it applies its own `/nologs` check.

### `/logfilename=<file>`

Reads an application log filename. The code that chooses the final filename wasn't fully traced.

## NextCmdLine.txt

The executable contains a reader for `Config\NextCmdLine.txt`. It isn't an ordinary text file: the reader consumes a 32-bit value and then a serialized string. Once the file is read and closed, the reader removes it. It parses the stored string and only passes tokens starting with `/` to the argument reader.

The normal launch and relaunch callers were not established in this build. Don't rely on this file to pass arguments on normal startup.

## Open questions

- Which legacy account options the current Ubisoft sign-in flow actually uses.
- Which recognized links reach a visible destination in this build.
- What each column in the `MLData` ghost export represents.
- The exact single-instance handoff, final log filename and relaunch flow. Ghidra didn't recover all of early Windows startup as a coherent function.

## Where this comes from

| Address | Function or code | What it reads or does |
|---|---|---|
| `1408efc5c` | Game version initializer | Build date, Git identifier and version |
| `1408f8010` | Argument tokenizer's add routine | Splits names from values and converts file and link tokens |
| `1408f8320` | `CSystemCommandLine::FindArg` | Case-insensitive exact lookup, first match wins |
| `1408f85c0` | Boolean getter | False values and defaults |
| `1408f8a10` | Command-line log formatter | Redacts values when the name contains `password` |
| `140aa28d0` | `CGbxApp::ApplyCommandLineArgs` | Core application options |
| `140101eb0` | `CGbxGame::ApplyCommandLineArgs` | Benchmark, video and proxy options |
| `140aa3220` | `CGbxApp::Init1` | Early file tool dispatch and startup initialization |
| `140aa9a70` | `Dedicated_ParseGbx` | Inputs, JSON and output handling |
| `140aabb20`, `140aabe60` | Ghost export helpers | `MLData` and `Inputs` text outputs |
| `140aab650`, `140aac520`, `140aaeaf0` | Early file helpers | Resave Gbx, optimize skin, strip pack |
| `140b67430`, `140b67740` | `CGameCtnApp::CmdLineFile_Open` | File lookup, cache copy, map and replay dispatch |
| `140aed390`, `140aecaa0` | Game URL setup and dispatcher | Link scheme and commands |
| `140aec770` | `CGameApp::CmdLineParseJoinServerString` | Join string format |
| `1408f70c0`, `1408f7370` | Direct-link helpers | Reads and writes `directlink.txt` |
| `140b76b20`, `140b77490` | Game and server startup | Account settings, joining and hosting |
| `140cb8870`, `140cb9420` | Title startup and post-profile initialization | Title selection, pack creation, shadows and video |
| `140b785c0` | `CGameCtnApp::ShootVideos` | Replay video flow and ghost selection |
| `140b7bef2`, `141358e90` | Validation dispatch and `CTrackMania::ReplayValidatePath` | Validation input, replay lookup and logging |
| `140eb3d60`, `140eb2e80` | Benchmark runner and replay list handler | Graphics benchmark and list rewrites |
| `140eb0f90` | `CGameCtnBench::FpsSnapSaveResult` | Benchmark result filename |
| `140cce0f0` | `CGameManiaPlanet::ComputeAllChallengeShadowsByTitle` | Lightmap options, defaults and map updates |
| `1408e74e0` | `CSystemEngine::ComputePaths` | INI and user directory handling |
| `1408f5854`, `14010240f` | Window title initialization | Reads the INI title and overwrites the argument value |
| `140aa8f10` | Windows startup exit path | Console key prompt |
| `140b13d10` | `CGameCtnNetwork::Updater_ComputeFilesToProcess` | Updater switches and full-check path |
| `140af0530`, `140942010` | Vision configuration and viewport creation | Script docs, null viewport |
| `140bc1080`, `140bc29b0` | Network configuration | Logging, loopback and LAN |
| `140bbb010`, `1401027d0` | Plugin update and startup script routines | Extra plugins and startup scripts |
| `140aa7120`, `140aa7170` | `GetNextCmdLineFileName`, `ReadNextCmdLine` | One-shot command line file |

The argument list comes from string references, decompiled consumers and a byte-by-byte search of executable memory blocks for direct calls to the argument getters, including calls Ghidra didn't disassemble. Argument names built at runtime or read by a different parser can escape that scan. A few transferred Ghidra names don't match what the code does, so the table uses the address and the observed role for those routines.
