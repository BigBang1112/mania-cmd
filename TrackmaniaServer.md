# Trackmania dedicated server command line arguments

Command line arguments of `TrackmaniaServer.exe` (64-bit) for Trackmania (2020), game version `3.3.0`, build `2026-05-15_18_00` (Git `128182-0de74ece09e`).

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

## Quick reference

| Task | Arguments |
|---|---|
| [Load server settings and a playlist](#hosting) | `/dedicated_cfg`, `/game_settings`, `/match_settings`, `/start_map_index`, `/servername`, `/serverpassword`, `/allowoutdatedlightmaps` |
| [Set the dedicated server account](#account) | `/login`, `/password`, `/validation` |
| [Start a spectator relay](#joining) | `/join`, `/joinpassword` |
| [File and link inputs](#opening-files-and-links) | `/file`, `/url`, `/directlink` |
| [Run on LAN or keep the process alive](#network) | `/lan`, `/offline`, `/noautoquit` |
| [Override bind and advertised addresses](#binding-and-advertised-address) | `/bindip`, `/forceip` |
| [Override service endpoints](#other-settings) | `/masterserverinit`, `/nadeoservices_hostname`, `/nadeoservices_port` |
| [Read a Gbx as JSON](#parsegbxfile) | `/parsegbx`, `/parsegbxoptions`, `/outfile` |
| [Rewrite a Gbx, skin or pack](#resavegbxfile) | `/resavegbx`, `/optimizeskin`, `/strippack`, `/outfile`, `/maxsize` |
| [Validate replays](#validatepathpath) | `/validatepath`, `/checksolorecords`, `/disablevalidationseed` |
| [Change the root or check data files](#paths-and-files) | `/usecurrentdir`, `/checkdataintegrity`, `/forceupdaterfiles` |
| [Set process flags](#window-and-process) | `/silent`, `/nodaemon`, `/singleinst`, `/windowtitle`, `/kiosk`, `/consolededicatedserver` |
| [Set development options](#development) | `/serverplugin`, `/StartupScript`, `/generatescriptdoc`, `/editplugins` |
| [Control logging](#logging) | `/nologs`, `/verbose_rpc`, `/verbose_rpc_full`, `/logfilename` |

## Syntax

```bat
TrackmaniaServer.exe /switch /name=value "/name=value with spaces"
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

A bare argument and one with an empty value both supply an empty string. An omitted argument can instead use a default or leave a configured value alone. For example, `/validatepath=` runs the validator with its default folder, while an omitted `/validatepath` doesn't run it.

In this document, an argument shown without a value is a switch, unless it's described otherwise.

## Opening files and links

`/file=<path>` and `/url=<link>` are read into the application startup fields. Neither is used to select a dedicated-server playlist or relay. Use [`/game_settings`](#game_settingsfile) to load a playlist or [`/join`](#joining) to configure a relay.

`/directlink=<value>` is read by the inherited Windows direct-link handler. No dedicated hosting use was verified.

## Account

Nonempty `/login=<login>` and `/password=<password>` override the dedicated server login and password from `masterserver_account` in the XML. An empty value doesn't clear the configured value. The login goes through a character filter.

If either the effective login or password is empty, the server selects LAN mode. Use `/lan` to select LAN mode even when both are supplied.

`/validation=<code>` is read into the account validation field. Whether the current online login flow uses that field wasn't verified. It's not required for LAN mode.

> [!WARNING]
> The early Windows diagnostic log only attempts to redact text matching `password=`. It isn't reliable for multiple passwords or passwords containing spaces, and doesn't redact `/validation`. Put the dedicated account credentials in the XML rather than in the command line.

## Joining and hosting

### Joining

`/join=<server>` supplies the upstream server for a **spectator relay**, not an ordinary player connection. With a local server name and an upstream address, the dedicated startup path starts the relay instead of a normal match.

`<server>` has this format, where the brackets mark optional parts:

```text
address[:password[:lanOrPort]][@titleId]
```

- A `lanOrPort` number above `1` is appended to the address as the port. The shared parser also produces a LAN flag, but dedicated startup doesn't use it. Use [`/lan`](#binding-and-advertised-address) to force a LAN relay.
- **`address:port` doesn't work**, as the port would be taken as the password. Leave the password empty instead: `192.168.1.10::2350`.
- Use `/joinpassword=<password>` if the upstream password includes `:` or `@`. A nonempty value overrides the password parsed from `<server>`. `/serverpassword` is the player password for **this** server.

The optional title ID is stored with the upstream server details; it doesn't set the local hosting title.

### Hosting

#### `/dedicated_cfg=<file>`

Loads a dedicated XML configuration from `UserData\Config\`. Pass the filename without the `Config\` prefix. The loader looks for a `dedicated` root and reads sections including `masterserver_account`, `server_options`, `system_config` and `authorization_levels`.

The server reads the system configuration and server/account options in separate startup stages. If the file can't be read, it logs an error. An absent or empty argument doesn't select a default XML filename in these stages.

#### `/game_settings=<file>`

Loads the match settings XML at startup. The playlist can set the maps, start index and game mode. For the usual file under `UserData\Maps\MatchSettings\`, give a path starting with `MatchSettings\`.

`/match_settings=<file>` is another name for the same setting. **It takes priority over `/game_settings` regardless of order**, even when `/match_settings` has an empty value. An empty result logs `WARNING: No match settings file`; an unreadable or invalid playlist logs a load error.

A named server with maps can autostart without a `/server` switch. If no server starts, it normally logs `Server not running, exiting.` and quits. See [`/noautoquit`](#noautoquit) to keep it waiting for commands.

For example, to start a LAN server. This form was tested with a local configuration and playlist under different names:

```bat
TrackmaniaServer.exe /lan /dedicated_cfg=dedicated_cfg.txt "/game_settings=MatchSettings\My Playlist.txt"
```

| Argument | Description |
|---|---|
| `/start_map_index=<number>` | Overrides the playlist's starting map after loading it. `0` is the first map; indices past the end wrap around the loaded map count. |
| `/servername=<name>` | A nonempty value overrides the server name from the XML |
| `/serverpassword=<password>` | A nonempty value overrides the player password for this server |
| `/allowoutdatedlightmaps` | Lets the server accept maps it would reject with `Map lightmap is not up to date.` |

> [!WARNING]
> The server can log a LAN join URL containing the player password in plain text, even when the password comes from the XML. Check the URL before sharing the log.

## Titles

The normal dedicated startup forces the title to `Trackmania`. It reads `/title=<titleId>` and then overwrites that choice. `/startuptitle=<titleId>` is read into a separate startup selection.

A nonempty `/testtitle=<name>` sets a test title and bypasses the normal forced-title branch. Loading and hosting a different title this way wasn't tested.

## Tools and automated modes

The four file tools below run before normal server initialization, then exit. They are selected by presence, not switch value. If more than one is present, the order is `/parsegbx`, `/resavegbx`, `/optimizeskin`, then `/strippack`. Give an absolute path or a path relative to the process's working directory.

### `/parsegbx=<file>`

Reads a Gbx or Pack.Gbx and prints JSON to standard output. Use `/outfile=<file>` to write the result to a file instead. An empty value or `/outfile=stdout` writes to standard output. A successful parse returns `0`; a missing, unsupported or unreadable input, or an output file that can't be opened, returns `1`.

```bat
TrackmaniaServer.exe "/parsegbx=Sample Map.Gbx" /outfile=map.json
```

The normal JSON output includes `ClassId` and `ClassName`. Map output includes the map UID, author, medal times, lightmap version and lap counts. Replays can include a `Ghosts` array; standalone ghosts are summarized directly. Pack results can include pack metadata, `IncludedPacks`, `TitleDescXml` and `PublishedFiles`.

`/parsegbxoptions=Inputs` exports a ghost's gas, brake, steer and steering-lock samples as text instead of JSON. `/parsegbxoptions=MLData` exports another text representation and prints `keyboard` or `controller` to standard output even when `/outfile` is set. Both options take a standalone ghost, not a map or a replay file.

### `/resavegbx=<file>`

Loads a Gbx and writes it back in the format this build saves. **Without `/outfile=<file>`, it overwrites the input.** Use a copy or a separate output file.

### `/optimizeskin=<file>`

Rebuilds a skin ZIP and optimizes its images. `/maxsize=<number>` limits image dimensions in pixels. **Without `/outfile=<file>`, it replaces the input ZIP.**

### `/strippack=<file>`

Writes a stripped copy of a `.Pack.Gbx`. Without `/outfile=<file>`, it inserts `-stripped` before the pack extension.

### `/validatepath=<path>`

Validates a replay, a ghost or a folder of them instead of hosting, then exits. It only has to be present.

- An empty value or `.` validates the `Replays` folder of the user directory.
- A file can be given by its full name or one relative to `Replays`.
- A folder is looked up in the **root of the user directory** first, then in `Replays`.
- Results and a summary are written to `ValidateLog.txt` in the user directory, unless `/nologs` is given.

`/checksolorecords` passes the solo-records flag to the replay simulation. It doesn't start validation by itself. The effect on an actual run wasn't tested.

`/disablevalidationseed` makes the race startup leave the validation seed at zero instead of generating one. It doesn't start validation by itself.

## Window and process

The Windows dedicated executable has no normal game-window startup path. It doesn't need `/windowless` or `/consolededicatedserver` to run a dedicated server.

| Argument | Description |
|---|---|
| `/silent` | Suppresses some startup error dialogs, including the missing resources dialog. It doesn't turn off server logs. |
| `/windowtitle=<text>` | Sets the application caption used by some startup dialogs |
| `/nodaemon`, `/singleinst` | Set inherited process flags. No Windows detach or existing-window handoff was found in the dedicated entry point. |
| `/kiosk`, `/kiosk=<number>` | Read during argument handling, then reset to zero |
| `/consolededicatedserver` | Sets a separate console-server mode flag in network initialization; not needed on Windows. The separate mode wasn't tested. |

## Paths and files

By default the root is the executable's directory. The dedicated path setup uses `Resource\`, `GameData\`, `UserData\` and `CommonData\` under that root.

| Argument | Description |
|---|---|
| `/usecurrentdir` | Uses the current directory instead of the executable's |
| `/checkdataintegrity` | Makes the updater verify the checksums of files |
| `/forceupdaterfiles` | Makes the updater consider file entries even in groups not marked for browsing. It's a presence check. |
| `/noscancache` | Read by a stub that returns without using the result |
| `/ini=<file>`, `/userdir=<path>` | Read into application settings, but the dedicated path constructor uses fixed subdirectories rather than either value |
| `/config=<file>` | Read by the application. Use `/dedicated_cfg` for the server configuration. |

## Network

### Binding and advertised address

These overrides are read when the dedicated system configuration loads successfully.

| Argument | Description |
|---|---|
| `/bindip=<address>` | Overrides `bind_ip_address` with a nonzero IPv4 address. This is the local bind address. |
| `/forceip=<address>` | Overrides `force_ip_address` with a nonzero IPv4 address. This is the address the server advertises, not the one it binds. |
| `/forceip=LAN` | Sets the equivalent of `force_use_local_address` and clears the explicit advertised address. This is separate from running a LAN server. |
| `/lan` | Starts a LAN server or relay. Also selects LAN network settings. |

Set the game and XML-RPC ports in the dedicated XML's `system_config` using `server_port` and `xmlrpc_port`.

### `/offline`

Selects the offline branch in network startup and also sets the dedicated LAN flag. A configured server can still start a LAN match with this switch; use `/lan` for normal LAN hosting.

### `/noautoquit`

Keeps the server running in two cases where it would otherwise exit:

- Startup finishes without an active server. It logs `Ready, waiting for commands.`
- The running server loses its connection to the master server. It logs the connection loss without requesting shutdown.

It doesn't fix the cause of the startup or connection failure.

### Other settings

| Argument | Description |
|---|---|
| `/masterserverinit=<host>` | Overrides the master-server bootstrap host |
| `/nadeoservices_hostname=<host>` | Overrides the Nadeo services host when `/masterserverinit` isn't present |
| `/nadeoservices_port=<number>` | Overrides the Nadeo services port, unless `0` |

## Development

| Argument | Description |
|---|---|
| `/serverplugin=<script>` | Supplies the filename for the server plugin script |
| `/StartupScript=<file>` | Supplies the startup ManiaScript filename to the shared app initializer |
| `/generatescriptdoc=<file>`, `/editplugins` | Read by the system configuration code. Script documentation generation and plugin editing weren't verified on this server. |
| `/computeallshadows` | Read by an early window-mode check that returns the same result either way. No dedicated shadow-computation dispatch was found for this argument. |

## Logging

| Argument | Description |
|---|---|
| `/nologs` | Skips the per-process `Logs\ConsoleLog.<pid>.txt` file and replay validation log, and changes network logging. It doesn't prevent the early command-line diagnostic entry. |
| `/verbose_rpc` | Logs a short trace of XML-RPC requests and responses |
| `/verbose_rpc_full` | Enables the RPC trace and logs the full request and response XML |
| `/logfilename=<file>` | Read into application settings, but doesn't rename `ConsoleLog.<pid>.txt` in this build |

> [!WARNING]
> Full RPC logging can capture credentials and other sensitive arguments or responses. Check the log before sharing it.

## NextCmdLine.txt

After early initialization, the server looks for `UserData\Config\NextCmdLine.txt`. It reads the string in the engine's text archive format and deletes the file. The reader splits the string using Windows command-line rules and appends only tokens that start with `/`.

The real command line takes priority, as the first occurrence of an argument wins. The file is read too late to select an early file tool or change the initial path and log setup. No writer using the same filename helper was found in this build.

## Where this comes from

| Address | Function or code | What it reads or does |
|---|---|---|
| `140868c80`, `1407177f0`, `140717b00`, `140717d90` | Windows entry point and argument routines | Diagnostic redaction, Windows tokenization, name/value split, first-match lookup and switch values |
| `1409f9300`, `1408a48b0`, `1409886a0` | Account, XML and relay setup | Text overrides, LAN selection, relay address format |
| `1409f9c40`, `140e392d0`, `1408b40c0` | Dedicated startup and playlist loaders | Playlist alias precedence, map selection and autostart |
| `140e210b0`, `140987c60`, `140989330` | Dedicated system configuration | Config file lookup, address overrides and XML settings |
| `14094f520`, `1409fe67a`, `1409baf20` | Network initialization and shutdown checks | Service endpoint overrides and both `/noautoquit` checks |
| `140a36c50` | `CGameManiaPlanet::Start` | Title selection and forced Trackmania title |
| `1408670e0`, `14086a080`, `14086bc70`, `14086cb40`, `14086f1d0` | Application initialization and file tools | Dispatch order, output paths and exit status |
| `14086c140`, `14086c480` | Ghost export routines | Alternate output from `/parsegbxoptions` |
| `140e219a0`, `140e227a2`, `140d98850`, `140da5290` | Replay validator and race seed setup | Replay/ghost path lookup, validation log and seed handling |
| `1408668f0`, `1407160a0`, `140709eb0`, `1408c76e0` | Argument application, path setup and updater | Process flags, directory selection and file checks |
| `1408a9910`, `1400a6270`, `1400a55d0`, `140248de0` | Script and RPC setup | Server plugin, startup script and RPC traces |
| `140868960`, `1408689b0` | Relaunch file reader | Location, deletion and argument merge |

The inspected executable has SHA-256 `769123d668d005b1a3d115b8d9e3a9faeda5d5ada4aaf859a52b329c6d3c5c1d`. The inventory comes from string references, decompiled consumers and direct cross-references to the argument getters. It can miss dynamically built names and options that use another parser.

Local tests covered case and quoting, repeated arguments, LAN autostart, playlist precedence and the empty override, `/noautoquit` at startup, the ignored log filename, validation startup on an empty folder, map and ghost JSON output, the two ghost exports, and resaving both in place and to a separate file. Online authentication, relay hosting and master-server disconnect weren't tested.
