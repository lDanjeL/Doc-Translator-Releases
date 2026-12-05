# Doc Translator — releases

Signed Windows builds of Doc Translator. Download `DocTranslator.exe` from the
[latest release](../../releases/latest).

Each release contains:

| File | Purpose |
|---|---|
| `DocTranslator.exe` | the program |
| `DocTranslator.exe.sig` | version, SHA-256 and size of the exe, signed with the developer's release key (ECDSA P-256) |
| `DocTranslator.exe.sha256` | checksum for manual verification |

The built-in updater installs an update only when `DocTranslator.exe.sig` verifies against the public key
compiled into the app, the signed version is newer than the installed one, and the downloaded file matches
the signed size and SHA-256. The signing key is not stored on GitHub.

Public key:

```
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEcOgOUzJjg4Vu31zwjuDPzFfzJFo6uk/KatFUY6cbdTQO9ozlZ7ZPaCACVccTr7zhDsLbSiI5b3+8sIliqH6bWA==
```

Manual check of a download (PowerShell):

```powershell
(Get-FileHash .\DocTranslator.exe -Algorithm SHA256).Hash.ToLower()
```
