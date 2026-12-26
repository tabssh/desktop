# TabSSH Desktop — TODO

Feature status: `PLAN.md` §2. Formats: `SPEC.md` → "Cross-app formats".
Order matters: each block needs the ones above it.

## Storage
- [ ] Schema with every entity and field of Android Room v34
- [ ] All secrets in the OS keyring, none in the database

## Formats
- [ ] Encrypted container (`TABSSH_SYNC_V3`, Argon2id, AES-256-GCM)
- [ ] Sync package, merge rules, tombstones, secrets, Sync Log
- [ ] Backup archive v4, restoring v3
- [ ] QR pairing sender
- [ ] Emoji host key fingerprint
- [ ] Theme JSON and the 23 built-in themes (1 present)
- [ ] Round-trip tests against files produced by Android

## Server sync
- [ ] TabSSH Web client per `../web/SPEC.md` (needs the web server)

## Features
- [ ] Every 🔴 and 🔧 row in `PLAN.md` §2
