# TabSSH Desktop — Project-Specific Rule Overrides

This file overrides rules from AI.md and the global CLAUDE.md.
**SPEC.md wins over everything.** Only add entries here when a rule must actively differ from the template or global default.

## Active overrides

None. All AI.md and global CLAUDE.md rules apply as written.

## Notes

- `project_name` resolves to `desktop` (the repository name), not the binary name.
  The binary is named `tabssh` — resolved from `crate_name` in IDEA.md `## Project variables`.
  Use `crate_name` anywhere the binary/crate name is needed; use `project_name` for the repo.
- `internal_name: tabssh` is frozen — on-disk paths (config, data, cache dirs) use `tabssh`, never `desktop`.

## Cross-app formats (Android is authoritative)

Checked against the Android code on 2026-12-26. When this section and the
Android code disagree, the code wins and this section is fixed. Paths are
under `../android/app/src/main/java/io/github/tabssh/`.

A change to any format here is a coordinated change across all three repos.
A sibling is not compatible until it reads the files Android wrote in
`../android/app/src/test/resources/fixtures/`; their passwords are in that
folder's `README.md` and the values to find are asserted in
`compat/SharedFixturesTest.kt`.

### Encrypted container (sync file and backup secrets)

Source: `sync/encryption/SyncEncryptor.kt`.

| Offset | Size | Content |
|--------|------|---------|
| 0 | 14 | ASCII `TABSSH_SYNC_V3` |
| 14 | 1 | KDF id, `0x01` = Argon2id (RFC 9106 v1.3) |
| 15 | 4 | Argon2id memory in KiB, big-endian |
| 19 | 4 | Argon2id passes, big-endian |
| 23 | 1 | Argon2id lanes |
| 24 | 1 | cipher id, `0x01` = AES-256-GCM (`0x00` reads the same) |
| 25 | 7 | reserved, written zero, ignored on read |
| 32 | 32 | salt |
| 64 | 12 | IV |
| 76 | n | ciphertext followed by the 16-byte GCM tag |

- Password is the UTF-8 bytes; key is 256 bits; no additional data
- Write: m = 65536 KiB, t = 3, p = 1
- Read with the header's parameters, within m 8..131072, t 1..10,
  p 1..16 and m >= 8p; anything outside is refused
- An unknown version, KDF id or cipher id is refused, never guessed
- V2 (PBKDF2) is not read or written
- A new random IV on every write. A sync file may keep its salt while the
  derived key is cached; a backup takes a new salt every time

### Sync file

Sources: `sync/models/SyncModels.kt`, `sync/data/`, `sync/merge/`,
`sync/tombstone/TombstoneRecorder.kt`, `sync/SAFSyncManager.kt`.

Plaintext is GZIP of UTF-8 JSON `SyncDataPackage`, inside the container.

- Field names are the Kotlin property names (camelCase), not the database
  column names
- Android omits fields that hold their default value. A reader must apply
  the Android entity's default for every absent field and ignore unknown
  fields
- Top-level keys: `metadata`, `connections`, `keys`, `themes`,
  `preferences`, `hostKeys`, `workspaces`, `snippets`, `identities`,
  `groups`, `hypervisors`, `certificates`, `macros`, `monitorSlots`,
  `hypervisorAccounts`, `vncHosts`, `vncIdentities`, `cloudAccounts`,
  `dashboardConfig`, `namedPreferenceFiles`, `portForwards`,
  `networkRoutes`, `paneGroups`, `telnetHosts`, `domains`, `vpsHosts`,
  `containerHosts`, `registryCredentials`, `composeStacks`,
  `singleContainerConfigs`, `containerAutoUpdatePolicies`, `secrets`,
  `tombstones`
- `dockerHosts` is read as an alias of `containerHosts`
- Entity fields are those of `storage/database/entities/`
- `preferences` is one object per category: `general`, `security`,
  `terminal`, `ui`, `connection`, `sync`, `keyboard`, `notifications`,
  `monitoring`, `multiplexer`, `accessibility`, `paste`, `audit`,
  `tasker`, `logging`, `containers`. A sibling keeps categories and keys it
  does not use and writes them back unchanged
- `namedPreferenceFiles` carries `TabSSH`, `cluster_commands` and
  `snippet_var_recall`
- `secrets` is a string map keyed: `conn_pw_{id}`, `telnet_pw_{id}`,
  `identity_{id}`, `key_passphrase_{keyId}`, `ssh_key_{keyId}` (base64 of
  the private key file bytes), `hypervisor_{id}`,
  `hypervisor_account_{id}`, `oci_private_key_account_{id}`,
  `oci_passphrase_account_{id}`, `vnc_host_{id}`, `vnc_identity_{id}`,
  `cloud_token_{id}`, `container_host_{id}`, `registry_credential_{id}`

Every entity has its own sync toggle; the five container entities share one.
All default on except dashboard config. A disabled entity is left out of
the package.

Never synced: tab sessions, audit log, paste records, sync state, shadows,
pending conflicts, sync log, built-in snippets, and what a device observed
(update check results, monitor up/down state, container host check time).

### Merge rules

- `connections`, `keys` (by `keyId`), `themes` (by `themeId`) and
  `hostKeys` merge three ways against the last agreed snapshot. Bookkeeping
  fields (`modifiedAt`, `syncVersion`, `syncDeviceId`, `lastSyncedAt`, use
  counters) do not count as a change
- With no snapshot the newer `modifiedAt` wins
- Identical content is never a conflict. Both sides changed: the newest
  edit wins automatically and is recorded in the sync log
- Asked of the user: a timestamp tie, edit against delete, host key
  mismatch. Host key conflicts offer keep local or keep remote only
- Every other entity is last-write-wins: a row is skipped only when the
  local `modifiedAt` is strictly newer
- Tombstone: `{entityType, entityKey, deletedAt, deviceId}`, kept 180 days.
  A row modified after `deletedAt` beats the tombstone
- `entityType`: `connection`, `key`, `theme`, `host_key`, `workspace`,
  `snippet`, `identity`, `group`, `hypervisor`, `certificate`, `macro`,
  `monitor_slot`, `hypervisor_account`, `vnc_host`, `vnc_identity`,
  `cloud_account`, `port_forward`, `network_route`, `pane_group`,
  `container_host`, `registry_credential`, `compose_stack`,
  `single_container_config`, `container_auto_update_policy`, `domain`,
  `vps_host`, `telnet_host`, `secret`
- `entityKey` is the id except for hypervisors, hypervisor accounts and the
  container entities, which use the natural keys in `TombstoneRecorder.kt`
- A secret changed locally since the last agreed hash is kept
  (`sync/merge/SecretPrecedence.kt`)
- A run whose content matches the file leaves the file untouched
- Sync on change is debounced 30 seconds

### Backup archive, version 4

Sources: `backup/BackupManager.kt`, `backup/export/`, `backup/import/`.

- ZIP; first entry `manifest.json` with `version` (4), `createdAt`,
  `appVersion`, `deviceModel`, `androidVersion`, `itemCounts`, `contents`,
  `secretsIncluded`. Android's parser requires the first five and
  `itemCounts` may be empty, so a sibling writes `deviceModel` as a string
  and `androidVersion` as an integer (`0`)
- Entity files `{"v":4,"items":[...]}`, with defaults written out:
  `connections`, `keys`, `themes`, `certificates`, `host_keys`,
  `identities`, `connection_groups`, `snippets`, `hypervisors`,
  `hypervisor_accounts`, `workspaces`, `cloud_accounts`, `macros`,
  `monitor_slots`, `vnc_hosts`, `vnc_identities`, `telnet_hosts`,
  `port_forwards`, `network_routes`, `pane_groups`, `domains`, `vps_hosts`,
  `container_hosts`, `registry_credentials`, `compose_stacks`,
  `single_container_configs`, `container_auto_update_policies`,
  `tab_sessions`, `audit_log` (each `.json`)
- Flat objects with `v`: `preferences.json` (by category),
  `dashboard_config.json`, `prefs_tabssh.json`,
  `prefs_cluster_commands.json`, `prefs_snippet_var_recall.json`
- `secrets.json` exists only in a password backup, as one encrypted
  container (not gzipped) holding
  `{"v":4,"passwords":{...},"ssh_keys":{...}}`. `passwords` uses the sync
  aliases above plus `pastebin_api_key`; `ssh_keys` is keyed by bare `keyId`
- A backup without a password contains no credential in any form
- Limits on read: file 64 MiB, expanded 128 MiB, entry 64 MiB, manifest
  1 MiB, 256 entries
- Version 3 (single JSON, or a whole encrypted container) still restores
- Merge restore keeps secrets already on the device; every secret that
  cannot be restored is reported
- Paste records are not backed up

### QR pairing

Sources: `pairing/`.

- QR text is base64 (standard or URL-safe) of a CBOR map
  `{version: 1, salt: bytes(16), nonce: bytes(12), ciphertext: bytes}`
- AES-256-GCM, 128-bit tag; key = Argon2id(6-digit code, salt,
  m = 65536 KiB, t = 3, p = 1)
- Plaintext is CBOR: `version` (1), `expires_at` (Unix seconds),
  `device_label`, `connections`, `groups`, `identities`
- Connection keys: `name`, `host`, `port`, `username`, `protocol`,
  `auth_type`, `terminal_type`, `encoding`, `compression`, `keep_alive`,
  `x11_forwarding`, `mosh_mode`, `agent_forwarding`, `theme`, `color_tag`,
  `group_name`, `identity_name`, `env_vars`, `post_connect_script`,
  `proxy_host`, `proxy_port`, `proxy_type`, `proxy_username`,
  `proxy_auth_type`, `ssh_key_public`, `ssh_key_fingerprint`
- Group keys: `name`, `parent_name`, `color`, `icon`, `sort_order`
- Identity keys: `name`, `username`, `auth_type`, `description`
- No password or private key is ever in the payload
- Definite-length CBOR only; text map keys; no floats or tags

### Themes

23 built-in themes, ids and colors from
`themes/definitions/BuiltInThemes.kt`; theme JSON from
`themes/parser/ThemeParser.kt`.

### Host key fingerprint

Source: `ssh/connection/EmojiFingerprint.kt`.

- Text form: `SHA256:` and the unpadded base64 of SHA-256 over the public
  key blob, as `ssh-keygen -l` prints it
- Emoji form: the first 72 bits of that digest, 6 bits per emoji, most
  significant bit first, indexing the 64-emoji SAS verification table of the
  Matrix specification (`data-definitions/sas-emoji.json`, Apache-2.0, needs
  attribution); variation selectors as in that file
- 12 emoji in two rows of six, separated by spaces, shown under the text form
- Test vector: `SHA256:47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU`
  (the digest of no bytes) gives `⚽ 🔔 🐎 🦄 🌳 💡` / `🎅 ⚓ 🐰 🐱 🍄 🌽`

### Stored credentials

Credentials never expire on a timer. A `passwordTTL` value in an old file is
read and ignored.

## App reset

app_reset: true
set_by: specification
