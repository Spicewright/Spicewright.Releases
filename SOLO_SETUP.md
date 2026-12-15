# Solo preview

Solo runs locally on Windows x64 and manages supported Dune: Awakening Solo saves.
It does not connect to official servers or replace the self-hosted Server portal.

1. Download the Solo installer or ZIP from the matching release. The ZIP contains
   the installer plus notices; it is not a different portable edition.
2. Compare the SHA-256 with the checksum asset. In PowerShell, run
   `Get-FileHash .\Spicewright-0.11.0-solo.preview.2-win-x64.exe -Algorithm SHA256`
   (substitute the downloaded filename).
3. Read the release's known limitations. Install per-user; no system-wide service
   is installed. Launch Spicewright and use its local browser interface.
4. Discover the intended Solo profile, confirm the character and make a verified
   Save Vault snapshot. Keep an independent backup as well.
5. Close Dune before applying save changes or restoring a snapshot. Never test a
   new game-build combination on your only save copy.

The 0.11.0-solo.preview.1 preview adds the seven character self-service actions:
ordinary items/resources, fill carried water, Solaris, scrip, intel, XP and added
unspent skill points. It also includes native augment visuals, immutable build
revisions and build-v1 JSON import/export. It retains Solo's INI tools, packages
and Save Vault. All four equipment designers use the same shared engine as Server.

Character writes require a matching supported installed game/reference build,
Dune closed and a verified whole-profile snapshot. An interrupted grant retains
its operation ID for an unchanged retry; do not change inputs to bypass an
uncertain result. Restoring a snapshot rolls back the entire profile. Quest and
research schematics, online grants and arbitrary skill-module unlocking are not
supported. Current reference build: 27266222; future builds are not implied safe.

The older 0.10.0-preview.4 draft (previously labelled 0.10.1 on Nexus) is unchanged
and superseded; it does not contain these parity features. Both versions remain
previews. Test results and remaining in-game checks are disclosed per release.

Do not port-forward the Solo interface. It is for this computer's local saves,
not a multi-user web service. No anti-cheat bypass is provided.
