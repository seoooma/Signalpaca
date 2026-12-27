# Privacy policy

English | [日本語](privacy.ja.md)

Last updated: December 27, 2026

Signalpaca does not send any information to its developer. It has no accounts, advertising or usage tracking.

- **Network:** Signalpaca communicates only with the OPC UA servers and MQTT brokers you specify, with GitHub to look for new versions, and with a proxy if you have set one. While reverse connect is in use, it also accepts connections from servers on the port you set.
- **New versions:** version 1.1.0 and later ask GitHub at startup and then once a day. They do not send connections, settings or the version you use, but GitHub sees your IP address. You can turn this off under New versions in Settings. The Microsoft Store version does not ask.
- **Stored on your PC:** connection settings, watch lists, certificates, logs, and an audit log of operations such as writes, MQTT messages and file transfers. The audit log includes the time, your Windows user name, the server user name, the target and the written value. For files, it keeps the local path, the size and a checksum (SHA-256), not the contents. Recordings and exported files are saved where you choose.
- **Passwords:** saved passwords are encrypted with the protection provided by Windows.
- **Deleting:** uninstalling the Microsoft Store version deletes its data. For the installer and ZIP versions, delete the folder `%APPDATA%\Signalpaca`. Delete recordings and exported files yourself.

Downloads and updates are handled by GitHub or the Microsoft Store under their own privacy policies.

Questions: [Issues](https://github.com/seoooma/signalpaca/issues)
