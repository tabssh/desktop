# TabSSH Desktop — Plan

> What desktop needs to do. Tactical work-list lives in `TODO.AI.md`.
> Implementation specifics are deliberately omitted; the sync, backup
> and pairing formats are in `SPEC.md` because they are a contract
> with mobile.
>
> **Last updated:** 2026-12-26. Mobile is at DB v34, sync V3, backup v4.

---

## 1. Mission

TabSSH is one product with two clients:

- **Mobile** (`../android`) — primary. Drives the protocol and storage
  formats.
- **Desktop** (this repo) — second client, currently boilerplate.

Desktop must:

1. Round-trip every piece of user-visible data byte-exactly with mobile
   through the shared sync format. `SPEC.md` is the contract.
2. Surface the same connections, identities, snippets, themes, host
   keys, workspaces, groups, hypervisors so a user moving between
   phone and laptop never feels like they're using a different app.
3. Diverge only where the form factor demands it. Section 4 lists the
   desktop-only ergonomics; section 3 lists mobile-only patterns we
   deliberately don't carry over.

When in doubt, mobile leads.

---

## 2. Feature parity (what desktop has to be)

Status legend: ✅ done · 🔧 partial · 🔴 not started · 🚫 deliberately
out of scope (see §3).

| Capability | Mobile | Desktop |
|---|---|---|
| **SSH core** | | |
| Password / public-key / keyboard-interactive auth | ✅ | 🔧 |
| OpenSSH user certificates (`*-cert.pub`) | ✅ | 🔴 |
| SSH agent forwarding | ✅ | 🔴 |
| Always-on keepalive | ✅ | 🔴 |
| Proxy / Jump host | ✅ | 🔴 |
| `~/.ssh/config` import (live read on desktop) | ✅ | 🔧 |
| **Terminal** | | |
| VT100 / ANSI / 256-color / 24-bit | ✅ | 🔧 |
| Find / search in scrollback | ✅ | 🔴 |
| URL detection + click to open | ✅ | 🔴 |
| Drag-to-select range copy | ✅ | 🔴 |
| Cursor styles, font sizing | ✅ | 🔴 |
| **SFTP** | | |
| Dual-pane browser | ✅ | 🔧 |
| Multi-file upload/download with progress | ✅ | 🔴 |
| In-place remote file edit | ✅ | 🔴 |
| chmod editor | ✅ | 🔴 |
| SCP fallback | ✅ | 🔴 |
| **Tabs / sessions** | | |
| Multi-tab independent shells (one host, many shells) | ✅ | 🔴 |
| Reconnect on disconnected tab | ✅ | 🔴 |
| Reattach prompt when an existing tab is alive | ✅ | 🔴 |
| Tmux / Screen / Zellij auto-launch | ✅ | 🔴 |
| Session persistence across restarts | ✅ | 🔴 |
| **Connections / organisation** | | |
| Connection groups / folders | ✅ | 🔴 |
| Group sort + persistence | ✅ | 🔴 |
| Per-host color tag | ✅ | 🔴 |
| Identity abstraction (reusable credentials) | ✅ | 🔴 |
| Workspaces (named tab groups) | ✅ | 🔴 |
| Search / sort / multi-select bulk edit | ✅ | 🔴 |
| **Snippets / macros** | | |
| Snippets library with `{?var}` placeholders | ✅ | 🔴 |
| Recordable macros (raw byte replay) | ✅ | 🔴 |
| **Themes** | | |
| 23 built-in themes | ✅ | 🔧 (1 of 23) |
| Custom theme editor (GUI) | ✅ | 🔴 |
| WCAG contrast validation | ✅ | 🔴 |
| Per-host theme override | ✅ | 🔴 |
| **Hypervisor** | | |
| Proxmox VE | ✅ | 🔴 |
| XCP-ng | ✅ | 🔴 |
| Xen Orchestra (REST + WebSocket live updates) | ✅ | 🔴 |
| VMware ESXi / vCenter | ✅ | 🔴 |
| **Oracle Cloud Infrastructure (OCI Compute)** | ✅ | 🔴 |
| VM serial console via hypervisor API | ✅ | 🔴 |
| Snapshot / backup management | ✅ | 🔴 |
| **Sync** | | |
| `TABSSH_SYNC_V3` round-trip with mobile | ✅ | 🔴 |
| Sync Log, automatic newest-wins, per-entity toggles | ✅ | 🔴 |
| Backup / restore, archive v4 (reads v3) | ✅ | 🔴 |
| TabSSH Web server sync (`../web/SPEC.md`) | 🔴 | 🔴 |
| 3-way merge (base / local / remote, conflicts surfaced) | ✅ | 🔴 |
| QR pairing — receive | ✅ | 🚫 mobile-only direction |
| QR pairing — send | 🚫 | 🔴 desktop's role |
| **Storage** | | |
| SQLite schema at parity with mobile DB v34 | ✅ | 🔧 |
| OS keyring for every secret (no plaintext in DB) | ✅ | 🔴 |
| **Containers** | | |
| Docker / Podman / Incus / LXC hosts over SSH | ✅ | 🔴 |
| Compose stacks, run configs, image updates | ✅ | 🔴 |
| **Also on mobile** | | |
| Telnet | ✅ | 🔴 |
| Mosh | ✅ | 🔴 |
| Panes and pane groups | ✅ | 🔴 |
| Network routes, port knocking | ✅ | 🔴 |
| SPICE console, `.vv` files | ✅ | 🔴 |
| Direct VNC hosts and identities | ✅ | 🔴 |
| Cloud providers (11) | ✅ | 🔴 |
| Host monitoring and multi-host dashboard | ✅ | 🔴 |
| Cluster commands | ✅ | 🔴 |
| Domain / VPS trackers | ✅ | 🔴 |
| Recordings and casts | ✅ | 🔴 |
| Pastes | ✅ | 🔴 |
| Audit log | ✅ | 🔴 |
| Bulk import | ✅ | 🔴 |
| Update check | ✅ | 🔴 |
| Emoji host key fingerprint | ✅ | 🔴 |
| **Hardening** | | |
| Centralised error dialog with **Copy** button | ✅ | 🔴 |
| Crash reporter on next launch | ✅ | 🔴 |
| Cold-start commit-id marker in logs | ✅ | 🔴 |

Tactical tasks (which crate, which file, which method) are in
`TODO.AI.md`. This page only says **what** desktop has to be.

---

## 3. Mobile-only patterns we deliberately don't carry over

| Mobile feature | Why not on desktop |
|---|---|
| Custom on-screen keyboard (1–5 rows of CTL/ALT/arrows/symbols) | Real keyboard is always available |
| Volume keys adjust font size | Use Ctrl+`+`/Ctrl+`-`/Ctrl+Scroll |
| Swipe between tabs | Use Ctrl+Tab + mouse |
| SAF document URI permissions | Direct filesystem access |
| Foreground service + sticky notification | System tray |
| Android home screen widget | `.desktop` shortcut / Start menu pin |
| Foldable / sw720dp / book-mode layouts | Window is resizable |
| `FLAG_SECURE` screenshot blocker | Desktop OSes don't all expose an equivalent |
| Multi-touch / pinch-zoom | Mouse |
| Tasker integration | Shell scripts + the Phase-3 IPC |
| Voice typing into terminal | OS-level dictation |
| Shake-to-Tab, edge-swipe gestures | N/A |
| Bluetooth keyboard pairing UI | OS handles |

---

## 4. Desktop-only ergonomics (no mobile equivalent)

These are the desktop-side wins. They're explicitly **not** parity gaps —
they're divergences the form factor invites.

- System tray with show / hide window
- Auto-launch on user login
- CLI / headless mode
- Native installers per OS (`.deb`, `.rpm`, AppImage, `.dmg`, `.msi`)
- IPC for shell-script integration
- Multi-window per workspace
- Native drag-and-drop file upload from the OS file manager
- Live `~/.ssh/config` read (don't import a copy — reflect the user's
  existing setup)

---

## 5. Sync and backup — the contract with mobile

`SPEC.md` → "Cross-app formats" holds the container layout, sync package,
merge rules and backup archive. It is not repeated here.

- Do not add `#[serde(rename = "…")]` to sync structs unless it maps to
  the Kotlin property name
- Sync is not done until desktop and Android round-trip each other's sync
  file and backup archive in a test

---

## 6. QR pairing — the other contract with mobile

**Direction:** desktop sends, mobile receives. Desktop has filesystem
write access (e.g. `~/.ssh/authorized_keys`); phones don't.

**Wire format:** `SPEC.md` → "QR pairing".

**Non-goals (v1):**
- Bidirectional pairing (mobile → desktop).
- Continuous sync. Use §5 for that.
- Private key transfer. Public key line and fingerprint only.
- Multi-frame animated QR.

---

## 7. Behaviour to mirror

| Mobile behaviour | Desktop |
|---|---|
| Stored credentials never expire | 🔴 |
| Pasting never runs a command | 🔴 |
| Jump host and identity username rules | 🔴 |
| `Ctrl+Space` / `Ctrl+@` / `Ctrl+[` chord routing | 🔴 |

---

## 8. Acceptance criteria

Desktop is **"in line with mobile"** when:

1. Build is green on Linux / macOS / Windows in CI.
2. Sync and backup round-trip: files from mobile decrypt and apply on
   desktop and vice versa with the same content. CI test wired and
   green.
3. Every row in §2 is ✅, OR has a tracked TODO in `TODO.AI.md`, OR
   is in §3.
4. Database carries every entity and field of mobile's schema (v34).
5. OS keyring stores every secret (passwords, OCI PEMs, OCI
   passphrases, cloud tokens). The DB has zero secrets after lazy
   migration.
6. The §7 list is mirrored.
7. Telemetry-free — no analytics, no crash-reporter-as-a-service.

---

## 9. Cross-references

- `AI.md` — architectural ground truth for desktop.
- `TODO.AI.md` — tactical task list, dependency-ordered.
- `SPEC.md` — sync, backup and pairing formats.
- `../android/IDEA.md` — mobile's features.
- `../web/SPEC.md` — server sync contract.
- `../android/TODO.AI.md` — mobile's roadmap.
