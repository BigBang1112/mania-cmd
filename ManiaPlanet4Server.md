# ManiaPlanet 4 dedicated server command line arguments

Command line arguments of `ManiaPlanetServer.exe` (x86), found by reading its code in Ghidra. The executable's Windows build information reports game version `3.3.0`, build `2019-10-23_20_00` (SVN `97219`). The code also contains an older build string, `2019-10-23_19_00` (SVN `97218`). The server was not run.

- [Quick reference](#quick-reference)
- [Syntax](#syntax)
- [Opening files and links](#opening-files-and-links)
- [Account](#account)
- [Joining and hosting](#joining-and-hosting)
- [Titles](#titles)
- [Tools and automated modes](#tools-and-automated-modes)
- [Window and process](#window-and-process)
- [Paths and files](#paths-and-files)
- [Network](#network)
- [Development](#development)
- [Logging](#logging)
- [NextCmdLine.txt](#nextcmdlinetxt)
- [Where this comes from](#where-this-comes-from)

How to read the descriptions:

- No mark: read directly from the code.
- *(not traced)*: the argument is read, but what happens afterwards wasn't followed.

## Quick reference

| Task | Arguments |
|---|---|
| [Load server settings and a playlist](#hosting) | `/dedicated_cfg`, `/game_settings`, `/servername`, `/serverpassword`, `/server`, `/consolededicatedserver`, `/allowoutdatedlightmaps` |
| [Set the dedicated server account](#account) | `/login`, `/password`, `/validation` |
| [Start a relay](#joining) | `/join`, `/joinpassword` |
| [Select a title](#titles) | `/title`, `/startuptitle` |
| [Bind the server and choose its advertised address](#network) | `/bindip`, `/forceip` |
| [Control network startup or shutdown](#network) | `/lan`, `/offline`, `/noautoquit` |
| [Change network services or timing](#other-settings) | `/masterserverinit`, `/proxy`, `/nadeoservices_hostname`, `/nadeoservices_port`, `/nadeoservices_unsecure_id`, `/specdelay` |
| [Parse a Gbx or validate replays](#tools-and-automated-modes) | `/parsegbx`, `/validatepath`, `/checksolorecords` |
| [Choose the root or change cache handling](#paths-and-files) | `/usecurrentdir`, `/dontloadcache`, `/checkdataintegrity` |
| [Control logging](#logging) | `/nologs`, `/verbose_rpc`, `/verbose_rpc_full`, `/logfilename` |
| [Read file and link requests](#opening-files-and-links) | `/file`, `/url` |
| [Set process flags](#window-and-process) | `/nodaemon`, `/singleinst`, `/kiosk`, `/windowtitle` |
| [Set development options](#development) | `/serverplugin`, `/editplugins` |

## Syntax

```bat
ManiaPlanetServer.exe /switch /name=value "/name=value with spaces"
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

A bare playlist filename isn't a shortcut for `/game_settings`.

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
> The server logs its whole command line before it reads `/nologs`. Values passed in `/password`, `/validation`, `/serverpassword` and `/joinpassword` can appear in plain text. Put server credentials in the dedicated configuration instead, and check logs before sharing them.

## Opening files and links

The executable reads `/file=<path>` and `/url=<link>` into the application startup fields. Neither is used to select a dedicated-server playlist or relay. Use [`/game_settings`](#game_settingsfile) to load a playlist or [`/join`](#joining) to configure a relay.

## Account

Nonempty command-line values override the corresponding entries in `masterserver_account` from the dedicated configuration. An empty value doesn't clear the configured value.

| Argument | Description |
|---|---|
| `/login=<login>` | Dedicated server account login. It goes through the login character filter. |
| `/password=<password>` | Dedicated server account password |
| `/validation=<code>` | Dedicated server account validation code |

If either the effective login or password is empty, the server selects LAN mode. Use `/lan` to select LAN mode even when both are supplied.

## Joining and hosting

### Joining

`/join=<server>` supplies the upstream server for a **spectator relay**, not an ordinary player connection. The dedicated startup path starts the relay when it has an upstream server and a local server name.

`<server>` has this format, where the brackets mark optional parts:

```text
address[:password[:lanOrPort]][@titleId]
```

- `lanOrPort` as `1` or another true boolean turns on LAN.
- `lanOrPort` as a number above 1 turns on LAN and is appended to the address as the port.
- **`address:port` doesn't work**, as the port would be taken as the password. Leave the password empty instead: `192.168.1.10::2350`.
- Everything after the first `@` is the title ID, so a password in this format can contain neither `@` nor `:`. Use `/joinpassword` for those.

`/joinpassword=<password>` supplies the upstream server password. A nonempty value takes priority over the one in `<server>`. `/serverpassword` is the password for **this** server, not a fallback for the relay.

### Hosting

#### `/dedicated_cfg=<file>`

Loads a dedicated XML configuration from `Config\` in the user directory. Pass the file name without the `Config\` prefix. The loader looks for a `dedicated` root and reads sections including `masterserver_account`, `server_options`, `system_config` and `authorization_levels`.

The server reads the system configuration and server/account options in separate startup stages. If the file can't be read, it logs an error. An absent or empty argument does not select a default XML filename in these stages.

#### `/game_settings=<file>`

Loads the match settings XML at startup. The playlist can set the maps, start index and game mode. For the usual file under `UserData\Maps\MatchSettings\`, give a path starting with `MatchSettings\`.

A missing argument or a load failure is logged. A named server with a loaded playlist can autostart without `/server`. Without a working startup configuration it may exit; [`/noautoquit`](#noautoquit) allows it to wait for commands instead.

The following command follows from the code and wasn't run:

```bat
ManiaPlanetServer.exe /title=TMStadium@nadeo /dedicated_cfg=dedicated_cfg.txt "/game_settings=MatchSettings\My Playlist.txt"
```

| Argument | Description |
|---|---|
| `/servername=<name>` | A nonempty value overrides the server name from the XML |
| `/serverpassword=<password>` | A nonempty value overrides the player password for this server |
| `/server` | Checked by the shared menu hosting path. Not needed for normal dedicated autostart. |
| `/allowoutdatedlightmaps` | Lets the server accept maps it would reject with `Map lightmap is not up to date` |

#### `/consolededicatedserver`

Selects a separate console-server mode. It is **not required to make this executable headless**.

- Without a nonempty `/title`, the startup title becomes `TMTurbo@nadeolabs` in this mode.
- The P2P server port becomes `0`.

## Titles

### `/title=<titleId>`

Sets the title ID the dedicated server loads. A nonempty argument overrides the title read from the XML's `system_config`. This is a title ID, not a window title.

### `/startuptitle=<titleId>`

Sets a separate startup title selection used by the title/menu flow. The value survives a relaunch through [NextCmdLine.txt](#nextcmdlinetxt). Use `/title` to set the server's hosting title.

## Tools and automated modes

### `/parsegbx=<file>`

Reads one `.Gbx` file or one `.Pack.Gbx` title pack, and prints a JSON summary to standard output, then exits before normal game startup. The input is opened read-only. Give an absolute path or a path relative to the process's working directory. Quote the whole argument if the path contains spaces.

The exit code is `0` on success. A missing, unsupported or unreadable file returns `1` without a JSON result. This build doesn't read an `/outfile` argument for this mode.

Every result has `ClassId`, an eight-digit hexadecimal string, and `ClassName`. Maps include map and author information, medal times, lightmap version and lap counts. Replays have a `Ghosts` array; standalone ghosts are summarized directly. Pack results include checksum and pack metadata, and can include `IncludedPacks`, `TitleDescXml` and `PublishedFiles`.

### `/validatepath=<path>`

Validates a replay, a ghost or a folder of them instead of going to the menus, then exits. It only has to be present.

- An empty value or `.` validates the `Replays` folder of the user directory.
- A file can be given by its full name or one relative to `Replays`.
- A folder is looked up in the **root of the user directory** first, then in `Replays`. `ToCheck` finds `Replays\ToCheck`, unless there's also a non-empty `ToCheck` in the root.
- Results and a summary are written to `ValidateLog.txt` in the user directory, unless `/nologs` is given. The validator also reports progress to the console logger.

### `/checksolorecords`

When a ghost has saved race settings, the validator normally applies its saved lap count and recalculates the expected checkpoint total. Of the stored fields, only `laps` changes the race in this build.

With `/validatepath`, this switch keeps the lap count and checkpoint counts from the current race setup when simulating the run.

## Window and process

The Windows server uses a console and has no normal game-window startup path. It doesn't need `/windowless`.

| Argument | Description |
|---|---|
| `/nodaemon` | Clears the daemon flag, which is on by default. A Windows detach or fork controlled by this flag wasn't found. |
| `/singleinst` | Sets the single-instance flag. No existing-window handoff was found in the dedicated Windows entry point. |
| `/kiosk`, `/kiosk=<number>` | Read during argument handling, then the kiosk mode is reset to zero. |
| `/windowtitle=<text>` | Sets the caption stored in the application. This is used for some startup error dialogs, not a normal server window. |

## Paths and files

By default the root is the executable's directory. The dedicated path setup uses `Resource\`, `GameData\`, `UserData\` and `CommonData\` under that root. The dedicated XML and playlist are separate from the inherited launcher configuration options.

| Argument | Description |
|---|---|
| `/usecurrentdir` | Uses the current directory instead of the executable's |
| `/dontloadcache` | Skips loading the network pack cache and skips its normal saves |
| `/checkdataintegrity` | Makes the updater verify the checksums of files |
| `/noscancache` | Read by a stub that returns without using the result |
| `/ini=<file>`, `/userdir=<path>` | Read into application settings, but the dedicated path constructor uses fixed subdirectories rather than either value |
| `/config=<file>` | Read into application settings. The dedicated configuration initializer constructs a default system configuration without opening the named file. Use `/dedicated_cfg` for the server configuration. |

## Network

### Binding and advertised address

These overrides are read when the dedicated system configuration loads successfully.

| Argument | Description |
|---|---|
| `/bindip=<address>` | Overrides `bind_ip_address` with a nonzero IPv4 address. This is the local bind address. |
| `/forceip=<address>` | Overrides `force_ip_address` with a nonzero IPv4 address. This is the address the server advertises, not the one it binds. |
| `/forceip=LAN` | Sets the equivalent of `force_use_local_address` and clears the explicit advertised address. This is separate from running a LAN server. |
| `/lan` | Starts a LAN server or relay. Also selects LAN network settings. |

Set the server, P2P and XML-RPC ports in the dedicated XML's `system_config`. The two IP arguments are not substitutes for those port settings.

### `/offline`

Selects the offline branch in network startup rather than proceeding through the normal online connection flow. Use `/lan` to select LAN hosting.

### `/noautoquit`

Keeps the server running in two cases where it would otherwise exit:

- Startup finishes without an active server. It logs `Ready, waiting for commands.`
- The running server loses its connection to the master server. It logs the connection loss without requesting shutdown.

It doesn't fix the cause of the startup or connection failure.

### Other settings

| Argument | Description |
|---|---|
| `/masterserverinit=<host>` | Overrides the master-server bootstrap host. The default is `init.v04.maniaplanet.com`. |
| `/proxy=<url>` | Forced HTTP proxy |
| `/nadeoservices_hostname=<host>` | Overrides the Nadeo services host |
| `/nadeoservices_port=<number>` | Overrides the Nadeo services port, unless `0` |
| `/nadeoservices_unsecure_id=<id>` | Sets the unsecure user ID used by Nadeo services. It isn't the dedicated account's `/login`. |
| `/specdelay=<milliseconds>` | Spectator interpolation delay in milliseconds. The built-in default is `500` ms online and `50` ms with LAN settings. The game reads the argument when it first calculates spectator timing. |

A configured minimum spectator delay can raise the effective delay even when `/specdelay` is given.

## Development

| Argument | Description |
|---|---|
| `/serverplugin=<script>` | Selects the ManiaScript file for the server plugin. The plugin reload path resolves and compiles this file. |
| `/editplugins` | Read by the system overlay and playground UI code. It isn't needed to load a dedicated server plugin. |
| `/createpack=<titleId>` | Read by the title pack editor, but no dedicated startup dispatch to the editor was found. |
| `/skinchooser`, `/enablehmd` | Read by inherited title or display code. No useful effect on normal dedicated hosting was established. |
| `/computeallshadows` | Read by an early window-mode check that returns the same result either way. No dedicated shadow-computation dispatch was found for this argument. |

## Logging

| Argument | Description |
|---|---|
| `/nologs` | Skips the per-process `ConsoleLog.<pid>.txt` file and validation log, and changes network logging. It does not suppress the raw startup command-line entry. |
| `/verbose_rpc` | Logs a short trace of XML-RPC requests and responses. |
| `/verbose_rpc_full` | Enables the RPC trace and logs the full request and response XML. |
| `/logfilename=<file>` | Read into application settings. No use of the stored value was found in the Windows log setup that creates `ConsoleLog.<pid>.txt`. |

> [!WARNING]
> Full RPC logging can capture credentials and other sensitive arguments or responses. Check the log before sharing it.

## NextCmdLine.txt

The relaunch writer saves only `/startuptitle` to `Config\NextCmdLine.txt` in the user directory, as a string in the engine's text archive format. The next launch reads and deletes the file after the initial application setup.

The reader splits the stored string using Windows command-line rules and appends only tokens that start with `/`. Arguments already present on the real command line still win, and the file is read too late to replace the first pass of early startup settings.

## Where this comes from

| Address | Function or code | What it reads or does |
|---|---|---|
| `1714664`, `815c70` | PE version resource and build info reader | Build string read by Windows startup |
| `8fa8c0` | `WinMainInternal` | Raw command-line logging, Windows splitting, file/link conversion and console startup |
| `81b7b0`, `81b8b0`, `81ba50` | `CSystemCommandLine` argument routines | Name/value split, first-match lookup and switch values |
| `8f73e0`, `8f7a70`, `4acc80` | Application constructor and argument handlers | Process flags, paths and RPC logging switches |
| `bc70f0`, `b2e9d0`, `b1ed30` | Dedicated account and XML loading | Config lookup, account and server overrides, relay arguments |
| `bc7810`, `e4d8b0`, `e84bc0` | Dedicated startup and playlist loaders | Match settings, startup mode and playlist resolution |
| `e206f0`, `b2e620`, `b2f910` | Dedicated system configuration | IP overrides and system configuration XML fields |
| `aa59b0`, `94aa10` | Title startup and join parser | Title precedence and relay address format |
| `8f8040`, `8f9020` | Application initialization and `Dedicated_ParseGbx` | Early GBX tool and its JSON output |
| `e22860`, `e20cf0` | Validation startup and `CTrackMania::ReplayValidatePath` | Replay/ghost validation, folders and logs |
| `e282a0`, `e2eec0` | Race validation and saved-settings handler | Whether to apply the ghost's saved lap count |
| `81afd0`, `81b440`, `81b4d0` | Dedicated path and config initialization | Fixed directories, default system configuration and root selection |
| `bc8d5d`, `bcb4b2`, `b1755a` | Network startup and `CGameNetwork::UpdateDedicated` | Offline flow and both `/noautoquit` checks |
| `94a690`, `9f4ac0`, `9f4ff0`, `e15d30` | Network and timing configuration | Service endpoints, ports and spectator delay |
| `9f4de0`, `9f4837`, `aaf6ae` | Network pack cache | `/dontloadcache` at load, shutdown and title unload |
| `98a9cd`, `b156e0`, `c25b00` | Server plugin configuration and reload | Script filename selection, lookup and compilation |
| `5b5530` | `CIPCRemoteControl::ProcessCall` | Short and full XML-RPC traces |
| `8fa420`, `8fa460`, `8fa650` | Relaunch file routines | Location, writer and one-shot reader |

The list comes from string references, decompiled consumers and a byte-by-byte scan of executable code for direct calls to the argument getters. The scan found the `/offline` and startup `/noautoquit` checks in code that Ghidra did not assign to a function. It can miss argument names built at runtime or read by a different parser. XML elements are listed only to explain where the command-line options get or override their settings.
