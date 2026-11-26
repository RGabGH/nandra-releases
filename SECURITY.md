# Security

If you find a security problem in Nandra or in its license service, please **do not open a public issue**. Write to
[support@nandra-ai.com](mailto:support@nandra-ai.com) with a description and the steps to reproduce it; you will get an
answer within a few working days.

Only the latest release receives security fixes.

## Verifying the installer

Download the installer only from the
[Releases page](https://github.com/RGabGH/nandra-releases/releases) of this repository or from the official website.
Each release lists the SHA-256 checksum of `Nandra-Setup.exe`; you can compare it with:

```powershell
Get-FileHash .\Nandra-Setup.exe -Algorithm SHA256
```
