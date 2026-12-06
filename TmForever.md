# TrackMania Forever command line arguments

Command line arguments of `TmForever.exe` (32-bit), version `2.11.26`, build `2010-03-15`. The descriptions come from reading its code in Ghidra, not from running the game.

- [Quick reference](#quick-reference)
- [Syntax](#syntax)
- [Opening files and links](#opening-files-and-links)
- [Account](#account)
- [Joining a server](#joining-a-server)
- [Automated modes](#automated-modes)
- [Window and process](#window-and-process)
- [Paths and files](#paths-and-files)
- [Logging](#logging)
- [Internal](#internal)
- [Where this comes from](#where-this-comes-from)

## Quick reference

| Argument | Type | Description |
|---|---|---|
| `/file` | File | Map or replay to open |
| `/url` | Text | Link to open |
| `/profile` | Text | Profile to select |
| `/login` | Text | Account login |
| `/password` | Text | Account password |
| `/validation` | Text | Online account validation code |
| `/nickname` | Text | Nickname |
| `/join` | Text | Server to join as a player |
| `/spectate` | Text | Server to join as a spectator |
| `/joinasreferee` | Text | Server to join as a referee |
| `/joinpassword` | Text | Server password |
| `/serverpassword` | Text | Server password, if there's no `/joinpassword` |
| `/lan` | Switch | LAN mode |
| `/silent` | Switch | Skip the startup intro |
| `/team` | Text | Team to request |
| `/bench` | Presence, file | Benchmark, then exit |
| `/list_benchs` | File | Benchmark a list of replays, **write the results into the list**, then exit |
| `/out` | File | File name of the benchmark results |
| `/shootvideo` | File | Shoot the video of a replay, then exit |
| `/validatepath` | File | Validate replays, then exit |
| `/checksolorecords` | File | Stored; doesn't start replay validation |
| `/computeallshadows` | Switch | Compute the shadows of Stadium maps, then exit |
| `/windowless` | Switch | No window, with a console |
| `/singleinst` | Switch | Reuse the running game |
| `/title` | Text | **No effect**, overwritten during startup |
| `/nodaemon` | Switch | Clears a startup flag with no known effect |
| `/useexedir` | Switch | Run in the exe directory |
| `/config` | File | System config file |
| `/ini` | File | Replacement for `Nadeo.ini` |
| `/userdir` | File | User directory |
| `/noscancache` | Switch | Skip the file scan cache |
| `/logfilename` | File | Doesn't name the log file in this build |
| `/nologs` | Switch | Leaves the console log off; doesn't suppress replay validation logs |
| `/hMapFileAC` | Text | Shared-memory handle for the network tunnel |

## Syntax

```bat
TmForever.exe /switch /name=value "/name=value with spaces"
```

- **Names are case-sensitive.** `/Login` is not `/login`, and `/hMapFileAC` needs its exact casing.
- The name is everything before the first `=`, and it has to match completely.
- `/name value` doesn't work, the `=` is required.
- If an argument is repeated, **the first one wins**.
- Unknown arguments are silently ignored.
- **Arguments without a `/` are ignored.** Open a map with `/file=`, as just passing its path does nothing.
- Values with spaces are quoted, as either `"/name=a b"` or `/name="a b"`.

### Types

| Type | Meaning |
|---|---|
| Switch | On when given, except with the values listed below |
| Presence | On whenever given, whatever the value is |
| Text | The value as a string |
| File | A file system path, converted to the game's format |

A switch is off if its value is `0`, `false`, `no`, `n`, `f` or starts with `disab` (case-insensitive). Anything else turns it on, including an empty value and `off`.

> [!WARNING]
> The game keeps its whole command line in its log buffer. **Crash logs include that buffer**, with `/password` and `/validation` in plain text. Check crash logs before sharing them.

## Opening files and links

### `/file=<path>`

Opens an existing file:

- A map is played.
- A replay is viewed.
- Any other type is only logged.

A file outside of the user directory is first copied into it.

### `/url=<link>`

Opens a game link, which starts with `tmtp://`. It also **forces the game into a window**.

These commands can follow the scheme:

| Command | Action |
|---|---|
| `#join=<server>` | Join as a player |
| `#spectate=<server>` | Join as a spectator |
| `#joinasreferee=<server>` | Join as a referee |
| `#addbuddy=<login>` | Add a buddy |
| `#invitebuddy=<login>` | Invite a buddy |
| `#addfavourite=<server>` | Add a favorite server |
| `#score=<value>` | Start a direct score challenge |

`<server>` in these links has the format `address[:password[:lan]]`, where the brackets mark optional parts and `lan` is a boolean.

What follows the scheme can also be an address. It's opened as `http://<address>`, or unchanged if it starts with `:` (the colon is removed).

A `#quit` command is defined in the executable, but never handled.

## Account

| Argument | Description |
|---|---|
| `/profile=<name>` | Selects this profile |
| `/login=<login>` | Account login. It goes through the login character filter. |
| `/password=<password>` | Account password |
| `/validation=<code>` | Online account validation code. The game converts it to uppercase and includes it in the master-server sign-in request. If the connection dialog uses saved credentials, a nonempty profile code takes priority. |
| `/nickname=<name>` | Nickname, ignored if empty |

## Joining a server

Only one of these is used, in this order of priority:

1. `/join=<server>`: as a player
2. `/spectate=<server>`: as a spectator
3. `/joinasreferee=<server>`: as a referee

These go with them:

| Argument | Description |
|---|---|
| `/joinpassword=<password>` | Server password |
| `/serverpassword=<password>` | Used if `/joinpassword` is empty or missing |
| `/lan` | LAN mode |
| `/silent` | Skips the startup intro. No use of this switch was found in the server join flow. |
| `/team=<team>` | `0` or `blue`, `1` or `red`. The color names are case-insensitive. |

`<server>` is a login or an address such as `192.168.1.10:2350`. Unlike in links, it **isn't split** into `address:password:lan`, so use `/joinpassword` and `/lan` for those.

## Automated modes

Each of these exits the game when it's done. If several are given, only the first in this list runs:

1. `/bench` or `/list_benchs`
2. `/shootvideo`
3. `/validatepath`
4. `/computeallshadows`

### `/bench`, `/bench=<file>`

Benchmark mode. It only has to be present, so `/bench=0` enables it too, with `0` as the file name.

- With a file, that replay is benchmarked. A relative name starts from `Tracks\Replays\`.
- Without a file or list, the graphics performance is measured and saved. This skips the startup menus and forces a window.
- The exit code is `1` unless the benchmark succeeds.

### `/list_benchs=<file>`

Benchmarks the replays in a text file with one name per line. Lines starting with `//` are skipped. A file given to `/bench` takes priority over the list.

> [!CAUTION]
> **The list file is overwritten.** It's written back with the results added as `//` comments, even if it was read-only. Use a copy.

### `/out=<file>`

The file name for the results of `/bench=<file>`, inside `Bench\` in the user directory. The default is `Bench000.txt` and so on. It isn't used with a list.

### `/shootvideo=<replay>`

Loads the replay, opens the video shooting flow and exits afterwards. The name is relative to `Tracks\Replays\`. Forces a window. If the replay can't be loaded, the game shows an error and exits once it's closed.

### `/validatepath=<path>`

Validates a replay, or all replays in a folder.

- The path is relative to `Tracks\Replays\` in the user directory.
- The results are written to `ValidateLog.txt` in the user directory.
- Progress is shown in a dialog that can be canceled.
- An empty value doesn't start the validation.
- **Don't use `.`**. It skips the search for replays and then uses a count that was never initialized, so it doesn't validate the whole folder and what it does is undefined. Give a folder name instead.

### `/checksolorecords=<file>`

Reads and stores a file name. No code that uses it was found in startup or replay validation. It doesn't start validation on its own, and `/validatepath` doesn't use it.

### `/computeallshadows`

Computes the shadows of the **Stadium** maps that don't have an up-to-date shadow cache, instead of showing the main menu, then exits.

- Lightmaps have to be enabled and supported.
- After a map, the game can ask `Are shadows ok ?` for five seconds. **Choosing No deletes the new lightmap cache.** If you don't answer, the game keeps the cache and continues.

## Window and process

### `/windowless`

Runs without a window and opens a console. If the game then exits with a non-zero code, the console **waits for a key press**, which matters in scripts.

### `/singleinst`

If a game window already exists, focuses it, sends it `/url` (or `/file` if there's no URL) and exits. Otherwise the game starts normally.

### `/title=<text>`

**Has no effect on the window title.** The value is stored, then replaced during initialization, before the window is created. The title comes from `WindowTitle` in `Nadeo.ini`, or is `TmForever`.

### `/nodaemon`

Clears an application flag that's on by default. No code that reads the flag was found in Windows startup or application initialization.

## Paths and files

### `/useexedir`

The game uses the **current directory** as its root by default. This makes it use the directory of the executable.

### `/config=<file>`

The system config file to load.

### `/ini=<file>`

Replaces `Nadeo.ini`. The value is appended to the game's root directory, so it has to be a **relative path**.

### `/userdir=<path>`

Overrides the user directory. It only works if the ini file defines `UserSubDir`.

- `exe` (case-insensitive) uses `<root>\<UserSubDir>`.
- Any other value is used as the directory.

### `/noscancache`

Doesn't load or update the file scan caches, `Game.FidCache.Gbx` and `User.FidCache.Gbx`.

## Logging

### `/nologs`

- For `ConsoleLog.<pid>.txt` it changes nothing, as that log is already off by default.
- Clears a network flag. No reader was found in the network logging routines.
- It doesn't prevent `ValidateLog.txt` or crash logs.

### `/logfilename=<file>`

**Doesn't set the log filename in this build.** The game stores the value but starts its logger with an empty filename, so it doesn't create a regular log file. Crash handlers choose their own file names.

## Internal

### `/hMapFileAC=<handle>`

An internal option for a hexadecimal shared-memory handle supplied by the launching process. It lets the game pass network tunnel messages between a helper process and a game server.

## Where this comes from

| Address | Function | What it reads or does |
|---|---|---|
| `00529c00` | `WinMainInternal` | Splits the command line, `/singleinst`, console |
| `00421340` | `CSystemCommandLine::AddCmdLineArg` | Splits names from values |
| `00420e30` | `CSystemCommandLine::FindArg` | Case-sensitive lookup |
| `0052aa20` | `CGbxApp::ApplyCommandLineArgs` | Application arguments |
| `00401b80` | `CGbxGame::ApplyCommandLineArgs` | Game arguments |
| `004021b0` | `CGbxGame::Init` | Build and version, overwrites the window title |
| `004023e0` | `CGbxGame::StartApp` | Passes the `/checksolorecords` filename to the game and connects the `/hMapFileAC` shared memory |
| `006197d0`, `00616da0` | `CGameNetwork::Tunnel_Update`, `Tunnel_PushDataReceivedToIPC` | Relays network tunnel messages through shared memory |
| `00401610` | `CGbxGame::IsForceWindowed` | Forced window |
| `0041e340` | `InternalComputePaths` | `/ini`, `/userdir` |
| `00497830` | `CTrackMania::UpdateGame` | Account, joining, automated modes |
| `006f0b40`, `0050b6b0`, `006ba990` | Connect dialog, account setup and master-server sign-in | Saved validation code takes priority in profile mode; the code is uppercased and used for sign-in |
| `0048c9b0` | `CTrackMania::ReplayValidatePath` | Replay validation |
| `00488f10`, `006092e0` | `CTrackMania::ComputeAllChallengeShadows`, `CGameDialogs::AskYesNo_No` | Shadow computation, five-second prompt and cache deletion on **No** |
| `004ff040` | `CTrackMania::CmdBenchReplayList` | Benchmark list, written back |
| `00698b50` | `CGameCtnBench::FpsSnapSaveResult` | Benchmark results, `/out` |
| `0068eb50` | `CGameCtnNetwork::MainLoop_Menus` | Joining |
| `005e7170` | `CGameCtnApp::SkipIntroBecauseAutomaticActionRequested` | `/silent` |
| `0052b9e0`, `0052b52e` | `CGbxApp` constructor and initialization | Default flags and console-log setup |
| `0052b024`, `009085d0` | Application log setup and `CClassicLog::SetOutputFile` | Startup passes an empty filename instead of `/logfilename` |
| `005ba0d0`, `005b8110` | Network initialization and `CGameNetwork::WriteToGameLog` | Stores the `/nologs` flag separately from the game log |
| `005eb690` | `CGameCtnApp::LoadAndRefreshFidCache` | `/noscancache` |
| `0059ebc0` | `CGameApp::CmdLineUrlTmtp_Check` | Link commands |

The list of arguments comes from a byte by byte scan of the executable for calls to the `CSystemCommandLine` getters and for references to argument-like strings, which includes code that Ghidra didn't disassemble. An argument name built at runtime wouldn't be found.
