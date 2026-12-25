# Signalpaca recording files (.signalpaca)

English | [日本語](recording-format.ja.md)

This format keeps watched values so that they can later be replayed as a server. A replayer can build the nodes and play the values back on the same timeline from this file alone.

- The file is UTF-8 text with one JSON object per line. If recording is cut short, every line except the last can still be read.
- A new file starts each day. Every file begins with the descriptions it needs and the latest values, so each one can be read on its own.
- A line without `type` is a value. Readers should skip lines whose `type` they do not know.

| Line | Contents |
|---|---|
| `{"type":"recording","version":1,"time":…}` | The first line. `version` goes up only for changes that existing readers cannot handle |
| `"kind":"snapshot"` on the same line | The file holds the values at one point in time, not a continuous recording. `"truncated":true` is added when some nodes were left out because there were too many |
| `{"type":"server","id":1,"name":…,"protocol":"opcua","url":…,"applicationUri":…,"namespaces":[…],"nodeSet":"<UANodeSet …>"}` | The server and the structure of the recorded nodes. Watching more nodes adds lines with the same `id`; combine their `nodeSet` values |
| `{"type":"node","id":7,"server":1,"nodeId":"ns=2;i=5","name":…,"path":["Root","Objects",…]}` | A node that value lines refer to |
| `{"n":7,"t":1798106640921,"d":{…}}` | A value of node 7. `t` is the time it was received (UNIX milliseconds) |
| `{"type":"state","server":1,"t":…,"state":"reconnecting"}` | A change in the connection. Values are missing until it returns to `connected` |

## Values (`d`)

A value is the JSON encoding (Compact) of a DataValue defined in OPC UA Part 6. `UaType` is the number of the built-in type, `Status` is the quality (omitted when Good), and `SourceTimestamp` and `ServerTimestamp` are the times set by the server. 64-bit integers are strings so that no digits are lost. `backend/Signalpaca.Tests` checks that the original values can be restored.

## Node structure (`nodeSet`)

This is a NodeSet2 XML string. Recordings of the sample data do not have it (their `protocol` is `sample`). It contains the recorded variables, the hierarchy leading to them, their properties, and type definitions that are not part of the standard.

Namespace indexes in `node` lines and in values refer to the order of `namespaces`. Indexes inside `nodeSet` follow `NamespaceUris` in the XML. The two can differ, so match them by URI.

## What is not kept

- Events and alarms, the behavior of methods, and reactions to writes
- Changes faster than the update interval of the watch list
- Values while the connection was down

The file contains the address of the server. It does not contain passwords or certificates.
