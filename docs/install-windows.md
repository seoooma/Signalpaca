# Install Signalpaca on Windows

English | [日本語](install-windows.ja.md)

You need 64-bit Windows 10 (version 1809) or later, or Windows 11. .NET is included.

| File | Use it when |
|---|---|
| `Signalpaca-<version>-win-x64.exe` | You want to install the app. Administrator rights are not needed |
| `Signalpaca-<version>-win-x64.zip` | You cannot install apps. Extract it and run `Signalpaca.exe` |

## The warning on first start

These files are not signed, so Windows may say "Windows protected your PC". Before you go on, check that the file is the one published here:

```powershell
Get-FileHash .\Signalpaca-<version>-win-x64.exe
```

If the result matches the SHA-256 value on the release page, select **More info**, then **Run anyway**. If the values differ, delete the file.

A company PC may block unsigned apps completely. In that case, ask your administrator.

## Update and uninstall

Close Signalpaca and run the new installer, or extract the new ZIP. Settings are kept. They are in `%APPDATA%\Signalpaca` and stay there after you uninstall the app.
