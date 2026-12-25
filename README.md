# Signalpaca

English | [日本語](README.ja.md)

Signalpaca is a desktop OPC UA client for watching and writing values, handling alarms and viewing history. The app is in English by default; you can switch to Japanese in Settings.

![The Watch view](docs/images/watch.png)

**[Try it in your browser](https://seoooma.github.io/Signalpaca/try/)** with a sample server and sample values. Nothing to install, and it does not connect to real servers.

## See it work

**From a write to an alarm.** Compare the current and new values before you write. When the temperature passes its limit, an alarm appears and you acknowledge it from the list.

![Writing 85 as the target temperature raises the temperature and an alarm, which is then acknowledged in the event list](site/write.gif)

**Look back over a trend.** One trend overlays the values you receive and the server's records. Drag to zoom, and point to read the value at that time. Text appears as a band for each value, and images in time order.

![Dragging over a one-hour trend zooms in on it, showing the station state and camera images](site/trend.gif)

## Install

Windows only for now. Download the installer or the ZIP from [Releases](https://github.com/seoooma/signalpaca/releases). These files are not signed, so Windows shows a warning the first time. See [how to install](docs/install-windows.md).

## Features

| Area | What it does |
|---|---|
| Connection | opc.tcp and opc.https, signing and encryption, anonymous, password and certificate (PEM / DER / PFX) authentication, switching users while connected, endpoint and server discovery, several servers at once, automatic reconnection |
| Browsing | Address space tree, attributes and references, current alarms of the selected node, node search, namespace highlighting, image display, export to NodeSet2 XML |
| Watching | Updates by subscription, engineering units and normal ranges published by the server, several watch lists with sorting, column filters, grouping and an update interval for each variable, keyboard and right-click actions, undo for removed variables |
| Trend | A separate axis for each variable, with received values and the server's records overlaid in different colors (show either or both, and choose the variables). Text, arrays and structures as bands, images as a film strip. Alarm marks, drag to zoom, a table of values |
| Recording | Continuous recording as CSV or in a format that can later be replayed as a server, snapshots ([format](docs/recording-format.md)) |
| Operation | Writing scalars and one-dimensional arrays, calling methods |
| Events | Events and alarms in one table with column filters, acknowledge, confirm, comment and shelve, extra columns, past events |
| History | In the trend, for the dates you choose: raw, aggregate and modified values as a chart, a table or CSV, including the time around an alarm and variables you are not watching |
| Administration | Server diagnostics, performance tests, certificate management, replacing server certificates (GDS push) |
| Helpers | Search nodes and actions with Ctrl+K (start with `>` for actions only), a list of keyboard shortcuts, display size, a notice when a new version is out |

Not available yet: writing structures and multidimensional arrays, connections started by the server (reverse connect), editing history, a server that replays recordings, MQTT and Modbus.

## What has and has not been tested

The automated tests connect to the demo server and to a server built on a different implementation. The end-to-end test runs against the packaged app on Linux, macOS (Apple silicon) and Windows (installed with the installer). For the Microsoft Store package, only installing, starting, copying settings and connecting are tested.

In addition, 1.2.0 was checked by hand on Linux against five servers built by others: Eclipse Milo, Microsoft OPC PLC, open62541, asyncua (Python) and async-opcua (Rust). The checks covered encryption, signing in with a user certificate, watching values, and recovering from a cut connection and a server restart, plus writing, history and alarms on the servers that support them.

The following have not been tested:

- Real PLCs and commercial OPC UA servers
- Intel Macs
- Connections that use elliptic curve cryptography (ECC) on Windows and macOS (on Linux, the NIST and Brainpool curves work with Eclipse Milo, for user certificates too; Curve25519 and Curve448 are not supported)
- Reading modified values (none of the servers above support it)
- Watching tens of thousands of nodes at once, and running for several days

## Security

- When you connect to a server for the first time, Signalpaca shows the fingerprint of its certificate and asks you to check it. An HTTPS connection is refused if the host name in the certificate differs from the address.
- Passwords are protected with the encryption provided by the operating system. Where that is not available they are not saved, and Signalpaca asks for them each time it starts.
- Writes, method calls, alarm actions and changes to trust are recorded in `audit-YYYY-MM.jsonl` with the time, the OS user, the server user and the target. If the record cannot be written, the action is not carried out. Method arguments and written values are recorded too, so take care with confidential values.
- Signalpaca sends no usage data. It communicates only with the servers you specify and, to look for new versions, with GitHub. It asks GitHub at startup and then once a day. It does not send connections, settings, or the version you use, though GitHub sees your IP address. You can turn this off under New versions in Settings. The Microsoft Store version does not ask. If the `HTTPS_PROXY` environment variable is set, opc.https uses it, so add internal servers to `NO_PROXY`.
- The interface runs in a sandbox and can reach files and the network only through a fixed set of operations.

Settings, certificates and logs are stored here:

| OS | Location |
|---|---|
| Windows | `%APPDATA%\Signalpaca` |
| Windows (Microsoft Store) | `%LOCALAPPDATA%\Packages\<package name>\LocalState\Signalpaca` |

Uninstalling the Microsoft Store version also deletes its settings, certificates and audit log. The first time it starts, it copies them from the installer version if there is one. After that the two are separate.

Each time connection settings or watch lists are saved, the previous contents are kept in a `.bak` file. If a file turns out to be damaged at startup, Signalpaca restores it from there and says so in the log. The damaged file is kept as `.broken-` followed by the time. The first start of a new version copies the existing settings to `backups`.

## Questions and problems

Write them in [Issues](https://github.com/seoooma/signalpaca/issues). Issues are public, so do not include server addresses, passwords or values from your plant.

[Privacy policy](docs/privacy.md) · [Bundled software](THIRD_PARTY_NOTICES.md)
