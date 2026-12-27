# Signalpaca recording files (.signalpaca)

English | [日本語](recording-format.ja.md)

This format keeps watched values so that they can later be replayed as a server. You can also view a file as a chart or a table with "Open a recording" in Signalpaca. A replayer can build the nodes and play the values back on the same timeline from this file alone.

- The file is UTF-8 text with one JSON object per line. If recording is cut short, every line except the last can still be read.
- A new file starts each day. Every file begins with the descriptions it needs and the latest values, so each one can be read on its own.
- Recording again to the same place on the same day appends to the file. The descriptions are then written again from the first line, and `id` values are assigned anew. When a reader meets another line whose `type` is `recording`, it should forget the earlier `id` values.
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

For MQTT (`protocol` is `mqtt`), `d` is one of the following instead. `nodeId` is the topic; for a field inside a JSON message, it is the topic, `#` and a JSON Pointer (RFC 6901).

| Value | Contents |
|---|---|
| `{"Text":"21.5"}` | The whole message, when it is UTF-8 text |
| `{"Base64":"…"}` | The whole message, when it is not text |
| `{"Json":21.5}` | The value of the field |

`"Retain":true` is added to a message that the broker had kept. The recording does not include QoS.

Sparkplug B values have a `nodeId` that starts with `spBv1.0#`, followed by the group, the edge node, the device (empty for the edge node itself), the metric name and any template members, written as a JSON Pointer. Their `d` is as follows.

| Field | Contents |
|---|---|
| `Type` | The data type, such as `Double`, `Int64`, `DataSet` or `Template` |
| `Value` | The value. 64-bit integers and times are strings |
| `Base64` | The value, for `Bytes` and `File` (`Type` is `ByteString`). Replaces `Value` |
| `Template`, `Members` | The name of the template, and each member in this same form. Replaces `Value` |
| `Time` | The time set by the device |
| `Status` | Why the value cannot be trusted as it is, such as `BadStale` for an offline device. Omitted when Good |

OPC UA PubSub values have a `nodeId` that starts with `$opcua-pubsub#`, followed by the publisher, the dataset writer (its number, or its name when it has no number), the field name and any structure members, written as a JSON Pointer. When the type is known, `d` has the same form as an OPC UA value. Otherwise, the value is in `Json` instead of `UaType` and `Value`. `Status` is a name rather than a number, because it can also be a reason found by Signalpaca, such as `BadStale` for a stopped publisher.

## Node structure (`nodeSet`)

This is a NodeSet2 XML string. Recordings of the sample data do not have it (their `url` is `sample` or `sample-mqtt`), and neither do recordings of MQTT. It contains the recorded variables, the hierarchy leading to them, their properties, and type definitions that are not part of the standard.

Namespace indexes in `node` lines and in values refer to the order of `namespaces`. Indexes inside `nodeSet` follow `NamespaceUris` in the XML. The two can differ, so match them by URI.

## What is not kept

- Events and alarms, the behavior of methods, and reactions to writes
- Changes faster than the update interval of the watch list
- Values while the connection was down

The file contains the address of the server. It does not contain passwords or certificates.
