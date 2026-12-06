# ManiaPlanet 3 dedicated server command line arguments

Command line arguments of `ManiaPlanetServer.exe` (32-bit), game version `3.3.0`, Windows build `2015-06-16_16_53`. The PE build information doesn't list an SVN revision. The code also contains the build string `2015-06-16_18_00` (SVN `61962`). The descriptions come from reading the executable in Ghidra and running selected commands on Windows.

- [Quick reference](#quick-reference)
- [Syntax](#syntax)
- [Opening files and links](#opening-files-and-links)
- [Account](#account)
- [Joining and hosting](#joining-and-hosting)
- [Titles](#titles)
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
| [Load server settings and a playlist](#hosting) | `/dedicated_cfg`, `/game_settings`, `/servername`, `/serverpassword`, `/allowoutdatedlightmaps` |
| [Set the dedicated server account](#account) | `/login`, `/password`, `/validation` |
| [Start a spectator relay](#joining) | `/join`, `/joinpassword` |
| [Select a title](#titles) | `/title`, `/startuptitle` |
| [Set network addresses](#binding-and-advertised-address) | `/bindip`, `/forceip` |
| [Use LAN or keep the process alive](#network) | `/lan`, `/noautoquit` |
| [Change paths or cache handling](#paths-and-files) | `/usecurrentdir`, `/config`, `/dontloadcache`, `/checkdataintegrity` |
| [Control logging](#logging) | `/nologs`, `/verbose_rpc`, `/verbose_rpc_full`, `/logfilename` |
| [Read file and link requests](#opening-files-and-links) | `/file`, `/url` |
| [Set process flags](#window-and-process) | `/nodaemon`, `/singleinst`, `/kiosk`, `/windowtitle` |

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
| Number | A natural number. The default is used if it can't be parsed. |
| Text | The value as a string |
| File | A file system path, converted to the game's format |

A switch is off if its value is `0`, `false`, `no`, `n`, `f` or starts with `disab` (case-insensitive). Anything else turns it on, including an empty value and `off`.

A bare argument and one with an empty value both supply an empty string. For example, `/game_settings` and `/game_settings=` don't select a playlist, while `/noautoquit=` enables the switch.

In this document, an argument shown without a value is a switch, unless it's described otherwise.

> [!WARNING]
> The early Windows diagnostic logger receives the whole command line before the server reads `/nologs`. Values passed in `/password`, `/validation`, `/serverpassword` and `/joinpassword` can appear in plain text. Put dedicated account credentials in the XML and check logs before sharing them.

## Opening files and links

The executable reads `/file=<path>` and `/url=<link>` into the application startup fields. Neither is used to select a dedicated-server playlist or relay. Use [`/game_settings`](#game_settingsfile) to load a playlist or [`/join`](#joining) to configure a relay.

## Account

Nonempty command-line values override the corresponding entries in `masterserver_account` from the dedicated configuration. An empty value doesn't clear the configured value.

| Argument | Description |
|---|---|
| `/login=<login>` | Dedicated server account login. It goes through the login character filter. |
| `/password=<password>` | Dedicated server account password |
| `/validation=<code>` | Dedicated server account validation code (`validation_key` in the XML) |

If either the effective login or password is empty, the server selects LAN mode. Use `/lan` to select LAN mode even when both are supplied.

## Joining and hosting

### Joining

`/join=<server>` supplies the upstream server for a **spectator relay**, not an ordinary player connection. The dedicated startup path starts the relay when it has an upstream server and a local server name.

`<server>` has this format, where the brackets mark optional parts:

```text
address[:password[:lanOrPort]][@titleId]
```

- A `lanOrPort` number above `1` is appended to the address as the port. Use `/lan` to force a LAN relay; dedicated startup sets LAN mode separately from the address parser.
- **`address:port` doesn't work**, as the port would be taken as the password. Leave the password empty instead: `192.168.1.10::2350`.
- Everything after the first `@` is the title ID, so a password in this format can contain neither `@` nor `:`. Use `/joinpassword` for those.

`/joinpassword=<password>` supplies the upstream server password. A nonempty value takes priority over the one in `<server>`. `/serverpassword` is the player password for **this** server, not a fallback for the relay.

### Hosting

#### `/dedicated_cfg=<file>`

Loads a dedicated XML configuration from `Config\` in the user directory (normally `UserData\Config\`). Pass the filename without the `Config\` prefix. The loader looks for a `dedicated` root and reads sections including `masterserver_account`, `server_options`, `system_config` and `authorization_levels`.

The server reads the system configuration and server/account options in separate startup stages. If the file can't be read, it logs an error. An absent or empty argument does not select a default XML filename in these stages.

#### `/game_settings=<file>`

Loads the match settings XML at startup. The playlist can set the maps, start index and game mode. For the usual file under `UserData\Maps\MatchSettings\`, give a path starting with `MatchSettings\`.

An absent or empty value logs `No match settings file`. A named server with a loaded playlist can autostart without `/server`. If nothing starts, the server normally logs `Server not running, exiting.` and quits. See [`/noautoquit`](#noautoquit) to keep it waiting for commands.

This form was tested with a LAN configuration and a playlist under different names. The dedicated configuration specifies the title:

```bat
ManiaPlanetServer.exe /dedicated_cfg=dedicated_cfg.txt "/game_settings=MatchSettings\My Playlist.txt"
```

| Argument | Description |
|---|---|
| `/servername=<name>` | A nonempty value overrides the server name from the XML |
| `/serverpassword=<password>` | A nonempty value overrides the player password for this server |
| `/server` | Checked by the shared menu hosting path. Not needed for normal dedicated autostart. |
| `/allowoutdatedlightmaps` | Lets the server accept maps it would reject with `Map lightmap is not up to date.` |

> [!WARNING]
> A LAN join URL printed by the server can contain the player password in plain text, even when the password comes from the XML. Check the URL before sharing the log.

## Titles

### `/title=<titleId>`

Sets the title ID the dedicated server loads. A nonempty argument overrides the `title` entry in the XML's `system_config`. An empty argument keeps the XML value. This is a title ID, not a window title. For example, `/title=TMStadium` selects Stadium.

### `/startuptitle=<titleId>`

Sets a separate startup title selection used by the title/menu flow. The value survives a relaunch through [NextCmdLine.txt](#nextcmdlinetxt). Use `/title` to set the server's hosting title.

## Window and process

The Windows dedicated executable runs without a normal game window. It doesn't need `/windowless`.

| Argument | Description |
|---|---|
| `/nodaemon` | Clears the daemon flag, which is on by default. A Windows detach or fork controlled by this flag wasn't found. |
| `/singleinst` | Sets the single-instance flag. No existing-window handoff was found in the dedicated Windows entry point. |
| `/kiosk`, `/kiosk=<number>` | Read during argument handling, then reset to zero |
| `/windowtitle=<text>` | Sets the application caption. There is no normal server window to rename. |

## Paths and files

By default the root is the executable's directory. The dedicated path setup uses `Resource\`, `GameData\`, `UserData\` and `CommonData\` under that root.

| Argument | Description |
|---|---|
| `/usecurrentdir` | Uses the current directory instead of the executable's |
| `/config=<file>` | Selects the engine's `.SystemConfig.Gbx` file under `UserData\Config\`. The default is `Default.SystemConfig.Gbx`. A name without a dot gets the `.SystemConfig.Gbx` suffix. For example, `/config=Local` creates `Local.SystemConfig.Gbx` with defaults if it doesn't exist. This is separate from `/dedicated_cfg`. |
| `/ini=<file>`, `/userdir=<path>` | Read into application settings, but the dedicated path constructor uses fixed subdirectories rather than either value |
| `/dontloadcache` | Skips loading the network pack cache and skips its normal saves |
| `/noscancache` | Read by a stub that returns without using the result |
| `/checkdataintegrity` | Makes the updater verify the checksums of files |

## Network

### Binding and advertised address

These overrides are read when the dedicated system configuration loads successfully.

| Argument | Description |
|---|---|
| `/bindip=<address>` | Overrides `bind_ip_address` with a nonzero IPv4 address. This is the local bind address. |
| `/forceip=<address>` | Overrides `force_ip_address` with a nonzero IPv4 address. This sets the explicit advertised address, not the bind address. It doesn't necessarily change the URL shown for LAN hosting. |
| `/forceip=LAN` | Sets the equivalent of `force_use_local_address` and clears the explicit advertised address. This is separate from running a LAN server. |
| `/lan` | Starts a LAN server or relay. Also selects LAN network settings. |

Set the server, P2P and XML-RPC ports in the dedicated XML's `system_config`: `server_port`, `server_p2p_port` and `xmlrpc_port`.

### `/noautoquit`

Keeps the server running in two cases where it would otherwise exit:

- Startup finishes without an active server. It logs `Ready, waiting for commands.`
- The running server loses its connection to the master server. It logs the connection loss without requesting shutdown.

It doesn't fix the cause of the startup or connection failure. In the local test with no playlist, `/noautoquit=false` let the server exit with code `1`.

## Development

| Argument | Description |
|---|---|
| `/editplugins` | Read by the shared system overlay and Manialink code. No dedicated hosting use was verified. |
| `/autoregendata`, `/skinchooser`, `/enablehmd` | Read by shared game or display code. No useful effect on normal dedicated hosting was established. |
| `/computeallshadows` | Read by an early window-mode check that returns the same result either way. No dedicated shadow-computation dispatch was found for this argument. |

## Logging

| Argument | Description |
|---|---|
| `/nologs` | Skips the per-process `Logs\ConsoleLog.<pid>.txt` file and changes network logging. It does not suppress the raw startup command-line entry. |
| `/verbose_rpc` | Logs a short trace of XML-RPC requests and responses |
| `/verbose_rpc_full` | Enables the RPC trace and logs the full request and response XML |
| `/logfilename=<file>` | Read into application settings, but doesn't rename `ConsoleLog.<pid>.txt` |

> [!WARNING]
> Full RPC logging can capture credentials and other sensitive arguments or responses. Check the log before sharing it.

## NextCmdLine.txt

After early initialization, the server reads and deletes `Config\NextCmdLine.txt` in the user directory. The reader takes a string in the engine's text archive format and appends the stored arguments.

- The real command line takes priority, as the first occurrence of an argument wins.
- Only arguments starting with `/` are taken, without the conversion of files and links.
- Arguments read during early initialization, such as the path and log settings, aren't applied from this file.

The relaunch writer saves only `/startuptitle`.

## Where this comes from

| Address | Function or code | What it reads or does |
|---|---|---|
| `1385654`, `673210`, `704370` | PE version resource and startup build reader | Windows build identifier |
| `704a10`, `668830`, `668930`, `668bb0` | Windows entry point and argument routines | Raw logging, token conversion, first-match lookup and switch values |
| `990100`, `9b52f0`, `9b56c0`, `71a2c0` | Dedicated account, XML and relay setup | Credentials, server and relay overrides, upstream address parsing |
| `990a70`, `c08a90`, `9964f0` | Dedicated startup and playlist loaders | Match settings, autostart and exit versus wait |
| `bacfb0`, `9b4b90`, `9b6000`, `965d60` | System configuration and network update | IP overrides, port settings and master-server disconnect |
| `856aa0` | `CGameManiaPlanet::InitAfterProfiles` | Title override and separate startup selection |
| `702e20`, `7037a0`, `667ee0`, `668440` | Application setup and path/configuration routines | Window flags, directories, console log and system configuration file |
| `74ee40`, `74ead0`, `85d9e0`, `77b5ed` | Network cache and updater | Cache load/save switches and data integrity checks |
| `4016d0`, `4b77f0` | RPC trace setup and `CIPCRemoteControl::ProcessCall` | Short and full XML-RPC logging |
| `704460`, `7044a0`, `704750` | Relaunch file routines | Location, writer and one-shot reader |

The inspected executable has SHA-256 `fd738382869959553fedc8e2aa28ee1bd2541d043d5e45162ad7c46a0a0aa1f1`. The inventory comes from string references, decompiled consumers and direct cross-references to the argument getters. It can miss dynamically built names and options that use another parser.

Replay-validation code exists in the binary at `bad520`, but no reader for a `/validatepath` argument was found. In a local launch with `/validatepath=.`, the server took the normal startup path and didn't write `ValidateLog.txt`.

Local tests used an isolated copy with blank account credentials and a loopback bind. They covered argument case, quoting and duplicates, dedicated configuration and playlist loading, LAN match startup, the plaintext LAN join URL, title precedence, startup with and without `/noautoquit`, the system configuration file, and the per-process log. Relay hosting, online login and disconnect handling weren't tested.
