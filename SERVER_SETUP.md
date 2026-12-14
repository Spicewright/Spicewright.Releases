# Self-hosted Server preview

Server is a separate application for operators, not a toggle on Solo. Players
use a browser. This is an advanced preview: it does not install a service,
configure AMP, open firewall ports, issue certificates or create game roles.

## Requirements and boundaries

- Use the correct Linux x64 / Windows x64 archive. The .NET runtime is included.
  Linux binaries must be executable and use a compatible native environment;
  target-specific notes and test status are in the release, not a universal
  guarantee for every distribution/container/ARM machine.
- Keep PostgreSQL private. Set up a separate SELECT-only reader login and verify
  the installed game's database schema on a disposable restore first.
- Run under a dedicated unprivileged service account. Set
  `SPICEWRIGHT_SERVER_DATA_DIRECTORY` to a persistent private directory outside
  `wwwroot`; it stores portal accounts, encrypted connection data, keys and recovery
  backups. Back up that directory/keyring together. Never share it publicly.
- No accounts or passwords are shipped. There is no public registration.

## Initial administrator

Create a private UTF-8 password file containing a unique 14-128 character passphrase.
Restrict access to the operator/service account. Use the same data directory and
account that will run the service. On Linux:

```sh
export SPICEWRIGHT_SERVER_DATA_DIRECTORY=/var/lib/spicewright-server
chmod +x ./Spicewright.Server
./Spicewright.Server --bootstrap-admin owner --password-file /private/bootstrap-password.txt
```

On Windows use `Spicewright.Server.exe` and absolute Windows paths. Remove the
temporary password file after successful bootstrap. Do not put its contents in
command arguments, environment examples, screenshots or support posts. Start
the application normally; localhost development access is
`http://127.0.0.1:5188`. Configure production HTTPS before inviting players.

## Custom hostname, IP address and port

There is no required Spicewright domain or Cloudflare account.

- `SPICEWRIGHT_SERVER_URL` controls the internal listener, default
  `http://127.0.0.1:5188`. It is NOT the public browser URL.
- Set `AllowedHosts` to your exact browser hostname or IP (semicolon-separated
  for multiple hosts; no scheme/port). Examples: `portal.example.com` or
  `192.168.1.25`. Never copy another operator's host settings blindly.
- For reverse-proxy TLS, keep the listener private, set
  `SPICEWRIGHT_SERVER_TRUSTED_PROXIES` to the exact proxy IP(s), preserve the Host
  header and forward the external HTTPS scheme. No wildcard proxy trust.
- Set `SPICEWRIGHT_SERVER_ALLOW_HTTP_LOOPBACK=false` in production. Direct
  non-loopback HTTP, including LAN IP access, is rejected. An IP-based HTTPS URL
  needs a certificate trusted by clients and valid for that IP. Never advise users
  to bypass certificate warnings. HTTPS can terminate at Kestrel or a private proxy.
- A LAN/VPN is not by itself an exemption from the application's HTTPS guard.
  Internal proxy-to-application HTTP does not mean browser logins may use HTTP.

For a same-host TLS reverse proxy, example environment values are:

```text
SPICEWRIGHT_SERVER_URL=http://127.0.0.1:5188
SPICEWRIGHT_SERVER_DATA_DIRECTORY=/var/lib/spicewright-server
SPICEWRIGHT_SERVER_ALLOW_HTTP_LOOPBACK=false
SPICEWRIGHT_SERVER_TRUSTED_PROXIES=127.0.0.1
AllowedHosts=portal.example.com
```

The archive's `docs` folder includes a Cloudflare Tunnel guide as one optional
deployment path. Native packages are not ready-made Docker images.

## Accounts and read-only connection

Sign in, add your private database connection and test read-only roster access.
Create player accounts with temporary passwords and explicitly verify/assign
their characters. Names alone do not establish ownership. Each user can access
only their approved identities; even an administrator needs an assignment to grant.

## Optional equipment and character grants

Writes default OFF. Read `docs/EQUIPMENT_APPLICATION.md` and
`docs/CHARACTER_SELF_SERVICE.md` before enabling them. Test on a disposable full
restore of the supported native schema and retain an independent world backup.

1. Provision dedicated `spicewright_granter` and `spicewright_backup` roles. The
   writer must have no general table DML or superuser privileges; the backup role
   needs the reads necessary for a complete dump. Never use the game-owner login
   in the web app. Roles/passwords are operator-managed, not bundled defaults.
2. Review/install `setup/equipment-application.sql`, then
   `setup/character-actions.sql`, then `setup/character-catalog-seed.sql`, using a
   database administrator. The seed contains reference facts, not player data.
   The broker presently supports loopback PostgreSQL and the `dune` schema only.
3. Configure the private writer/backup JSON described in the equipment guide;
   pin the exact portal connection ID/world label, database and port. Set absolute
   matching-major-version `pg_dump` and `pg_restore` paths. These tools are NOT bundled.
4. Point `SPICEWRIGHT_SERVER_EQUIPMENT_CONFIGURATION` at that private file. To also
   enable general character actions set `SPICEWRIGHT_SERVER_CHARACTER_ACTIONS=true`.
   Do not enable anything until independent backup/recovery tests pass.

Every grant requires Offline state/expired timers and a verified whole-database
backup. Backups are retained, not automatically pruned: 8 GiB recovery storage and
2 GiB free-disk safety checks can block further grants. Operator retention and
recovery are deliberate tasks; the portal does not expose a world-restore button.
Read the full packaged guides for limits and interrupted-operation retry behavior.

Reference catalogue build: 27266222. No promise of compatibility with every later
game update; unsupported identities/schema fail closed. Experimental augments may
be clamped/ignored in-game. Plain LAN HTTP and online item delivery are not included.
