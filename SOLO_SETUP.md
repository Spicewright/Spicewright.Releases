# Solo preview

Solo runs locally on Windows x64 and manages supported Dune: Awakening Solo saves.
It does not connect to official servers or replace the self-hosted Server portal.

1. Download the Solo installer or ZIP from the matching release. The ZIP contains
   the installer plus notices; it is not a different portable edition.
2. Compare the SHA-256 with the checksum asset. In PowerShell, run
   `Get-FileHash .\Spicewright-0.10.0-preview.4-win-x64.exe -Algorithm SHA256`
   (substitute the downloaded filename).
3. Read the release's known limitations. Install per-user; no system-wide service
   is installed. Launch Spicewright and use its local browser interface.
4. Discover the intended Solo profile, confirm the character and make a verified
   Save Vault snapshot. Keep an independent backup as well.
5. Close Dune before applying save changes or restoring a snapshot. Never test a
   new game-build combination on your only save copy.

The first GitHub draft uses the unchanged 0.10.0-preview.4 build previously
labelled 0.10.1 on Nexus. That is the same artifact, not a newer feature update.
It does not include Server's newer character self-service, immutable build
revision history or the pending Solo parity work. Its release notes retain the
exact binary hashes and version disclosure.

Do not port-forward the Solo interface. It is for this computer's local saves,
not a multi-user web service. No anti-cheat bypass is provided.
