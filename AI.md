# {PROJECT_NAME} RUST APPLICATION Specification - 0.0.202701021952

**Name**: {project_name}

**About this file:** `AI.md` is the authoritative baseline specification for implementation; a scoped `SPEC.md` override applies as described below. Throughout this document, all references to `AI.md` refer to this file.

**Note:** `{PROJECT_NAME}` and `{project_name}` in this file are reference tokens, not setup-time text replacements. Their values are resolved from `IDEA.md ## Project variables` while `AI.md` remains read-only.

---

# PROJECT DESCRIPTION

**See `IDEA.md` for project-specific details.**

---

# SOURCE OF TRUTH AND IDEA.md PRECEDENCE

**See `IDEA.md` for features, data models, and business rules.**

IDEA.md is the project PLAN. AI.md (this file) is the authoritative baseline; an explicit project-specific rule in SPEC.md overrides that baseline within its stated scope.

| File | Role | Update When |
|------|------|-------------|
| **AI.md** | Authoritative implementation baseline (read-only) | No — use SPEC.md for an explicit project-specific rule override |
| **SPEC.md** | Explicit project-specific rule overrides and technical contracts for IDEA.md features this specification does not define — created only when a rule must differ from this baseline or a feature needs its contract. May be empty. An explicit override wins only within its stated scope. | When a project rule must differ from this specification or an IDEA.md feature needs a technical contract |
| **IDEA.md** | PROJECT PLAN - must follow AI.md | Features change, project variables change |

**Rule hierarchy:** explicit project-specific rules in SPEC.md > the AI.md baseline within that stated scope > any global tool configuration (`~/.claude/`, `~/.codex/`, `~/.agents/` and the like). Where SPEC.md says nothing, AI.md is authoritative.
**Rule:** If AI.md and IDEA.md conflict, AI.md wins. Fix IDEA.md.

## IDEA.md Required Layout

**Every IDEA.md MUST have exactly these three top-level sections, in this order. For a fillable template plus worked examples (Notes / Feeds / dotctl), see PART 13 → "IDEA.md REFERENCE".**

```markdown
## Project description

(Full project description — what the project is, who uses it, what problem it solves.)

## Project variables

(All project variables in `key: value` form. Required keys at minimum: `project_name`,
`project_org`, `internal_name`, `internal_org`. Add more as the project needs — `app_name`,
`official_site` (only when the user supplies it — never invented), `maintainer_name`, `maintainer_email`, `crate_name`, etc.)

Example:

    project_name:  notes
    project_org:   casjay
    # STABLE — set at first-time setup; change only on an explicit rename or fork reset
    internal_name: notes
    # STABLE — set at first-time setup; change only on an explicit rename or fork reset
    internal_org:  casjay
    app_name:      Notes
    crate_name:    notes
    # official_site is OPTIONAL: add it only when the user gives the real URL; omit the key otherwise

## Business logic

(Full business spec — the WHAT, not the HOW. Features, data models, user flows,
permission rules, business invariants, platform targets, input modes, accessibility,
security assumptions, and any exceptions.)
```

**Rules for `## Project variables`:**
- One variable per line: `key: value`
- Keys are **lower_snake_case** only
- The setup flow renders `{KEY_UPPER}` automatically by uppercasing the lowercase key
- Never guess values: use commands and existing files
- If a placeholder referenced by AI.md has no entry in `## Project variables`, setup MUST stop and ask instead of inventing a value

**Rules for `## Business logic`:**
- It MUST define the actual product scope for THIS project - not generic boilerplate
- It MUST state which app surfaces exist: GUI, TUI, CLI, or a subset — and whether the project is an RFC protocol daemon (PART 14) or a local client/server (IPC) split (PART 2 → "Local Client/Server (IPC) Mode"), and its instance model (PART 2 → "Instance Models")
- It MUST define user flows, stored data, trust boundaries, abuse cases, and platform constraints
- If a security-sensitive choice is intentionally allowed, the reason MUST be documented there
- `### Terminology` is REQUIRED when the project has words of its own, or gives a common word a narrower meaning; otherwise it is omitted. It is a table: `Term`, `Meaning` (one sentence), `Not` (words never used for it). One concept has one term, used exactly in code, commands, config keys, English UI text and docs. It never changes what a term of AI.md means and never renames what AI.md names; a project that shows users another word for one of those declares that label here.

## Migrating Existing `CLAUDE.md` Into `IDEA.md`

**If a repository already has a pre-existing `CLAUDE.md` or `.claude/CLAUDE.md` with real project details, those project details MUST be migrated into `IDEA.md`.**

**What belongs in `IDEA.md`:**
- project description / elevator pitch
- project-specific terminology (under `### Terminology`)
- project variables that can be expressed as `key: value`
- business logic, roles, flows, constraints, trust boundaries, abuse cases, and security exceptions

**What does NOT belong in `IDEA.md`:**
- generic Claude/Copilot usage instructions
- loader boilerplate whose job is only to point at `AI.md`
- duplicated global implementation rules that already live in `AI.md`
- stale code snippets, one-off notes, or tool chatter with no business/spec value

**Migration rules:**
1. Read existing `CLAUDE.md` and `.claude/CLAUDE.md` first - never overwrite blindly
2. Extract valid project-specific content and reorganize it into the required `IDEA.md` layout
3. Normalize discovered variables into lower_snake_case `key: value` entries
4. If `internal_name` cannot be proven, initialize it to `project_name` on first migration and treat it as stable after that. Do the same for `internal_org` ← `project_org`.
5. If statements from `CLAUDE.md` or `.claude/CLAUDE.md` conflict with `AI.md`, `AI.md` wins
6. After migration, keep root `CLAUDE.md` and/or `.claude/CLAUDE.md` only as short efficient loaders and keep the real plan/spec in `IDEA.md`, and mirror the final root `CLAUDE.md` content into `AGENTS.md` as a real file copy (never a symlink)
7. Never silently discard meaningful project-specific content; migrate it, trim it, or explicitly ask where it belongs

---

# PART 0: CRITICAL RULES - READ FIRST

## THIS IS A STRICT SPECIFICATION - NOT GUIDELINES

- Every item in this specification MUST be followed exactly unless explicitly marked optional
- This is not a suggestion document
- There are no silent exceptions
- If the spec says X, do X - not "improved X"
- If a requirement is clear but seems suboptimal, follow it and flag the concern for review. If it remains ambiguous or contradictory after reading its owning PART and applicable IDEA.md/SPEC.md sections, stop the affected work, tell the user what conflicts and ask how to proceed. Never invent an interpretation or silently deviate.

## ⚠️ CRITICAL: Align the Form, Keep the Function ⚠️

**Bringing a project in line with this spec changes HOW a feature is built, never WHAT it does.**

- When a rule here conflicts with existing behavior, change the form (markup, class, file, route or screen name, where it lives, which library) and keep the function. Example: a section this spec moves off the home page or main screen goes where the spec puts it (an about page, a settings screen); it is not deleted
- A prohibition or a closed list in this spec ("never", "only", "the complete list") governs how something is done; on its own it is never a reason to remove a feature. Removing one needs an explicit instruction from the user, or `IDEA.md` / `SPEC.md` naming it as a non-goal
- When the form cannot change without losing the function, stop and record the conflict in `TODO.AI.md` and report it as a spec defect instead of choosing
- An existing test is never deleted, skipped or weakened to make a change pass; a removed or weakened test is a regression
- **Search and read before every change:** find the code, the tests and the spec rule the change touches (search the codebase and this file), read them, then change them; never write from memory or assumption; then inventory the WHOLE topic before the first edit: list its terms (the name, synonyms, file names and paths, numbers and limits, and the wording that states it such as "only", "all", "one", "never more than"), grep each across the project (code, tests, docs, config, i18n catalogs, templates, examples, directory trees, checklists, CI and Makefile steps, `.claude/rules/*.md`, `IDEA.md`, `TODO.AI.md`) and this file, read every hit in its section and classify it as change, keep (with the reason) or reference, change every place that states the rule, then grep again so that each remaining hit is a deliberate keep; state the inventory (terms, counts, places kept and why) in the report. Then verify every claim of the text you write against its owner: for each table, file, key, route, section, role, command or ordering the text names or relies on, grep its definition and confirm the property you assert (the store or file it lives in, who owns it, its type, which rows share a transaction, which step runs first, what happens on a crash between two steps), never assume that two things named in one sentence live together, and do not write a claim the definitions do not confirm; list each named entity with the line that confirms it. A change that edits only the place the task names while other places of the same topic remain is not finished

## ⚠️ CRITICAL: Spec-Driven and Test-Driven ⚠️

**Projects built on this spec are spec-driven and test-driven: the spec says how the project works, the tests prove it works that way, and the code is written to pass them.**

- Order of work: read the spec sections, make ALL the related changes together with the tests that assert what the spec says, then run the gate ONCE over the whole change set; never a test, build or lint run after each file or edit. A test asserts the new behavior, so it would fail on the old code
- A test asserts the behavior the spec defines, never whatever the code currently does; a test copied from the code's current output freezes its bugs in place
- When code and a test disagree, the spec decides: fix the code to match the spec; change a test only when the spec changed
- Every ordered sequence, checklist item and MUST/NEVER rule in this spec with observable behavior has a test that fails when it is violated. Example: the spec orders loading the settings before the UI reads them; a start that reads first fails the test
- Details: "Spec-Driven Tests" in the testing PART

## Attribution

**AI operates on behalf of the user in a Senior Developer / UI-UX Designer capacity.**

## ⚠️ CRITICAL: File Paths and Project Root

- Project root is `{project_dir}`: the Git top-level from `git rev-parse --show-toplevel`; without Git metadata, the directory containing `AI.md`. All paths are project-relative unless explicitly noted.
- Do not scatter top-level files unnecessarily
- Runtime-generated files are not committed
- AI must not move the project root or invent sibling repositories
- **Project scope:** This template governs only this project's files and work. A path outside `{project_dir}` (for example, `../../myotherproject/repo` or `/usr/bin/myscript`) is not subject to this project's layout, naming, or validation rules; a mismatch there is not a defect in this project. Do not inspect or change an outside path just to make it match. Explicit external runtime or deployment paths remain part of the product contract, not project source files.
- **Never edit files outside the project root to work around a problem inside it** — no host system files (`/etc/*`, shell rc files, systemd units), no sibling/other repositories, no global tool configs. A failing build, missing dependency, or broken tool inside the project is fixed in the project's own code/config/Docker image, never by reaching outside it. The only exception is an external path the user explicitly names for that specific task

## ⚠️ CRITICAL: AI.md is the Source of Truth

- `AI.md` is read-only during routine work
- `IDEA.md` is where project-specific values and product rules live
- Internet access is available and must be used when an external or technical fact is uncertain or may have changed. Check current authoritative documentation, project sites, standards/RFCs, release notes, security advisories/CVEs, and other sources needed to verify it; ask only if a project-specific behavior choice remains undefined after those checks.
- Loader files (`CLAUDE.md`, `.claude/CLAUDE.md`) stay short and point back to `AI.md`
- If a loader file and `AI.md` disagree, `AI.md` wins
- `.claude/memory/` holds durable, project-specific knowledge discovered during
  development — decisions, gotchas, conventions unique to this codebase — distinct
  from `AI.md` (spec) and the loader files above. Committed to the repo, not
  gitignored. One markdown file per topic, YAML frontmatter (`name`, `description`,
  `type: project`), indexed by `.claude/memory/MEMORY.md`, read on demand. Same
  credential-masking rule as everywhere else. `~/.claude/**` (global) stays
  read-only, deployed only via `claudemgr/config`'s `install.sh`; `.claude/memory/`
  here is read/write in this repo directly

## ⚠️ CRITICAL: Specification Outranks Global Configuration ⚠️

**The project's spec files outrank every global, user-level or machine-level instruction.** The global files of an AI tool (`~/.claude/` with its `CLAUDE.md`, memory, settings, agents, skills and hooks, `~/.codex/`, `~/.agents/`, `~/.gemini/`, and any other user-level or machine-level instruction, memory, rule or agent definition a tool loads) are defaults for work that has no project specification. In a project with `AI.md`, global files never override the AI.md baseline or an explicit project-specific SPEC.md override. The SPEC.md override applies only within its stated scope; AI.md remains authoritative wherever SPEC.md is silent.

| Rule | Detail |
|------|--------|
| **Order of authority** | An explicit project-specific override in `SPEC.md`, then the `AI.md` baseline wherever that override is silent, then any global configuration. `IDEA.md` never overrides any of them |
| **Conflict** | When a global rule and the specification differ (commit format, comment style, directory naming, build method, tool choice, output style, anything), the specification wins, with no question to the user and no blending of the two |
| **Silence** | A global rule applies only where the specification says nothing about the subject. Once `AI.md` or `SPEC.md` defines it, the specification's answer is the whole answer |
| **Never loosens** | A global file never relaxes a requirement of the specification, never permits what the specification forbids and never turns a required step into an optional one. A global "ask first" or "never do X" does not cancel work the specification requires |
| **Remembered preferences** | A preference carried in a tool's memory, a cache or an earlier session ("last time we did it this way") is a global rule and follows the same order. It is re-checked at the moments listed in "Always Work From the Newest Spec Files" |
| **Not overridden** | The user's own instructions in the current conversation, and the confirmation a tool asks before a destructive action. Those come from the user, not from a global file |
| **Loaders** | A project's loader files (`CLAUDE.md`, `AGENTS.md` and any tool-specific equivalent) point to `AI.md` and carry at most the short critical-rules summary of this file's loader template; that summary repeats `AI.md`, never overrides, loosens or adds to it, and where the two differ `AI.md` wins and the loader is refreshed |
| **Reporting** | A global rule found to contradict the specification is not followed, and the global file is never edited from a project session. When the global rule is wrong for projects in general, say so to the user in one line |

## ⚠️ CRITICAL: Always Work From the Newest Spec Files

**`AI.md`, `IDEA.md` and `SPEC.md` (and `TODO.AI.md`, `TODO.md` and `PLAN.AI.md`) can change while a session is open:** the user edits them, a `git pull` or merge brings new versions, the template is copied over `AI.md`, another tool or session writes them. Whatever was read earlier in the session, or remembered after the context was compacted or cleared, is a cache and may be stale. The assistant never works from that cache without checking it. When the copy in memory and the file on disk disagree, the file on disk wins.

| Step | Rule |
|------|------|
| **Fingerprint when reading** | Every time one of these files (or a PART of it) is read, note its fingerprint: its size and modification time (`stat -c '%s %Y' {file}`) and, in a git repository, the last commit that touched it (`git log -1 --format=%h -- {file}`) |
| **Check before acting** | Compare the fingerprints, and run `git status --porcelain -- AI.md IDEA.md SPEC.md`, at each of these moments: before starting each new user request, before starting to implement a PART or a TODO item, after any `git pull`, checkout, merge or `git stash pop`, after the context is compacted or cleared, and before writing a commit message. This is a status check, not a re-read: it costs one short command |
| **Re-read only what changed** | A changed, new or missing file counts as changed (a newly created `SPEC.md` or `IDEA.md` can override what was assumed). Read the difference (`git diff` against the version that was read, or the headings that moved) and then only the affected PARTs or sections, never the whole file. A fingerprint that was never recorded counts as changed |
| **Say what changed** | State in one line which file changed and which part of the work in progress it affects, update the task list or plan to match, then continue. A change that contradicts work already done is fixed before more work is built on it |
| **The user never has to say a file changed** | The check above runs on its own at the listed moments. An edit to `AI.md`, `IDEA.md` or `SPEC.md` is picked up from the files on disk at the next check; the assistant never waits to be told, and never answers from what a file said earlier in the session |
| **Agents the assistant launches** | A subagent or fork works from the current files, not from a summary. Its prompt names the files and the PARTs or sections that apply (never rules paraphrased from memory) and says to read them from disk; the agent runs this same fingerprint check when it starts, and its start counts as "before starting each new user request". When the report comes back, the launching instance runs the check again before it uses the report, and an edit made while the agent worked is applied before the work continues |
| **If it cannot be checked** | When the files cannot be read or the fingerprint command fails, say so and do not guess from memory |
| **What this never allows** | Re-reading the whole specification after every edit, or editing `AI.md` in a project (it stays a read-only copy of the template): the check above is the only recurring cost |

## ⚠️ CRITICAL: Keep Documentation in Sync

Update these when their subject changes:
- `IDEA.md` when features or variables change
- `README.md` when install, usage, or packaging changes
- `LICENSE.md` when dependencies or attribution changes
- CI/CD docs or scripts when release mechanics change

## ⚠️ CRITICAL: One Coherent Product

This specification defines **one Rust application** with shared core logic and up to three presentation layers:
- GUI (preferred when available)
- TUI (fallback for interactive terminals)
- CLI (fallback for non-interactive/plain execution)

The primary application program uses one shared core and runs as one process per invocation. Its one static binary contains the declared surfaces; when IDEA.md declares GUI, the GUI is built into that same binary ("Built-in GUI"), with no second build or artifact. A declared `{project_name}-agent` is a separate optional process. The app may make outbound network calls to remote services it consumes. It opens no network listener unless IDEA.md declares the conditional RFC protocol server daemon; that daemon is an inbound service governed by PART 14. A local client/server split is IPC governed by PART 2, not a network daemon.

## ⚠️ CRITICAL: No Host Toolchain or Binary Execution

The Rust toolchain and any compiled artifact from this project MUST NOT run on the host machine.

- Never invoke `cargo`, `rustc`, `rustfmt`, `clippy`, `cargo test`, `cargo run`, `cargo doc`, `cargo build`, `cargo install`, or any project binary from `target/` directly on the host
- Every build, test, lint, format-check, doc-gen, run, install, package, and manual debug session executes inside a project-provided Docker container
- The host's role is limited to editing source files, version control, and orchestrating Docker
- CI and local commands documented in this spec are illustrative shapes; the **actual invocation** is always Docker-wrapped (see PART 5 → "Docker Rule")
- If a contributor's environment cannot run Docker, they cannot build/test this project — that is intentional, not a bug

This rule has no opt-out. There is no "just this once" exception for `cargo test` on the host.

## ⚠️ CRITICAL: X11 AND Wayland Are Both Required

**GUI is the default display mode.** An application that needs none says so in `IDEA.md` and/or `SPEC.md`; it then carries no display libraries, GUI tests or display forwarding, and its TUI and CLI stay unchanged. GUI means the display mode only, never the TUI or CLI. Wherever this document speaks of IDEA.md declaring a GUI, it means that neither file turns the GUI off. A GUI runs on X11 and Wayland (Linux and BSD), macOS and Windows, on the platforms the application targets; no application ships a GUI for only one of X11 or Wayland.

If this project ships a GUI surface, it MUST support **both** X11 and Wayland as first-class display backends.

- Wayland-only GUIs are not acceptable
- X11-only GUIs are not acceptable
- The chosen GUI stack/toolkit must be one that natively supports both, or the app must integrate both backends
- Display detection at runtime must consider `WAYLAND_DISPLAY` AND `DISPLAY` and pick the appropriate backend
- GUI smoke testing inside Docker MUST be runnable against both an X11 socket and a Wayland socket: virtual ones inside the container (no desktop needed, "GUI verification") or, where the host has a desktop, forwarded from it (see PART 5 → "Docker Rule")
- IDEA.md or SPEC.md may declare GUI out of scope, but it may NOT declare "X11 only" or "Wayland only"
- Reconciling X11/Wayland with the static-binary rule: Linux builds speak both protocols from Rust, with `x11rb` and `wayland-client` without `client_system`. `x11-dl`, `winit` and `dlopen` features load shared libraries at run time, which a static binary cannot, so Linux builds use none of them ("Built-in GUI").

## ⚠️ CRITICAL: Rust-Only Application

This project's source code is **exclusively Rust**.

- All application code, library code, build automation, and test code in this repository is written in Rust
- No C, C++, Objective-C, Swift, Go, Python, JavaScript, TypeScript, or shell-script source files contribute to the produced binary
- `Makefile` and `scripts/` are used for build automation — they orchestrate Docker invocations but MUST NOT contain application logic; Rust-side build logic lives in `build.rs` and the optional `xtask/` crate
- Small `docker/rootfs/usr/local/bin/entrypoint.sh` and `docker/` shell helpers are tolerated because they orchestrate the container, not the application; they MUST NOT contain application logic
- Third-party crates that internally vendor C code (e.g., compression, crypto, SQLite, GUI) are allowed only when (a) no pure-Rust equivalent is viable, (b) the C code is statically linked into the final binary, (c) it does NOT require a system C lib at runtime (no `*-sys`-style dynamic linkage to system-installed `.so`/`.dylib`/`.dll`), and (d) the dependency is documented in `IDEA.md` and `LICENSE.md`. The Pure-Rust Library Stack in PART 5 pre-grants this exception for the `rustls` crypto provider `aws-lc-rs` only — small, audited, ubiquitous, and the provider whose default key-exchange list includes the hybrid ML-KEM group (`ring` remains a supported provider but does not offer ML-KEM) — which still requires LICENSE.md attribution but does not need a per-project IDEA.md write-up. Larger vendored-C dependencies like `rusqlite` with `bundled` remain a per-project IDEA.md exception.
- **Prefer pure-Rust crates whenever a viable one exists.** Pure-Rust crates are what make the single-static-binary rule and cross-platform GUI (Windows / macOS / Linux / BSD) achievable in practice — every `*-sys` crate dragged in becomes a portability and build-system tax. See PART 5 → "Pure-Rust Library Stack" for the recommended crate-by-capability list.
- Never introduce a build that requires a system C/C++ toolchain on the user's machine — the project Docker image is the only required build environment

## ⚠️ CRITICAL: Single Static Binary

The required deliverable for each supported target is **one statically linked default binary** that runs without external runtime dependencies on the user's system beyond the kernel. It contains the declared CLI/TUI surfaces. When IDEA.md declares a GUI, it is built into the same binary ("Built-in GUI").

**Required build outputs per target:**

| Target | Linkage | Notes |
|--------|---------|-------|
| `x86_64-unknown-linux-musl` | fully static (musl libc) | Default Linux release target |
| `aarch64-unknown-linux-musl` | fully static (musl libc) | Default ARM64 Linux release target |
| `x86_64-unknown-freebsd` / `x86_64-unknown-netbsd` / `x86_64-unknown-openbsd` (and aarch64 equivalents) | native BSD libc, statically linked where the platform supports it | BSD targets use the platform's own libc — they are NOT musl; opt-in per IDEA.md |
| `x86_64-pc-windows-gnu` | static CRT via `-C target-feature=+crt-static` | Single `.exe`; `casjaysdev/rust:latest` does not ship an MSVC toolchain — `*-pc-windows-msvc` is NOT buildable, use `-gnu`/`-gnullvm` |
| `aarch64-pc-windows-gnullvm` | static CRT via `-C target-feature=+crt-static` | Single `.exe`; no MSVC toolchain in the image — use `-gnullvm`, not `-msvc` |
| `x86_64-apple-darwin` / `aarch64-apple-darwin` | system frameworks only (Apple does not allow static libSystem) | "Static" here means: no third-party dynamic libraries; only Apple-provided frameworks resolved at runtime |

**Rules:**
- No `glibc` runtime dependency on the default static Linux release artifact — musl by default. A declared GUI keeps the Linux binary static ("Built-in GUI"). BSD default artifacts use the platform's native libc and are statically linked where the platform allows.
- A BSD artifact may link the base system libc dynamically where the build environment has no static libraries for it; the static rule is about third-party libraries. It is cross-compiled in the Docker image when the image can link the target, and otherwise built and tested inside a QEMU/KVM guest of that BSD, the one toolchain environment allowed besides Docker, never on the host
- No third-party `.so` / `.dylib` / `.dll` shipped alongside the binary
- The static check, for every release target: On Linux musl, `readelf -d` shows no `NEEDED` entry and `readelf -l` shows no interpreter (a `static-pie` or statically linked ELF). A Windows executable imports only Windows OS system DLLs (including `KERNEL32`, `ADVAPI32`, `bcrypt`, `bcryptprimitives`, `ntdll` and the `api-ms-*` Universal CRT forwarders), never a MinGW runtime DLL or a third-party DLL. macOS and BSD follow the platform lines of the single-static-binary rule. A crate that vendors C is allowed when the release binary of every target passes this check; it was verified in `casjaysdev/rust:latest` for `rustls` with the `aws-lc-rs` provider (`x86_64-unknown-linux-musl` static-pie, `aarch64-unknown-linux-musl` statically linked through `cargo zigbuild`, `x86_64-pc-windows-gnu` with system DLLs only; `aarch64-pc-windows-gnullvm` with system DLLs only).
- No `LD_LIBRARY_PATH`, `DYLD_LIBRARY_PATH`, or wrapper-script tricks to find runtime libs
- `cargo --config .cargo/release-paths.toml build --release --target x86_64-unknown-linux-musl` inside the Docker image MUST produce a binary that passes a "no unexpected dynamic deps" check (`ldd`, `llvm23-otool -L`, `llvm23-objdump -p`) appropriate to the target
- X11 and Wayland are runtime-discovered display sockets, not link-time dependencies — see "X11 AND Wayland Are Both Required"
- A declared GUI is part of that binary ("Built-in GUI")
- Plugin systems, `dlopen` of arbitrary user code, and runtime extension loading from disk are forbidden unless IDEA.md explicitly defines a hardened plugin contract

## ⚠️ CRITICAL: Self-Contained Assets

The single binary contains **everything the app needs to function**. The user is not required to install fonts, themes, icons, templates, schemas, locales, or any other support file separately.

- Embed assets at build time using `include_bytes!`, `include_str!`, `rust-embed`, or an equivalent compile-time embedding pattern
- Fonts, icons, theme data, default config, JSON/YAML schemas, SQL schemas, web assets (if any), localization catalogs, default templates, and licenses-to-display all live inside the binary
- The `assets/` directory in the repo is a **build-time source tree** for embedding — it is not a runtime install target
- The app may **read** user-provided config and data from per-user paths (PART 4 → "Path Rule"), and may **write** cache/state there, but it must run with full default functionality when those paths are empty
- Network/CDN fetches at first run to "download missing assets" are forbidden
- A new install on an air-gapped machine MUST work end-to-end with only the binary present

## Licensing & Features

| Rule | Description |
|------|-------------|
| **Source MIT, binaries GPL** | Source code is MIT and every built binary is GPL-3.0-or-later; third-party parts keep their own licenses, and an AGPL dependency is allowed only when IDEA.md names it ("Licensing Policy") |
| **3rd party attribution** | All third-party licenses are listed in `LICENSE.md`. Generation, allowlist/denylist, IDEA.md exception path, and the user-visible licenses surface live in PART 11 → "License Compliance" |
| **One definition** | `LICENSE.md` has three parts: source code, built binaries, attributions ("Licensing Policy") |
| **Free & open source** | No paid tiers, enterprise gating, or artificial feature segmentation |
| **No premium features** | GUI, TUI, and CLI surfaces expose the same core product capabilities where applicable |
| **No activation gates** | No license keys, phone-home unlocks, or paywalled code paths |

**NEVER implement:**
- upgrade/paywall prompts for core functionality
- hidden features enabled by payment tier
- telemetry-based licensing enforcement
- artificial limits used for monetization

---

# PART 1: PROJECT FILES & GOVERNANCE

## Repository Rename

**When the user says to rename the project or repository, or to move it to another organization, the AI changes everything in the files and on the remote, and never moves or renames the local directory.** Moving a directory out from under a running session or process breaks it, so only the user does that.

- **Change:** every reference the naming rules of this file say a rename changes, the remote repository's name or owner, the `origin` URL, and the repository description, website and topics
- **Record:** add an item to `TODO.AI.md` with the old and new organization and name, the current directory, the directory expected by the path pattern, and the `mv` command for the user
- **While the directory is still old:** the new names are current. Take them from `IDEA.md` and the `origin` URL, never from the directory name, and never change a new name back to match the directory
- **After the user moves it:** when the directory matches the recorded path, remove the item; the old names are history

## Repository Metadata

**The AI keeps the remote repository's description, website and topics true; the user never does this by hand. This is standing permission to edit these three fields without asking.**

| Field | Value |
|-------|-------|
| **Description** | One plain line saying what the project is and does, taken from `IDEA.md`. A placeholder (`repo for …`, the bare name) or an empty value is always replaced |
| **Website** | The official site, else the published documentation site (ReadTheDocs, then Pages), else empty; never guessed or derived from the name |
| **Topics** | A few lowercase tags: language, project type and main features |

- **When:** after the first push, whenever the source of a value changes, and whenever a placeholder or stale value is noticed
- **How:** the provider's CLI or API (GitHub: `gh repo edit` with `--description`, `--homepage`, `--add-topic`; `glab` and `tea` or their APIs elsewhere)
- **Visibility:** the AI never changes it unless the user specifically says so ("make the repo public", or similar wording)
- **Never:** change the name (except on a rename the user asks for, "Repository Rename"), default branch or any other setting; edit a repository the user does not own (forks and external contributions); put private or secret information in a value
- A provider that cannot be reached or refuses is reported, and does not block the work

## Project Files

| File | Purpose | Update When |
|------|---------|-------------|
| **AI.md** | Implementation spec (HOW) - authoritative baseline, read-only | No — use SPEC.md for explicit project-specific rule overrides |
| **SPEC.md** | Project-specific rule overrides (optional, may be empty) | When a project rule must contradict this specification or global |
| **IDEA.md** | Project plan (WHAT) | Features or variables change |
| **TODO.AI.md** | Task tracking (AI-owned) | Tasks added/completed |
| **TODO.md** | Task tracking (human-owned) | AI may mark done; never delete/empty |
| **PLAN.AI.md** | Implementation plan (AI-owned) | Planning new work |
| **PLAN.md** | Implementation plan (human-owned) | AI may mark done; never rewrite wholesale |
| **PROMPT.md** | Prompt/instructions (human-owned) | AI reads and follows it; never rewrite or delete |
| **README.md** | User-facing install/usage docs | Usage changes |
| **LICENSE.md** | Project + dependency licenses | Dependency set changes |
| **release.txt** | Optional local-build version (Makefile only; empty or missing = untagged rule) | Local-build version changes |
| **site.txt** | Optional official site/homepage URL | Official site changes |
| **deny.toml** | `cargo-deny` license / advisory / bans / sources policy (PART 11 → "License Compliance") | Policy or allow/deny set changes |
| **about.toml** | `cargo-about` configuration (allowlist of accepted licenses for attribution generation) | Accepted-licenses set changes |
| **about.hbs** | `cargo-about` Handlebars template controlling the format of the generated `LICENSE.md` GENERATED region | Output-format changes |
| **Makefile** | Build, test, run targets for local development. Convenience wrappers around the Docker-wrapped commands. **Never called from CI workflow `run:` steps** (PART 10 → "CI/CD Rules") | Local-dev targets change |
| **.dockerignore** | Build-context exclusions; Rust-specific entries: `target/`. See `dockerfile_conventions.md` → ".dockerignore" for the full standard entry set (version control, `.env`, build artifacts, `volumes/`, OS files, markdown/LICENSE). `docker/`, `src/`, `Cargo.toml`, `Cargo.lock`, `build.rs`, `release.txt` are NEVER excluded. | Build-context surface changes |
| **renovate.json** | Single Renovate config covering Cargo deps, GitHub Actions SHAs, and Docker digests across all five providers. Dependabot forbidden (PART 9 → "Dependency Governance") | Update-policy changes |

## Mandatory Compliance Schedule

| When | Action | Purpose |
|------|--------|---------|
| Before each task | Read only the spec parts relevant to what you are about to implement — do not pre-load speculatively | Prevent token waste |
| Every 3-5 changes | Stop and verify against spec | Catch drift early |
| Before task completion | Full compliance check | Ensure correctness |
| When uncertain about a spec requirement | Read that specific section — never guess, never rely on prior-session memory | Accuracy without waste |

**Hook-enforced:** `spec-guard.sh` blocks Edit/Write on project files until AI.md/SPEC.md has been Read this session; the gate re-arms after every compaction.

## Self-Validation Loop

**AI MUST verify its own work with real tools before reporting a task as done. Do not rely on "the code looks right."**

**This rule applies to EVERY change type covered by this specification — library/API logic, GUI/TUI/CLI binaries, single-static-binary build, asset embedding, Docker, CI/CD, configuration, documentation, security — not only one category.** Whatever you touched, you verify.

Getting code correct on the first try is much harder than iterating with feedback. Close the loop every time. All execution goes through the project's containerised targets — never bare host cargo.

| Change type | How to verify |
|-------------|---------------|
| Library / API logic | Run the project's test target inside the container; exercise the API directly; compare output against expected |
| Behavior-preserving refactor | Diff outputs of old vs. new path on representative inputs (don't trust that the diff "looks right") |
| CLI binary | Run the binary in the container; exercise relevant flags including `--help`/`--version`; check stdout, stderr, and exit code |
| TUI binary | Run in the container; verify rendering, keyboard input, and screen redraw on resize/exit |
| GUI binary | Run in the container; verify the rendered window under BOTH X11 AND Wayland forwarding (per the X11/Wayland mandate); confirm input events reach the app |
| Single static binary requirement | Confirm the artifact is a single self-contained file and that it runs on a clean container with no extra runtime install |
| Asset embedding | Confirm assets are loaded from the binary itself (not from a host path); test on a container without the source tree mounted |
| Performance change | Measure before AND after — don't assume parallelism, caching, or "cleaner" code is faster |
| Bug fix | Reproduce the bug FIRST so you have a failing signal, then verify the fix makes it disappear; add a regression test where feasible |
| Configuration / settings | Start the binary with the new config; verify defaults; verify validation rejects bad input with a useful error |
| Docker / container build | Build and verify each image variant as appropriate to the change: `:devel` (debug binary) for logic changes, `:latest` (release binary) for release verification. Run the container; smoke-test the binary inside it; for GUI, verify display forwarding still works. |
| CI/CD workflow | Run the workflow on a branch (or equivalent dry-run); verify each job's exit status, not just YAML validity |
| Logging / error paths | Trigger the error path; verify the log line/structured event was emitted with expected fields |
| Security-sensitive change (auth, crypto, input validation, plugin/dlopen contracts) | Test both the success path AND attempted bypass paths; never assume a guard works without exercising it |
| Documentation / README | Render markdown locally; verify links, code samples, and example commands actually work |
| Type / lint / build correctness | The project's containerised check, clippy, and build targets — green across all |

**Iteration rules:**
- Checks run once, after all related changes are made, never after each file or edit
- A failed check is data, not failure — fix everything it reported, then run it again until green
- Never report "done" while any verification is still red
- If a check reveals the change is wrong in a way that can't be patched, revert and re-plan; do not paper over a failing check
- When verification is genuinely impossible in this environment (no display, no DB, no network): say so explicitly. List what was checked and what could not be, so the user knows where to look

**Reference:** based on published guidance about AI coding agent self-validation (Eivind Kjosbakken, Towards Data Science, 2026) — when an AI agent is given verification tools (output diffing, browser/display, test runners) and allowed to iterate, one-shot success rate, run length, and task complexity all improve substantially.

## Loader Files

| Tool | Primary Loader | Alternate Loader | Personal Override |
|------|----------------|------------------|------------------|
| Claude Code | `CLAUDE.md` | `.claude/CLAUDE.md` | `CLAUDE.local.md` |

**AGENTS.md (REQUIRED, root):** Many non-Claude coding agents/tools read `AGENTS.md` at the project root instead of `CLAUDE.md`. Generate/reconcile `AGENTS.md` as an exact copy of root `CLAUDE.md`'s final content — same loader text, kept in sync whenever `CLAUDE.md` changes. Always a real file copy, never a symlink (symlinks are not portable across all platforms/filesystems).

**Loader rule:** loader files stay short. Long-form product content belongs in `IDEA.md`; long-form implementation policy belongs in `AI.md`. A loader and any `ai-rules.md` carry the topic-inventory rule of "Search and read before every change" as one line: before the first edit, grep every term, file name, number and limit of the topic across the project and change every place that states it. A loader is at most 150 lines and 16 KiB (hard ceiling 200 lines; `AGENTS.md` is the same text and Codex reads it under a 32 KiB combined cap) and each rule file at most 200 lines. The same loader content is also mirrored into `AGENTS.md` at the project root as a real file copy — never a symlink.

## Commit workflow (required on every commit)

1. `git status --porcelain` + `git diff --stat` — see exactly what changed.
2. **Test gate** — the primary session runs `make test` (the Rust tests, run in Docker), through the project's configured gate runner if it has one; it must pass before commit. Never skip it.
3. **Lint gate** — the primary session runs the Commit-time lint gate command in the Quality Checklist. Fix every finding, including pre-existing findings, and rerun until the lint gate passes. A lint-agent report does not satisfy this gate.
4. Write `{dir}/.git/COMMIT_MESS` from that output — every changed or untracked file needs a `- path: change` bullet (a `- dir/: …` bullet covers the files beneath it); never from memory.
5. **Doc-sync line** — for whichever of `IDEA.md` / `README.md` exists at the project root, add `- IDEA.md: updated (<what changed in Business Logic>)` or `- IDEA.md: N/A — no user-facing change` (the same for `README.md`); only Business Logic changes count as "updated".
6. Re-read `COMMIT_MESS` against the diff; rewrite if anything is missing or wrong.
7. `gitcommit --dir {dir} all` — the only commit path; never bare `git commit` or `git push` (they bypass signing and the unified commit+push wrapper), never `-m`/`--message`. Call it as plain `gitcommit` with no path prefix and never read its script. `gitcommit --dir {dir} spec` commits only markdown spec files.

**Format:** `{emoji} Title (≤64 chars) {emoji}` + blank line + body + `- path: change` bullets. Emoji map: ✨ feat · 🐛 fix · 📝 docs · 🎨 style · ♻️ refactor · ⚡ perf · ✅ test · 🔧 chore · 🔒 security · 🗑️ remove · 🚀 deploy · 📦 deps. No bare `@` handles (they notify and link a GitHub user); no AI attribution trailers; never invent a role label such as "operator decision" for who made a change — state the fact plainly ("removed at the user's request") or leave the attribution out.

**Scope:** a commit's scope is the resolved unit of work, not "one fix" by default — decide the scope BEFORE fixing, in this order (first match wins): **(1)** user states or implies a single commit → everything for that request in one commit, overriding every rule below (never the gates); **(2)** ad hoc "fix X and anything else you find" → one commit for the whole request; **(3)** multi-file bug fixes → one commit per group of files actually coupled by dependency/root cause, split when files are independent; **(4)** findings-based work (audits, reviews, numbered fix-lists) → one commit per finding by default, batched only when genuinely inseparable; **(5)** feature work → one commit for the entire feature plus directly-related bugs, never split per part. Never commit a half-finished or inconsistent state. Unrelated bugs found mid-feature go to `TODO.AI.md`, except app-breaking bugs, which must be fixed immediately.

**Findings-based work:** before writing `COMMIT_MESS`, re-list every finding by its original number and confirm with a grep or diff that its fix is present in the working tree. A finding without a matching diff hunk is not fixed: do not list it as done, and either resolve it or say plainly that it is deferred.

**Host execution (NEVER):** the project's own binary or app never runs on the host machine, not even for `--help`, `--version` or any other flag, and neither do its build and test toolchains. Everything runs in a container or a VM: builds and tests in the toolchain image, a desktop binary in a container with a virtual display (for example Xvfb) or in an Incus VM, an Android app in the emulator. The only commands run on the host are orchestration (`make`, `docker`, `incus`, `git`). A person installing the finished product on their own machine is the product's own install path, never AI or development work.

**Host files are never written, replaced or deleted (NON-NEGOTIABLE).** No AI action, script, test or build step creates, overwrites, moves or deletes a file under a system path: `/usr`, `/bin`, `/sbin`, `/lib`, `/lib64`, `/etc`, `/var`, `/opt` or `/boot` (on current systems `/bin`, `/sbin` and `/lib` are symlinks into `/usr`, so a write to `/bin/x` replaces `/usr/bin/x`). Outside the project directory and the project temp tree (`${TMPDIR:-$HOME/.local/tmp}/{project_org}/{internal_name}/`) nothing is written unless the task names that path; the product's own install on a person's machine is its install path, never AI or development work. A test that needs a fake command (`uname`, `curl`, `git`, a mock server) writes it ONLY into a directory it created with `mktemp -d` under the project temp tree, puts that directory first on `PATH` for the child process alone, and removes it on exit. Every such script starts with `set -u` and checks the directory before its first write: it is non-empty, it is an existing directory, and its resolved path (`realpath`) lies under the project temp tree, never `/`, `/usr`, `/bin` or `/etc`; a failed check aborts before any write. A system file reported as modified (`rpm -V`, `dpkg -V`) is reported to the user at once and never repaired silently.

**Definition of done:** a unit of work is done only when it is committed and pushed, never when files are merely edited. In a project directory with no Git metadata (no `.git`), nothing can be committed or pushed: the work is done when the same review, gates and `TODO.AI.md` update pass, and the report says nothing was committed because the directory is not a Git checkout. No git command, `git init` included, is run there. The main instance (an instance started as an agent included) reviews the full diff, runs all project-defined local test and lint/quality gates for every unit of work before any commit, regardless of task type or files changed (CI filters and `[skip ci]` only affect provider workflows and never waive local gates), makes `TODO.AI.md` true, writes and re-reads `COMMIT_MESS`, runs `gitcommit` after the branch gate passes, and checks that the push succeeded and, if CI ran, that it is green (a filtered or skipped workflow never replaces the local gates). A subagent's report is a hand-back: the main instance runs these steps right after it, without waiting for the user. It stops earlier ONLY for a failed branch gate, a gate or hook it cannot fix (reported with the check, its output and what was tried; a hook block is never bypassed automatically), a decision only the user can make (one specific question), an explicit wait or approval rule, or a destructive action needing confirmation, and it names the reason. It never ends at "edits finished" or with a message telling the user to commit.

A project built from this template is incomplete until every applicable requirement in this AI.md is implemented, every specified test and validation gate passes, and every applicable final checklist item is complete. A failed test or gate blocks commit. Never delete, skip, weaken, or bypass a test or gate just to make it pass; fix the implementation or a demonstrated defect in the test/spec while preserving the intended coverage. Commit only after all required checks and checklist items pass.

**Who commits:** only the main session runs `gitcommit` or writes `COMMIT_MESS`. Agents and subagents never commit or push, never write `COMMIT_MESS`, and never run `make`, tests, lint or any gate — they edit their scoped files and report back; the main session reviews the full diff, runs the gates once and commits.

**Push behavior:** push is immediate and irreversible, and `gitcommit` creates the remote repository when it does not exist yet. To skip pushing, `touch .no_push` (confirm with the user first). If the push fails offline, run `gitcommit --dir {dir} push` later — do not recreate `COMMIT_MESS`.

**Hook blocks and overrides:** a hook that blocks a commit (test/lint gate, doc-sync, `COMMIT_MESS` coverage) is reported to the user and never bypassed automatically. The `TEST_LINT_GATE_OVERRIDE=1` and `DOC_SYNC_GATE_OVERRIDE=1` prefixes exist only for a user who explicitly directs the bypass after confirming the underlying check passed.

**`TODO.AI.md` completion:** a committed TODO file must be true at the moment of the commit. (1) Implement the task; (2) delete its item from `TODO.AI.md` in that same change, before `COMMIT_MESS` is written, so the commit never leaves finished work listed; (3) run `gitcommit`, and if it fails put the item back and fix the cause (an item never disappears while its work is uncommitted or failing); (4) a partly done item is rewritten to the remaining work, never left unchanged; (5) before every commit re-read `TODO.AI.md`, `TODO.md` and `PLAN.AI.md` and confirm nothing this commit completes is still open and nothing is listed done that is not implemented; (6) the commit that deletes the LAST item is titled for the work it completes like any other commit, never `all todo items have been completed` or any other status line; the title is `{emoji} {Verb} {specific subject} {emoji}` (at most 64 characters) that a reader of `git log --oneline` understands without the TODO file, and each body bullet is a specific `- path: change` line, never `Task 1 completed`. The human-owned `TODO.md` is never emptied or truncated by AI — only individual items are marked done in place.

---

# PART 2: RUST APPLICATION MODEL

## Product Model

This specification targets a **single-binary, fully self-contained Rust application** that may expose:
- a native GUI
- a terminal UI (TUI)
- a plain CLI
- an **RFC protocol server (daemon)** — conditional; only when IDEA.md declares it (PART 14)
- a **local client/server (IPC) split** — conditional; only when IDEA.md declares it (see "Local Client/Server (IPC) Mode" below)

The application may make outbound network calls to consume remote services it depends on (APIs, databases, object stores, update endpoints, etc.).

**Network listening sockets (TCP/UDP) are allowed only in daemon mode** — a project that accepts inbound network connections MUST satisfy PART 14; otherwise the application opens no network listening sockets. Unix domain sockets and named pipes are local IPC, not network listening — they are governed by "Local Client/Server (IPC) Mode" below, not by PART 14.

**Distribution model:** one default statically linked binary per supported target; a declared GUI is built into it (PART 5 → "Built-in GUI"). Everything the default artifact needs at runtime — UI assets, fonts, icons, default config, schemas, templates, locales — is embedded inside that binary. See PART 0 → "Single Static Binary" and "Self-Contained Assets."

## Instance Models

Every application is one of the models below. IDEA.md `## Business logic` states which; when it says nothing, each launch is an independent process.

| Model | Example apps | A second launch |
|-------|--------------|-----------------|
| **Single instance** | media player, mail client, password manager, chat client, sync or tray utility | hands its files, URLs or an "activate" request to the running one and exits `0` |
| **Many independent instances** (default) | terminal emulator, text editor, calculator, image viewer | runs as a process of its own |
| **Many instances, one server each** | terminal multiplexer (named servers), browser (one per profile: many windows each, profiles side by side) | joins the named server or profile, and starts it when it is not running |

- **Single instance:** the first process of a user listens on `$XDG_RUNTIME_DIR/{project_name}/{project_name}.sock` (the socket placement, permission and peer-check rules of "Local Client/Server (IPC) Mode" below; a per-user named pipe on Windows). A later launch that connects sends its request and exits; a socket nothing answers is stale, so it is removed and the new process takes over. This alone is not a client/server split. `--help`, `--version` and shell completions never look for a running instance.
- **Many independent instances:** nothing limits the count. The instances share the config and state directories, so every write there is atomic (temp file + rename) and a read-modify-write holds a file lock.
- **Many instances, one server each:** this is "Local Client/Server (IPC) Mode" below, with its main socket and named servers. State that belongs to one server or profile lives in its own directory.

**What makes a launch "the same" one:** each application has an instance key, stated in IDEA.md when it differs from the default of its model. A launch whose key matches a running instance joins or activates it; a different key starts a new instance.

| Key | Used by | Example |
|-----|---------|---------|
| nothing | many independent instances | two calculator windows |
| the user | single instance | a second mail client launch raises the first |
| a profile or server name | one server each | a browser profile, a named multiplexer server |
| the working directory or served root | tools bound to a directory | an HTTP file server |
| the opened file | document editors that allow one window per file | opening the same file again focuses it |

- A program that serves HTTP or another network protocol may run many times, each instance on its own port, but NEVER twice for the same working directory or served root: the second launch reports the running instance's address (or joins it) and exits `0`.
- `--help`, `--version`, shell completions and commands that only print never join or start an instance.

## Local Client/Server (IPC) Mode

Some applications split into a thin client and a long-lived local server the way tmux, `nvim --listen`, and atuin's daemon do. This is allowed for any surface when IDEA.md `## Business logic` declares the client/server architecture — it does NOT trigger PART 14, which governs network protocol daemons only.

**Socket placement & permissions:**
- All sockets live in `$XDG_RUNTIME_DIR/{project_name}/` (fallback: the per-user state dir, PART 4 → "Path Rule"); directory mode `0700`, sockets `0600` — never world-accessible, never in shared `/tmp` paths
- Private wire protocols are allowed on IPC sockets — PART 14's "never invent wire protocols" rule applies to network sockets only
- No TCP listener by default, not even loopback — a TCP listener changes the trust boundary and requires its own explicit IDEA.md declaration

**Main socket + named servers:**
- The first server started is the **main server** and owns the **main socket**: `$XDG_RUNTIME_DIR/{project_name}/{project_name}.sock`
- The user may start additional **named servers**; each gets its own socket: `$XDG_RUNTIME_DIR/{project_name}/{server_name}.sock` (server names validated against `[a-z0-9._-]+`; no path separators, never colliding with the main socket name)
- **The main server is aware of all servers** — it keeps a registry of every named server; named servers announce themselves to the main socket on startup and deregister on clean shutdown
- Clients enumerate all running servers through the main socket (e.g. a `{project_name} servers` / `list-servers` command)
- **Registry self-heal:** on main-server start and on every listing, the registry reconciles against a scan of the socket directory — each socket is connect-tested, and dead/stale entries are dropped from the registry and their socket files unlinked
- A missing main server never blocks a named server from starting — the named server retries registration in the background and is picked up by the main server's next reconcile scan

**Advanced capabilities (optional — each one used only when IDEA.md `## Business logic` declares it):**
- **Session state awareness** — the server may track live per-session/per-client state: working directory, foreground command, environment snapshot, window/pane layout, whatever the product needs; clients query it over the IPC socket
- **Save/restore** — full server state (sessions, layout, per-session working directory, running-command metadata) serializes to the per-user state dir (PART 4 → "Path Rule") as `0600` files, written atomically (temp file + rename); an explicit `save` / `restore` command pair
- **Continuous persistence (continuum-style)** — periodic autosave on a configurable interval plus save on clean shutdown, and restore-on-start reattaches the previous state; autosave runs in the background and never blocks the serving path
- **Restore never re-executes commands by default** — a default restore recreates sessions, layout, and working directories only; re-launching previously running programs happens only when the user has explicitly enabled it (per program or per profile), mirroring tmux-resurrect's opt-in model
- **Privacy:** tracked state (working directories, command lines, environment) is sensitive data — stored only in per-user `0600` files, never logged at default verbosity, never transmitted off-machine, and excluded from any diagnostics output unless the user explicitly opts in

**Trust boundary:** the IPC surface trusts same-UID local processes only — access control is the `0700`/`0600` filesystem permissions above; peer-credential checks (`SO_PEERCRED` on Linux, `getpeereid` on BSD/macOS) are the defense-in-depth verification. IDEA.md's **Trust boundaries & abuse cases** block MUST name this boundary (abuse case: another local user or process attempting to reach a socket → refused by permissions and peer check).

## Architectural Rule

Use **one shared core application layer** and thin presentation adapters:

```text
src/
├── main.rs                 # auto-detects GUI/TUI/CLI mode unless explicitly overridden
├── assets.rs               # compile-time asset embedding (rust-embed / include_bytes!)
├── app/                    # shared domain/application logic
├── config/                 # configuration loading + defaults
├── platform/               # OS/platform integration
├── ui/
│   ├── gui/                # optional native GUI
│   ├── tui/                # optional terminal UI
│   └── cli/                # optional plain CLI commands/output
├── state/                  # app state and persistence adapters
├── vendor/                 # OPTIONAL: vendored or patched crates ([patch.crates-io] path), never a root vendor/
└── support/                # logging, errors, utilities
```

(See PART 5 → "Project Layout" for the full repository tree, including `docker/`, `assets/`, `packaging/`, `Makefile`, `scripts/`, `xtask/`, etc.)

**Rules:**
- Core behavior MUST live in shared modules, not be duplicated across GUI/TUI/CLI
- UI layers are adapters over the same business rules
- Optional `src/bin/*.rs` utilities are allowed only for real auxiliary tools, not as a substitute for clean architecture

## Binary Model

| Binary | Status | Purpose |
|--------|--------|---------|
| `{project_name}` | REQUIRED | Default primary application binary — single statically linked artifact |
| `{project_name}-agent` | OPTIONAL | Separate agent process, built and shipped only when IDEA.md declares it |
| `src/bin/*` helpers | DISCOURAGED | Permitted only when IDEA.md justifies a real auxiliary tool; each helper is itself a single static binary |

**Binary naming rules:**

Distribution artifact names follow the schema:

```
{project_name}-{platform}-{arch}{.ext}
```

| Token | Allowed values |
|-------|----------------|
| `{platform}` | `linux`, `windows`, `darwin`, `freebsd`, `netbsd`, `openbsd` (lowercase, normalized OS name — never the full Rust target triple; macOS is always `darwin`, never `macos`) |
| `{arch}` | `amd64`, `arm64`, `armv7`, `i686`, `riscv64`, … (normalized architecture name — `x86_64` maps to `amd64`, `aarch64` maps to `arm64`; other arches keep the triple's arch token) |
| `{.ext}` | `.exe` on Windows; empty everywhere else |

**Normalization rules:**
- Strip the `-musl` libc suffix from the artifact name. `x86_64-unknown-linux-musl` → `linux-amd64`, NOT `linux-amd64-musl`. Static linkage is the project default (PART 0 → "Single Static Binary"), so calling it out in the filename is redundant.
- Strip the vendor token (`unknown`, `pc`, `apple`) from the artifact name.
- Strip the ABI token (`gnu`, `msvc`, `eabihf`, …) from the artifact name unless multiple ABIs of the same `{platform}-{arch}` ship in the same release; in that rare case append `-{abi}` after `{arch}`.
- `apple-darwin` maps to `darwin`. `pc-windows-gnu` / `pc-windows-gnullvm` maps to `windows`. `unknown-linux-musl` maps to `linux`. `x86_64` maps to `amd64`; `aarch64` maps to `arm64` — artifact names use Go-style OS/arch terms so Go and Rust releases are named identically.

**Worked examples:**

| Rust target triple | Artifact name |
|--------------------|---------------|
| `x86_64-unknown-linux-musl` | `{project_name}-linux-amd64` |
| `aarch64-unknown-linux-musl` | `{project_name}-linux-arm64` |
| `armv7-unknown-linux-musleabihf` | `{project_name}-linux-armv7` |
| `x86_64-pc-windows-gnu` | `{project_name}-windows-amd64.exe` |
| `aarch64-pc-windows-gnullvm` | `{project_name}-windows-arm64.exe` |
| `x86_64-apple-darwin` | `{project_name}-darwin-amd64` |
| `aarch64-apple-darwin` | `{project_name}-darwin-arm64` |
| `x86_64-unknown-freebsd` | `{project_name}-freebsd-amd64` |

**Other rules:**
- Local (in-tree) primary binary name: `{project_name}` (no platform/arch suffix during local development inside the Docker image)
- If optional helper binaries exist, use `{project_name}-{tool}` for the in-tree name and `{project_name}-{tool}-{platform}-{arch}{.ext}` for distribution
- When IDEA.md declares a separate agent, its in-tree and distribution names are `{project_name}-agent` and `{project_name}-agent-{platform}-{arch}{.ext}`; it is not a separate CLI binary, and its runtime name in help/version output follows the actual executable name if renamed
- Checksums are published as two aggregate files per release — `sha256.txt` and `sha512.txt` — covering every other published asset in standard `sha256sum`/`sha512sum` format (`{hash}  {filename}` per line); neither manifest includes itself or the other manifest, and both use the same pre-captured asset list after all other assets are staged; never per-artifact sidecar files

**Single-binary rule:** the default user experience is "download one file, run it." The primary binary MUST be self-sufficient (PART 0 → "Self-Contained Assets"). Helper binaries are not a substitute for putting features into the primary binary; if a feature can live behind a CLI subcommand of the primary binary, it MUST.

## GUI/TUI/CLI Capability Rule

- When IDEA.md declares GUI, the application provides all three GUI, TUI and CLI surfaces through the same application program; that one program includes all three surfaces
- Without GUI, IDEA.md declares which of TUI and CLI the primary application binary provides
- If GUI exists, it is the preferred interactive experience on capable local desktops
- If TUI exists, it is the preferred interactive fallback for capable terminals
- CLI is the universal fallback and the default for automation/non-interactive use; it is a surface of `{project_name}`, never a `{project_name}-cli` artifact
- IDEA.md MUST declare which surfaces are actually in scope

## Submit Actions (GUI / TUI)

**Every control that submits (a button, menu item or key binding that saves, sends, signs in or starts work) runs once and shows it is working.**

- From the first activation until the work finishes, the control is disabled and a repeat click, key press or Enter does nothing; the handler also ignores a repeat while the first is in flight, so a double activation never runs the action twice
- While working, the control shows it: a spinner or progress indicator, or its label switching to the loading text (Saving..., Sending...), with the width unchanged; long work also reports progress in the status area
- After success the result is shown; after an error the control is enabled again for a retry and the error says what failed
- In the TUI the same rule applies to the focused action: it shows a busy marker and ignores repeat key presses until the work finishes

## UI/UX When a Detail Is Not Defined

**This specification defines the application's UI rules; no project spells out every screen. When a UI detail is not defined, do not ask and do not invent a new style: find the closest thing this specification already defines, follow it as the example, and stay consistent with the application's own existing screens.** Asking covers behavior and data (what a feature does, what it shows, who may use it); how a screen looks and behaves is decided from this table.

| When you need… | Model it on |
|---|---|
| Which surface (GUI, TUI or CLI) | "GUI/TUI/CLI Capability Rule" |
| A button or action that does work | "Submit Actions (GUI / TUI)" |
| Text output, numbers, dates, sizes | "Output Rules", "Human-Readable Values (User-Facing Output)", "NO_COLOR Support" |
| Colors and theming | "Theme System (GUI / TUI / CLI)", "Color Palette (TUI/CLI)" |
| A visual element or widget | "Reuse Before Creating" |

**When nothing similar exists,** decide in this order: (1) the project's own existing screens and components, (2) the closest pattern in the table above, (3) the platform's interface guidelines (the GNOME Human Interface Guidelines on Linux, Apple's Human Interface Guidelines on macOS, Microsoft's Windows app design guidance on Windows) and, for the TUI, the conventions of well-made terminal tools, (4) the user's main task first and most prominent, content before chrome, no decorative block, (5) every state handled (loading, empty, error, success). Accessibility (keyboard operation, readable contrast, the CLI as the screen-reader path), NO_COLOR and the theme tokens are never traded away.

**Ask only product questions** (what a feature does, which data it shows, who may use it). Never ask about spacing, placement, wording style or which component to use: decide, and turn a new pattern that will repeat into a reusable component.

---

# PART 3: RUNTIME MODE SELECTION

## Selection Priority

**Automatic runtime selection priority is:**
1. **GUI**
2. **TUI**
3. **CLI**

**Override priority is:**
1. explicit CLI flag / subcommand (`--ui gui|tui|cli`, `gui`, `tui`, `cli`, etc.)
2. config file value
3. environment override
4. automatic detection using the priority above

## Smart Detect Rules

### GUI

Choose GUI when **all** are true:
- GUI support is compiled and enabled for the project
- the process is **not** running in SSH/MOSH/remote-shell style contexts
- a desktop/session display stack is available
- the invocation is interactive enough for windowed UX
- `TERM` is not `dumb`: a dumb terminal gets no automatic GUI (an explicit GUI request still forces it)

**Treat these as remote-shell / non-local GUI blockers:**
- `SSH_CONNECTION`, `SSH_CLIENT`, `SSH_TTY`
- `MOSH_IP`, `MOSH_KEY`
- explicit headless environment from config or flag

**Treat these as positive GUI/display signals (platform-appropriate):**
- `WAYLAND_DISPLAY` — Wayland session (MUST be supported by the app on Linux; a BSD GUI is not supported yet)
- `DISPLAY` — X11 / XWayland session (MUST be supported by the app on Linux; a BSD GUI is not supported yet)
- a local Windows desktop session
- a local macOS Aqua/session launch

**Backend selection on Linux when both signals are present:**
- Prefer Wayland when `WAYLAND_DISPLAY` is set; if connecting to that Wayland socket fails at runtime, fall back to X11 instead of erroring out
- Fall back to X11 (`DISPLAY`) when `WAYLAND_DISPLAY` is unset
- Both backends MUST be exercised in tests (PART 0 → "X11 AND Wayland Are Both Required")

### TUI

Choose TUI when GUI is not selected and **all** are true:
- TUI support is implemented
- stdin and stdout are TTYs
- `TERM` is not `dumb`
- output is interactive (not piped for machine consumption)
- the environment is not clearly no-format/no-interaction

**Avoid TUI when any of these are true:**
- `TERM=dumb`
- stdout or stdin is not a TTY
- `CI=true` or similar automation context
- a non-empty `NO_COLOR` or another plain-output requirement **when the TUI depends on color/alternate-screen/cursor control**
- explicit `--plain`, `--json`, `--quiet`, or script-oriented modes

### CLI

Choose CLI when:
- GUI and TUI are unavailable or inappropriate
- the app is running non-interactively
- output is piped/redirected
- machine-readable output is requested
- automation or plain-text mode is requested

CLI is the **required** fallback and the default for non-interactive work.

## Reference Detection Logic

```rust
pub enum UiMode {
    Gui,
    Tui,
    Cli,
}

pub fn detect_ui_mode(env: &Env, caps: &Capabilities) -> UiMode {
    if let Some(forced) = env.forced_ui_mode() {
        return forced;
    }

    let remote_shell = env.has_any(&[
        "SSH_CONNECTION",
        "SSH_CLIENT",
        "SSH_TTY",
        "MOSH_IP",
        "MOSH_KEY",
    ]);

    let display_available = env.has("WAYLAND_DISPLAY")
        || env.has("DISPLAY")
        || caps.local_windows_session
        || caps.local_macos_session;

    if caps.gui_supported && !env.is("TERM", "dumb") && !remote_shell && display_available && caps.interactive_launch {
        return UiMode::Gui;
    }

    let plain_or_noninteractive = !caps.stdin_tty
        || !caps.stdout_tty
        || env.is("TERM", "dumb")
        || env.truthy("CI")
        || (env.non_empty("NO_COLOR") && caps.tui_requires_formatting)
        || caps.machine_output_requested;

    if caps.tui_supported && !plain_or_noninteractive {
        return UiMode::Tui;
    }

    UiMode::Cli
}
```

## Behavior Rules by Mode

| Mode | Primary UX | Good For | Avoid |
|------|------------|----------|-------|
| GUI | native windows/dialogs/desktop integration | local desktop use | headless/SSH automation |
| TUI | structured terminal app | interactive terminal workflows | `TERM=dumb`, plain-output contexts |
| CLI | plain commands/text/json | automation, scripts, CI, pipes | none |

## Shell Completions (Built-in)

**Every binary with a CLI surface MUST support shell completions, built into the binary with no separate files.** A project whose IDEA.md declares no CLI surface (GUI only) is exempt. The flag is handled before runtime mode selection: it never opens a window or a terminal UI, prints to stdout and exits `0`.

| Flag | Description |
|------|-------------|
| `--shell completions [SHELL]` | Print the completion script to stdout |
| `--shell init [SHELL]` | Print the eval-ready command for the shell's rc file |

`[SHELL]` is optional: both commands auto-detect it from the `$SHELL` path (`/bin/bash` gives `bash`).

| Shell | Completion | Init |
|-------|------------|------|
| `bash`, `zsh` | Full | `source <(...)` |
| `fish` | Full | `... \| source` |
| `powershell`, `pwsh` | Full | `Invoke-Expression` |
| `sh`, `dash`, `ksh` | None (usage error, exit 2) | Safe no-op: prints one comment line, so `eval` does nothing |

**Completion behavior (every generated script MUST):**
- **Any position, any order.** Completion works at any cursor position and for command and flags in any order: `{project_name} {command} {flag} <tab>` and `{project_name} {flag} <tab> {command}` complete alike. The script reads the whole line typed so far, never only the previous word.
- **Flag values.** After a flag that takes a value, `<tab>` offers that flag's values: `--shell` offers `completions` and `init`, `--ui` offers `gui`, `tui` and `cli`, `--format` offers `table`, `json` and `plain`, `--color` offers `auto` and the on/off forms. A flag whose value is a path offers files or directories.
- **Scoped to the command.** Once a command or subcommand is on the line, `<tab>` offers its own flags and values; the global flags stay available at every position.
- **No repeats.** A flag already on the line is not offered again, unless the flag is repeatable.
- **Dynamic values come from the binary.** Values that depend on state are asked of the binary at completion time and are never hardcoded in the script.
- **One definition.** The commands, flags and values the scripts offer are generated from the same definitions as `--help`, so help and completion cannot drift.
- **Same behavior in every supported shell** (`bash`, `zsh`, `fish`, `powershell`, `pwsh`). A test per supported shell drives both orders above and fails when a command, flag or value is missing from the offer.

```bash
# Install for the current shell (auto-detect), or name the shell
eval "$({project_name} --shell init)"
{project_name} --shell completions bash > ~/.local/share/bash-completion/completions/{project_name}
```

---

# PART 4: PRIVILEGE ESCALATION & SYSTEM INTEGRATION

## Core Rule

Privilege escalation support is allowed, but it is **optional** and must be used **only when the user explicitly requests it**.

## NEVER Do

- Never auto-run `sudo`, `pkexec`, UAC elevation, or similar escalation just because a path is protected
- Never silently switch from user-scope install to system-scope install
- Never require elevation for normal app launch, per-user config, or per-user updates
- Never block core app usage behind root/admin requirements unless IDEA.md explicitly defines a genuinely privileged tool

## Allowed Uses (Explicit Request Only)

- system-wide install into protected directories
- system-wide uninstall or cleanup
- privileged file associations / shell integration / desktop registration when explicitly requested
- service registration only if the project truly implements a background service and IDEA.md says so

## Default Scope Rule

Default to **user scope**:
- user config
- user data
- user cache
- per-user desktop integration
- user-local updates/installations

## Path Rule

Prefer platform-standard user directories:

**On-disk paths use the stable pair `{internal_org}` and `{internal_name}` only — never the mutable `{project_org}` / `{project_name}`. This is the rule that protects user data across project/org renames.**

| Purpose | Linux / BSD | macOS | Windows |
|---------|-------------|-------|---------|
| Config | `~/.config/{internal_org}/{internal_name}/` | `~/Library/Application Support/{internal_org}/{internal_name}/config/` | `%AppData%\\{internal_org}\\{internal_name}\\config\\` |
| Data | `~/.local/share/{internal_org}/{internal_name}/` | `~/Library/Application Support/{internal_org}/{internal_name}/data/` | `%LocalAppData%\\{internal_org}\\{internal_name}\\data\\` |
| Cache | `~/.cache/{internal_org}/{internal_name}/` | `~/Library/Caches/{internal_org}/{internal_name}/` | `%LocalAppData%\\{internal_org}\\{internal_name}\\cache\\` |
| Logs | `~/.local/state/{internal_org}/{internal_name}/logs/` | `~/Library/Logs/{internal_org}/{internal_name}/` | `%LocalAppData%\\{internal_org}\\{internal_name}\\logs\\` |

**Creating and checking these paths:** "Path Checks" below.

**Local database:** an application that keeps a database uses SQLite, with every database file in `{data_dir}/db/` (the Data directory above, plus `db/`; directory `0700`, files `0600`). It needs no database server.

**Rule:** Both `{internal_name}` and `{internal_org}` anchor on-disk identifiers and stable OS-registered names (Bundle IDs, package IDs, dbus names, keychain entries, updater channels). A rename of `{project_name}` or `{project_org}` MUST NOT silently move user data or change those identifiers.

### Path Checks

**Check the type, not just the name. This is the one place for the rules about what a path must be before it is used; other rules point here.**

| Expected | Test |
|----------|------|
| Directory, or a link to one | `test -d` |
| Regular file, or a link to one | `test -f` |
| Program to run | `test -f` and `test -x` |
| Socket, named pipe | `test -S`, `test -p` |
| Anything | `test -e` |
| Nothing | `! -e` and `! -L`: a broken link fails `-e` but still occupies the name |

In code: `std::fs::metadata` with `is_dir()`, `is_file()` or `file_type()`, which follow links; for "nothing", `std::fs::symlink_metadata` returning `NotFound`.

- **Missing:** a directory or file that may be created is created, with its parent directories; anything required that cannot be created is an error naming the path
- **Wrong type:** an error that names the path, what was expected and what was found. It is never deleted, renamed or replaced to make it fit, with the one exception of "A file where a directory belongs"
- **Not expected:** where nothing should be there, something there is an error or is left alone, never overwritten
- **A check that fails for another reason** (permission denied, I/O error) is an error, not "missing"
- **Links** count as what they point to, except where another rule of this document says a link is not followed or not accepted; a link is never replaced by a real file or directory
- **Where another user or process could swap the path,** check what was actually opened (the handle), not only the name
- **The app's own directories** (config, data, cache, log): anything missing below them is created by whatever needs it; the app never fails merely because one is missing, and being unable to create one on a writable filesystem is a bug in the app

**A file where a directory belongs.** It is deleted and the directory created, and only when every one of these is true:

- the path is, or is inside, the app's own directory tree (`.../{internal_org}/{internal_name}` and everything below it, or `/config/{internal_name}` and `/data/{internal_name}` in a container). Where it is does the deciding, not how it was named: a flag, variable or setting that points elsewhere never makes a file there deletable
- what is there is a regular file: not a link, not a socket, pipe or device
- the deletion is logged as a warning naming the path

In doubt, do not delete: report the wrong type. The reverse never applies: a directory where a file is expected is never deleted.

| Found where a directory is expected | Action |
|-------------------------------------|--------|
| `{config_dir}` at its default, `.../{internal_org}/{internal_name}`, is a regular file | Delete it, create the directory, log it |
| `{config_dir}` set to `/etc/aliases`, or to any path outside that tree, and a file is there | **Do not delete.** Error naming the path |
| A link, at the app's own path, that points to a file | **Do not delete.** The link was made on purpose: error |

---

# PART 5: RUST TOOLCHAIN, BUILD, AND PACKAGING

## Toolchain Rules

| Rule | Description |
|------|-------------|
| Rust edition | Use the current stable Rust edition declared in `Cargo.toml` |
| Toolchain channel | Stable by default; toolchain version pinned in `rust-toolchain.toml` |
| Targets | Static targets pre-installed in the Docker image: `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`, Windows GNU targets (`x86_64-pc-windows-gnu`, `aarch64-pc-windows-gnullvm`) with `+crt-static` — the image ships no MSVC toolchain, so `*-pc-windows-msvc` is NOT buildable — Apple Silicon + x86_64 macOS. `x86_64-unknown-freebsd` is pre-installed. An additional BSD target is in scope only when the pinned toolchain publishes its `rust-std` component or the project defines and tests a `build-std` or native-guest build procedure. Verify support against the pinned toolchain's official manifest; `rustup target add` alone does not make an unpublished target buildable. Include each supported BSD target in the build and CI matrices (PART 0 → "Single Static Binary") |
| Formatting | `rustfmt` is required; default `max_width = 100` — do not override without a `rustfmt.toml` |
| Linting | `clippy` is required |
| Testing | `cargo test` is required |
| Docs | `cargo doc --no-deps` is required for public APIs/libraries inside the app workspace |
| Source language | Rust only (PART 0 → "Rust-Only Application") |

## Pure-Rust Library Stack

This is the recommended starting point for satisfying common application needs with crates that do **not** drag in `*-sys` C dependencies. Pure-Rust crates are what make a single static binary that works on Windows, macOS, Linux, and BSD achievable; every C-linked crate becomes a portability tax across that target matrix.

**Rule:** when a capability below is needed, prefer the pure-Rust option. Only deviate when (a) the pure-Rust option is not viable for the project's actual requirements, AND (b) the deviation is documented per the Rust-Only Application rule (PART 0 → "Rust-Only Application"). Note: PART 0 pre-grants the vendored-C exception for `aws-lc-rs` only — it requires LICENSE.md attribution but no per-project IDEA.md write-up. All other deviations (e.g., `rusqlite + bundled`, `zstd` / `zstd-safe`) require both an IDEA.md exception and LICENSE.md attribution.

| Capability | Preferred (pure Rust) | Avoid (drags in C) |
|------------|-----------------------|--------------------|
| TLS | `rustls` | `openssl`, `native-tls` (when it picks OpenSSL) |
| HTTP client | `reqwest` 0.12 with `rustls-tls-webpki-roots-no-provider` (no `default-features`; the app installs the `aws-lc-rs` provider once at start; the Mozilla roots are embedded and no system trust store is read; reqwest 0.13 is not used because it verifies through the platform verifier, which reads the system trust store), or `ureq` 3 or newer with default features disabled and `rustls-no-provider` enabled; configure its `Agent` with the app's `aws-lc-rs` provider and embedded Mozilla roots (`ureq`'s default `rustls` feature enables `ring`) | anything pulling `openssl-sys` |
| Crypto | `RustCrypto/*` (`sha2`, `aes-gcm`, `ed25519-dalek`, …); `aws-lc-rs` is acceptable (asm + C, statically linked, widely audited); `ring` remains supported but has no ML-KEM and is not used | system OpenSSL via `openssl-sys` |
| Compression | `flate2` with `rust_backend` feature, `miniz_oxide`, `zune-inflate`; for zstd decode, `ruzstd` (pure Rust). For zstd encode there is no pure-Rust option today — `zstd` / `zstd-safe` (vendors C) requires an IDEA.md exception per PART 0 → "Rust-Only Application", same as `rusqlite + bundled` | `flate2` default backend with `libz-sys`, system zlib |
| Serialization | `serde` + `serde_json` / `toml` / `ron` / `postcard` / `bincode` | — |
| Async runtime | `tokio` (pure Rust), `smol`, `async-std` | — |
| CLI parsing | `clap` (no system deps), `argh`, `lexopt` | — |
| Logging / tracing | `tracing` + `tracing-subscriber`, `log` + `env_logger` | — |
| Error handling | `thiserror`, `anyhow`, `eyre` | — |
| Date / time | `jiff`, `time` | `chrono` (unmaintained, RUSTSEC-2026-0543: `cargo audit` fails) |
| Locale / i18n | `icu4x` (pure-Rust ICU rewrite) | system ICU via `icu-sys` |
| Filesystem watching | `notify` (pure-Rust backends), `walkdir` | — |
| Config files | `figment`, `config`, `confy` | — |
| Window + input (GUI) | Linux: `x11rb` and `wayland-client` (without `client_system`), `kbvm` keymaps; macOS and Windows: `winit` through `eframe` | `glfw-sys`, `sdl2-sys`, `winit` on Linux |
| Renderer (GUI) | Linux: CPU (`egui_software_backend`); macOS and Windows: `wgpu` through `eframe` | `wgpu` on Linux, link-time `gl-sys` / `vulkan-sys` |
| GUI toolkit | `egui` | `iced`, `slint`, `gtk-rs`, `qt-*`, `fltk-rs`, `tauri` |
| Font rendering | `fontdue`, `swash`, `ttf-parser`, `cosmic-text` | `freetype-sys`, `harfbuzz-sys` |
| Image decoding | `image`, `kamadak-exif`, `zune-image` | `libjpeg-sys`, `libpng-sys` |
| TUI | `ratatui` + `crossterm` (pure Rust on Windows / Unix) | `ncurses-rs` (links system ncurses) |
| Clipboard | `arboard` (pure-Rust on Linux via `x11rb` + Wayland data-device protocol; native APIs on macOS / Windows) | `clipboard` crate variants that link `libxcb` / GTK |
| Desktop notifications | `notify-rust` on Linux / BSD (pure-Rust D-Bus) and Windows; `osascript` (`display notification`) on macOS | `libnotify-sys`; `notify-rust` on macOS (compiles Objective-C) |
| File / save / open dialogs | `rfd` configured with the pure-Rust XDG portal backend on Linux | GTK-based `rfd` backend, `tinyfiledialogs-sys` |
| Theme detection | Linux / BSD: the freedesktop settings portal (`org.freedesktop.appearance` `color-scheme`) read through `zbus` 6.9 or newer; Windows: the registry through `windows-sys`; macOS: `defaults read -g AppleInterfaceStyle` | `dark-light`, `mundy` (both pull `zbus` 5, RUSTSEC-2026-0724), system polling that links GUI C libs |
| Secrets storage | `secret-service` 6 or newer (Linux/BSD freedesktop Secret Service via D-Bus, on `zbus` 6.9 or newer), `security-framework` (Apple), `windows`/`windows-sys` (Windows) | `libsecret`, `libgnome-keyring`, `kwallet`, `keytar` |
| Local SQL | accept `rusqlite` with the `bundled` feature (statically vendors SQLite C, IDEA.md exception); evaluate `limbo` once stable for a fully Rust SQLite-compatible engine | `libsqlite3-sys` linking system SQLite |
| Networking primitives | `tokio` / `async-std` / std `net` types | — |
| Process / IPC | `interprocess` (cross-platform Unix-socket / named-pipe abstraction in pure Rust) | C-linked IPC bindings |
| UUID / hashing helpers | `uuid`, `blake3`, `xxhash-rust`, `ahash` | — |
| Display protocol (Linux) | `x11rb` (pure-Rust X11); `wayland-client` with its Rust backend | `x11-dl`, `xlib-sys`, `x11`, the `dlopen` features |

This list is not exhaustive; treat it as the starting point. When introducing a new dependency:

1. Search crates.io for the pure-Rust option first
2. Check the dependency tree (`cargo tree`) for any transitive `*-sys` crate
3. If the only viable option pulls in C, document the exception in `IDEA.md` and confirm it can be statically linked into the final binary

## Cargo Commands

**All cargo invocations execute inside the project Docker container — never on the host.** The table below shows the *logical* command; the **actual** invocation is wrapped via the `CARGO_DOCKER` macro (see "Build Metadata" in PART 6 for the full macro definition). See "Docker Rule" below.

| Logical Command | Purpose |
|-----------------|---------|
| `cargo fmt --all` | Format code |
| `cargo fmt --all --check` | Formatting verification |
| `cargo clippy -- -D warnings` | Lint enforcement |
| `cargo test --no-fail-fast` | Test suite |
| `cargo build` | Debug build |
| `cargo --config .cargo/release-paths.toml build --release --target x86_64-unknown-linux-musl` | Release build |
| `cargo doc --workspace --no-deps` | Documentation build |
| `cargo run -- [args]` | Execution (in container; with X11/Wayland forwarding if GUI) |
| `cargo install --path .` | In-container install for packaging/CLI testing |

**Examples of the actual wrapped form (using the `CARGO_DOCKER` macro from the Makefile):**

```bash
# Format check
$(CARGO_DOCKER) cargo fmt --all --check

# Lint
$(CARGO_DOCKER) cargo clippy --workspace --all-targets --all-features -- -D warnings

# Tests
$(CARGO_DOCKER) cargo test --workspace --all-features

# Release build (local output stays under the project temp root)
$(CARGO_DOCKER) \
  sh -c "mkdir -p \"$PROJECT_TMP_DIR/rust/release\" && cargo --config .cargo/release-paths.toml build --release --target x86_64-unknown-linux-musl && \
    cp target/x86_64-unknown-linux-musl/release/{project_name} \
      \"$PROJECT_TMP_DIR/rust/release/{project_name}-linux-amd64\""

# Run with display forwarding via the `gui` compose service, which mounts
# the X11 / Wayland sockets and exports DISPLAY / WAYLAND_DISPLAY (see
# "Docker Rule" → "X11 and Wayland Forwarding" for socket/env wiring).
docker compose run --rm gui cargo run -- --ui gui
```

Bare `cargo …` invocations on the host are forbidden by PART 0 → "No Host Toolchain or Binary Execution."

**Test host and static linking.** The image's host is `x86_64-unknown-linux-musl`, and a static-linked host cannot build proc-macro crates (Cargo stops with "cannot produce proc-macro for `...` as the target `x86_64-unknown-linux-musl` does not support these crate types"). `+crt-static` therefore lives only in `.cargo/release-paths.toml`, read only by the release build that names `--target`; `cargo test`, `cargo clippy` and `cargo llvm-cov` never pass that file and set no static flag in `RUSTFLAGS`, `[build] rustflags` or an unconditional `[target.*]` entry. Verified in the image: a crate using `askama` tests green with no flag, and fails with the error above under `RUSTFLAGS="-C target-feature=+crt-static"`. Procedural macros, `build.rs` scripts and their build-dependencies are HOST tools, not part of the runtime target: they build on that dynamic host, so a rule such as "every crate compiles with `--target x86_64-unknown-linux-musl`" covers only the code that ships in the binary.

## Build Rules

When IDEA.md declares a separate agent, build it as `{project_name}-agent` for each supported target with the same version and source-path metadata as the primary application. Keep it as a distinct process artifact; do not rename or split the primary CLI surface into `{project_name}-cli`.

### Local caches and outputs

Use the stable project root `${TMPDIR:-$HOME/.local/tmp}/{project_org}/{internal_name}/`; do not add a random suffix to the root. The Makefile sets `PROJECT_TMP_DIR` to this path, reuses `$PROJECT_TMP_DIR/rust/cargo` and `$PROJECT_TMP_DIR/rust/target` for Cargo state, and writes local binaries and release outputs to `$PROJECT_TMP_DIR/rust/bin/` and `$PROJECT_TMP_DIR/rust/release/`. Put disposable test data and coverage under `$PROJECT_TMP_DIR/runs/{run-id}/`, then remove that run directory when the command ends. At least weekly, prune only run directories older than 7 days after confirming no process or container uses them; at least monthly, inspect cache/output sizes. `cargo clean` removes this project's target artifacts; Cargo manages its registry cache automatically on supported versions. Never create per-run cache copies or generated output in the checkout. CI may use its ephemeral workspace for uploaded release artifacts.

**Size cap:** the Cargo target directory only grows, so `make build`, `make release` and `make test` empty it, inside the run, once it reaches `CARGO_TARGET_MAX_MB` (40 GB); the downloaded crates and toolchains stay, and `sccache` keeps its own limit. A script or ad-hoc run uses the same `CARGO_TARGET` directory, never a `target/` in the checkout or a second cache, which nothing trims.

- **Pure Rust by default** — every dependency is pure Rust unless a specific exception is documented in `IDEA.md` (`aws-lc-rs` is pre-granted) and the C code is statically linked into the final binary (PART 0 → "Rust-Only Application")
- Release builds use `cargo --config .cargo/release-paths.toml build --release` against a static target (e.g., `--target x86_64-unknown-linux-musl`) inside the Docker image
- Every release, Dockerfile, and CI artifact build MUST pass the release-only path-remapping config before `build` or `zigbuild`; it remaps absolute and relative source paths while Cargo merges matching target-specific rustflags. Debug and test builds omit this config. Do not use the `RUSTFLAGS` environment variable for release remapping because it overrides configured target flags.

Required `.cargo/release-paths.toml` (release builds only; the path remapping for every target and the static-link flags of the four statically linked targets):

```toml
[target.'cfg(all())']
rustflags = [
  "--remap-path-prefix=/app=/workspace/project",
  "--remap-path-prefix=/work=/workspace/project",
  "--remap-path-prefix=src/=/workspace/project/src",
  "--remap-path-prefix=./=/workspace/project/",
]

# Static linking: only the statically linked targets, only in release commands
[target.x86_64-unknown-linux-musl]
rustflags = ["-C", "target-feature=+crt-static"]

[target.aarch64-unknown-linux-musl]
rustflags = ["-C", "target-feature=+crt-static"]

[target.x86_64-pc-windows-gnu]
rustflags = ["-C", "target-feature=+crt-static"]

[target.aarch64-pc-windows-gnullvm]
rustflags = ["-C", "target-feature=+crt-static"]
```
- The default release artifact MUST be a single statically linked binary per target (PART 0 → "Single Static Binary"); a declared GUI is built into it ("Built-in GUI")
- Keep the static-link rustflags in `.cargo/release-paths.toml`, which only release commands load, and name `--target` on every one of them; never put `+crt-static` in `.cargo/config.toml`, `[build] rustflags` or `RUSTFLAGS`, because a command without `--target` (`cargo test`, `cargo clippy`, a coverage run) would apply it to proc-macros and build scripts on the musl image host, which cannot build them statically. Do not set `RUSTFLAGS` because it overrides configured rustflags. The image has no MSVC toolchain, so `*-pc-windows-msvc` is not an option; use musl targets for Linux; for BSDs, use the platform's native target triple and statically link where the platform allows
- All runtime assets are embedded at compile time; the repo's `assets/` directory is build-time input only (PART 0 → "Self-Contained Assets")
- A static-binary self-check runs as part of CI for every default artifact (`ldd` on Linux musl artifacts must show "not a dynamic executable" or only kernel-vDSO; `llvm23-otool -L` on macOS must show only Apple-provided frameworks; `llvm23-objdump -p` on Windows GNU/static-CRT builds must show only Windows OS system DLLs). On Windows and macOS the check permits the OS graphics libraries a declared GUI uses.
- If a workspace is used, keep one top-level `Cargo.toml` as the build entry point
- Recommended release profile in `Cargo.toml`:

```toml
[profile.release]
opt-level     = "z"
lto           = true
codegen-units = 1
strip         = true
panic         = "abort"
```

**Release command pattern:** load `.cargo/release-paths.toml` with Cargo `--config` before `build` or `zigbuild`, and name the target with `--target`. That one release-only file holds both the path remapping and the static-link flags, so a command that does not load it (`cargo test`, `cargo clippy`, `cargo llvm-cov`, a debug build) gets neither. `+crt-static` is NEVER set in `.cargo/config.toml`, `[build] rustflags` or `RUSTFLAGS`: on the musl toolchain host a `[target.x86_64-unknown-linux-musl]` entry there would also reach every command that runs without `--target` ("Test host and static linking"), and a release command always names `--target` for the same reason. Cargo joins the remapping with the target's static flag. Do not use the `RUSTFLAGS` environment variable for remapping because it overrides configured target flags.

```bash
cargo --config .cargo/release-paths.toml build --release --target x86_64-unknown-linux-musl
```

Use the same `--config` argument with `zigbuild` for cross-target release builds. Debug and test builds omit it.

## Build Metadata

Build metadata (version, commit ID, build epoch, official site) is embedded at compile time by `build.rs`, which maps the `VERSION`, `COMMIT_ID` and `BUILD_EPOCH` build-environment variables (plus `site.txt`) to the `APP_*` constants `option_env!()` reads. The build date is never embedded — `build_date()` derives it from the embedded epoch at runtime (see PART 6 → "Build Metadata" for the full `build.rs` pattern and runtime constants).

**Full release build command (logical form — run inside the Docker container, not on the host):**
```bash
# BUILD_EPOCH is the single captured time source - captured once per build
BUILD_EPOCH="$(date -u +%s)"

# VERSION comes from the version rule (CI release = pushed tag with a leading v or V stripped; local = Makefile)
VERSION="${VERSION}" \
COMMIT_ID="$(git rev-parse --short=7 HEAD)" \
BUILD_EPOCH="${BUILD_EPOCH}" \
CARGO_TARGET_DIR="$PROJECT_TMP_DIR/rust/target" cargo --config .cargo/release-paths.toml build --release --target x86_64-unknown-linux-musl

mkdir -p "$PROJECT_TMP_DIR/rust/release"
cp "$PROJECT_TMP_DIR/rust/target/x86_64-unknown-linux-musl/release/{project_name}" \
  "$PROJECT_TMP_DIR/rust/release/{project_name}-linux-amd64"
```

## Project Layout

```text
Cargo.toml
Cargo.lock
rust-toolchain.toml     # pinned stable toolchain + targets
deny.toml               # cargo-deny license/advisory/bans/sources policy
about.toml              # cargo-about config (accepted-licenses allowlist)
about.hbs               # cargo-about Handlebars template for the generated attribution section
.cargo/
└── release-paths.toml   # release-only source path remapping and static-linking rustflags per target
src/
├── main.rs
├── app/
├── assets.rs           # compile-time asset embedding (rust-embed / include_bytes!)
├── config/
├── platform/
├── state/
├── support/
├── vendor/             # OPTIONAL: vendored or patched crates ([patch.crates-io] path), never a root vendor/
└── ui/
    ├── gui/
    ├── tui/
    └── cli/
assets/                 # BUILD-TIME ONLY: source tree embedded into the binary at compile time
deps/                   # OPTIONAL: committed, project-specific support files
                         # not part of build/release output (e.g. scripts or
                         # Dockerfiles for building a dependency) — never a
                         # cache or temp/output dir
docker/                 # REQUIRED: Dockerfile, docker-compose.yml, rootfs/usr/local/bin/entrypoint.sh, README.md
Makefile                # build targets: build, release, docker, test, clean, help
packaging/              # installer/manifests/bundle metadata
scripts/                # optional helper scripts that wrap Docker invocations (host-side wrappers); MUST NOT contain application logic
xtask/                  # Rust-based build/release automation crate (executed inside Docker)
tests/                  # integration tests
benches/                # optional benchmarks
examples/               # optional focused examples
```

The `assets/` directory in the repo holds source files (fonts, icons, default themes, schemas, locales, default config). They are embedded into the binary at compile time. The directory is **never** shipped or installed alongside the binary on a user's machine.

## Naming Rules

| Item | Rule | Example |
|------|------|---------|
| Files/modules | `snake_case` | `config_loader.rs` |
| Types/traits | `PascalCase` | `AppConfig`, `UiMode` |
| Functions | `snake_case` | `detect_ui_mode` |
| Constants/statics | `SCREAMING_SNAKE_CASE` | `DEFAULT_THEME` |
| Cargo package name (`[package].name`) | lowercase, hyphenated | `notes-app` |
| Rust crate identifier (used in `use`, `extern crate`) | lowercase, underscored — Cargo auto-converts hyphens | `notes_app` |

**Operator-side install (the fourth exception).** `--service --install` (PART 4) and the packages and installers (PART 5) place the binary at the service path (`/usr/local/bin/{project_name}`) on the machine that will run it. That is the operator's action on their own system: AI sessions and development workflows never run it on the development machine, and the rules above stay in force there.

## Built-in GUI

**Built-in GUI (REQUIRED).** When IDEA.md declares a GUI it is compiled into `{project_name}`: one binary per target, no separate GUI file, and the display auto-detect rule picks GUI, TUI or CLI at run time. No `gui` cargo feature exists. Linux builds stay fully static (musl): `egui` widgets are rendered on the CPU (`egui_software_backend` with its default features off), presented with `x11rb` on X11 and `wayland-client` (without `client_system`) on Wayland, with `kbvm` for keymaps; the Linux dependency tree holds no `winit`, `x11-dl`, `wgpu` or linked `wayland-sys`, and a `cargo tree` check fails when it does. Windows and macOS use `eframe` (winit over the OS graphics libraries). BSD has no GUI backend yet. A static X11 window with `egui` widgets and a working click was verified on 2026-12-31.

- A project whose IDEA.md declares the GUI as its only surface ships the same single binary
- GUI packaging (MSI, DMG, AppImage, deb, rpm) wraps that binary
- A forced GUI mode with no display or no backend reports `gui_unavailable` and never degrades

## Release Artifacts

- The default primary binary follows the naming schema `{project_name}-{platform}-{arch}{.ext}` defined in PART 2 → "Binary Model" — one statically linked file, `-musl`/vendor/ABI tokens stripped.
- When IDEA.md declares an agent, publish `{project_name}-agent-{platform}-{arch}{.ext}` for each supported agent target; the default application binary remains `{project_name}-{platform}-{arch}{.ext}` and does not gain a `-cli` suffix.
- Each release MUST publish artifacts for at minimum: `{project_name}-linux-amd64`, `{project_name}-linux-arm64`, `{project_name}-windows-amd64.exe`, `{project_name}-windows-arm64.exe`, `{project_name}-darwin-amd64`, `{project_name}-darwin-arm64` (subset acceptable only when IDEA.md narrows platform scope)
- A static-linkage verification step checks every default artifact: `ldd` / `llvm23-otool -L` / `llvm23-objdump -p` output is captured and checked against the platform allowlist (kernel vDSO, Apple system frameworks, Windows OS system DLLs). A declared GUI adds only OS libraries on Windows and macOS and nothing on Linux; any other dynamic dependency fails the release.
- If an agent is declared, verify its artifact for every supported target, including its renamed-executable help/version output and its declared runtime dependencies.
- No companion files (no `.so`, `.dylib`, `.dll`, no asset bundles, no font directories) ship next to the binary
- Include two aggregate checksum files covering every other published asset — `sha256.txt` (SHA-256) and `sha512.txt` (SHA-512), standard `{hash}  {filename}` format — uploaded as release assets; neither manifest is included in either list, and both use the same pre-captured asset list; never per-artifact sidecar files
- Include release notes that describe actual changes
- Include an SBOM (always — generated via `cargo-cyclonedx`; see PART 10 → "Suggested CI Steps" for the invocation, PART 11 → "Required Tooling" for the tool pin). Include provenance/attestation via `actions/attest-build-provenance` when the release platform supports it; always set `provenance: false` on `docker/build-push-action` steps
- Packages (MSI, DMG, AppImage, deb, rpm, etc.) wrap the one binary, plus desktop integration metadata; package metadata lives in `packaging/`

## Docker Rule

Docker is **REQUIRED**. The project MUST ship a working Docker setup, and every toolchain command and every produced binary runs inside it (PART 0 → "No Host Toolchain or Binary Execution").

### Required Docker Assets

Place Docker assets under `docker/`:

```text
docker/
├── Dockerfile              # production runtime image for the default static artifact — two-stage (builder + minimal Alpine); tagged :latest
├── Dockerfile.dev          # devel image — same as release but binary runs in debug mode; tagged :devel   (project-specific)
├── rootfs/                 # build-time filesystem overlay copied into image at /   (project-specific)
│   └── usr/local/bin/entrypoint.sh   # prepares cache dirs; user creation and privilege drop happen in the binary; called by tini → entrypoint.sh → app
├── docker-compose.yml      # production compose — HUMAN USE ONLY
├── docker-compose.dev.yml  # development compose — runs `:devel` image in debug mode; HUMAN USE ONLY
├── docker-compose.test.yml # automated test compose — AI prefers the tests/ scripts over running this directly
└── README.md               # how to build the image, run tests, run GUI with display forwarding
```

`docker-compose.yml` always lives under `docker/` — never at the repo root. See `dockerfile_conventions.md` → "Docker Compose" for the canonical layout: `docker-compose.yml` and `docker-compose.dev.yml` are human-only, and AI's preferred interface for `docker-compose.test.yml` is the project's `tests/` scripts rather than a direct invocation.

### Toolchain Image

**All Rust projects use `casjaysdev/rust:latest` by default, with no `docker/Dockerfile.build` and no `build-toolchain.yml`.** A genuine custom need the image cannot satisfy allows a `docker/Dockerfile.build` that is `FROM casjaysdev/rust:latest` (extend, never replace) and states the need in a comment at its top; `build-toolchain.yml` then builds it as `{project_org}/{project_name}:build`, and CI pulls that image and never builds it. The maintained image includes everything an ordinary Rust project needs:

- Latest stable toolchain + nightly (minimal profile with miri and rust-src)
- Components: `rustfmt`, `clippy`, `rust-src`, `rust-analyzer`, `llvm-tools-preview`
- `cargo-binstall` for fast tool installation without source compilation
- C/C++ toolchain: `build-base`, `musl-dev`, `clang`, `clang-dev`, `llvm-dev`, `lld`, `cmake`, `make`, `perl`, `openssl-dev`, `openssl-libs-static`, `pkgconf`, `gdb`
- Cross-compile linker: `mingw-w64-gcc` (Windows GNU), `zig` (cargo-zigbuild), `binaryen` (WASM optimisation)
- `perf` — Linux performance counters, required by `flamegraph`/`samply` for profiling
- Cross-compile targets: musl Linux (x86_64, aarch64, i686, armv7, riscv64), glibc Linux (x86_64, aarch64, i686, armv7, arm, riscv64, ppc64le, s390x), Windows GNU (x86_64, i686, aarch64), macOS (x86_64, aarch64), FreeBSD, WebAssembly (wasm32-unknown-unknown, wasip1, wasip2, emscripten), embedded ARM/RISC-V, Android (aarch64)
- macOS targets link against the image's hand-written stub frameworks at `SDKROOT` (`AppKit`, `ApplicationServices`, `Carbon`, `CoreFoundation`, `CoreGraphics`, `CoreText`, `CoreVideo`, `Foundation`, `IOKit`, `Metal`, `OpenDirectory`, `OpenGL`, `QuartzCore`, `Security`, `SystemConfiguration`, `libobjc`). No Apple SDK is downloaded, copied or needed. A stub lists only the symbols the allowed crates link: a missing framework or symbol is added to the toolchain image, never to the project. A crate that compiles Objective-C cannot build, because there are no Apple headers
- `cargo-audit`, `cargo-deny`, `cargo-tarpaulin`, `cargo-llvm-cov`, `grcov` — security and coverage
- `cargo-nextest`, `cargo-make`, `just` — testing and task runners
- `cargo-zigbuild`, `cross`, `cargo-ndk` — cross-compilation runners
- `sccache` — compiler cache
- `cargo-release`, `cargo-dist`, `cargo-deb` — release tooling
- `cargo-generate` — scaffold new projects from templates
- `flip-link` — zero-cost stack overflow protection for embedded targets
- `cargo-edit`, `cargo-watch`, `cargo-outdated`, `cargo-update`, `cargo-expand` — development workflow
- `cargo-semver-checks`, `cargo-msrv`, `cargo-machete`, `cargo-udeps` — API and dependency analysis
- `cargo-fuzz`, `cargo-mutants`, `cargo-careful` — testing depth
- `wasm-pack`, `wasm-tools`, `wasm-bindgen-cli`, `trunk` — WebAssembly toolchain
- `cargo-bloat`, `cargo-asm`, `cargo-binutils`, `hyperfine`, `flamegraph`, `samply` — performance and binary analysis
- `cbindgen` — C header generation from Rust
- `mdbook`, `mdbook-toc`, `cargo-public-api`, `cargo-spellcheck` — documentation
- `typos-cli`, `taplo-cli`, `dprint`, `cargo-sort` — code quality
- `sqlx-cli`, `sea-orm-cli` — database tooling (no migration is written while migrations are off, "No Migrations")
- `tokei` — code statistics
- `cargo-geiger` — unsafe code audit
- `cargo-chef` — layer caching for Docker builds
- `cargo-criterion`, `cargo-hack`, `cargo-minimal-versions` — testing and compatibility
- `probe-rs` — embedded debugging
- `bacon` — background cargo runner

CI workflows reference this image directly: `container: image: casjaysdev/rust:latest`. No `cargo install`, no `rustup` in CI, no `ensure-build-image` job, no `build-toolchain.yml` by default.

### OCI Annotations (No LABEL Policy)

All image metadata is applied as **OCI annotations at build time** — never as `LABEL` blocks in any Dockerfile. Labels attach to per-platform image layers; multiarch manifest indexes do not inherit labels, so they appear missing on multiarch pulls. Annotations attach to the manifest index and are visible across all platforms.

- No `LABEL` blocks in `docker/Dockerfile` or `docker/Dockerfile.dev`
- GitHub Actions: use `docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302  # v6.2.0` with an `annotations:` input listing the required OCI keys
- `docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0` MUST set `annotations: ${{ steps.meta.outputs.annotations }}`, `labels: ""` to suppress label output, AND `provenance: false` to prevent a spurious `unknown/unknown` platform entry in the manifest list (use `actions/attest-build-provenance` for release binary attestation instead)

See `dockerfile_conventions.md` → "OCI Annotations" for the full required annotation set (`org.opencontainers.image.{title,description,url,source,documentation,vendor,authors,vcs-type,version,revision,created,licenses,...}`).

### Build-Time Metadata Args

`docker/Dockerfile` declares `ARG VERSION` (default `devel`) and `ARG BUILD_EPOCH` in the builder stage and exports them as environment variables for the `cargo build` step, so `build.rs` embeds them (PART 6 → "Build Metadata"). `ARG BUILD_DATE` is declared only where it feeds the `org.opencontainers.image.created` value — it is never passed to the cargo build. The caller captures `BUILD_EPOCH` once, derives `BUILD_DATE` from it, and passes both, together with `PROJECT_ORG` and `PROJECT_NAME` (declared as `ARG` by the Dockerfile, "Portability Rule", and passed by every build: this command, `make docker` and the publishing workflows):

```bash
# Captured ONCE; BUILD_DATE is derived from it, never independently captured
BUILD_EPOCH="$(date -u +%s)"
BUILD_DATE="$(date -u -d "@${BUILD_EPOCH}" +%Y-%m-%dT%H:%M:%SZ)"
docker build -f docker/Dockerfile \
  --build-arg VERSION="$VERSION" \
  --build-arg BUILD_EPOCH="$BUILD_EPOCH" \
  --build-arg BUILD_DATE="$BUILD_DATE" \
  --build-arg PROJECT_ORG="$PROJECT_ORG" \
  --build-arg PROJECT_NAME="$PROJECT_NAME" \
  ...
```

### Container Runtime Rules

Every production image MUST satisfy:

- **Startup chain `tini → entrypoint.sh → app`** — `ENTRYPOINT [ "tini", "-p", "SIGTERM", "--", "/usr/local/bin/entrypoint.sh" ]`. Never override `ENTRYPOINT` or `CMD` to bypass `tini` or the entrypoint shim. All startup customization goes in `docker/rootfs/usr/local/bin/entrypoint.sh`, which MUST end with `exec "$@"` to preserve PID 1 signal handling.
- **`STOPSIGNAL SIGTERM`** (or `SIGRTMIN+3` for s6-based images) for graceful shutdown
- **`HEALTHCHECK`** — every production image declares a `HEALTHCHECK` that exits non-zero when the binary is unhealthy
- **Privilege drop, not Dockerfile users** — containers start as root with NO `USER` directive and no user/group creation in the Dockerfile. The binary itself creates its dedicated user/group, creates its directories, sets permissions, then drops privileges once initialization completes. `entrypoint.sh` may export UID/GID env vars so the binary can match host ownership of mounted volumes. Running permanently as root (never dropping) is the exception and MUST be justified in `IDEA.md`.

### Mandatory `docker run` Naming Convention

Every `docker run` invocation in this project (CI, scripts, docs, examples) MUST use:

```bash
PROJECT_NAME="{project_name}"
PROJECT_IMAGE="casjaysdev/rust:latest"

docker run --rm \
  --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
  ...
```

`PROJECT_NAME` and `PROJECT_IMAGE` are shell variables set once (e.g., in the Makefile or the calling script) before any of the `docker run` examples below — `PROJECT_NAME` resolves to the project's `{project_name}` and `PROJECT_IMAGE` to the toolchain image selected under PART 5 (normally `casjaysdev/rust:latest`).

- `--rm` — self-remove on exit (no orphaned containers, and the container's anonymous volumes go with it)
- `--no-healthcheck` — on toolchain and one-shot runs, so the image's service `HEALTHCHECK` never polls them
- `-it` — ONLY for an interactive run with a real TTY (log streaming, signal handling); batch, script and CI runs never use it, because `docker run -it` fails without a TTY
- `--name "${PROJECT_NAME}-XXXX"` — traceable name; `XXXX` is EXACTLY 8 lowercase hex characters produced by `head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8` (Makefile form: `$$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)`)


There is no opt-out. Unnamed or persistent build/test containers, and containers without memory and CPU caps, are a spec violation.

**Container discipline (keep usage low):**

- Steps that belong together run in ONE container (`sh -c "a && b && c"`), never a container per step (format, then lint, then one package's tests)
- The bounded routine test gate (`make test`) runs ONCE per finished change set and excludes load, stress and soak tests; `INCUS_TESTS=1` is read only by `tests/incus.sh` (it selects that script's Incus checks and never enables a soak); `make test` does not read it. A failure is fixed, then the full gate runs again
- At most ONE run for this project at a time: one toolchain or test container plus the sidecars it declares, started after it and removed before it ends; a second toolchain container, or one kept alive with `sleep infinity` to be entered later, is a violation; coordinate only within this repository. Independent repositories may run concurrently and must not wait on a host-wide make/container lock. Sub-agents and forks never start containers
- Every routine container run is bounded: the Makefile prefix wraps `docker run` in `timeout -k 30 $(DOCKER_TIMEOUT)`. Long performance, stress and soak checks are explicit, manually started runs with their own documented resource and time limits; they are excluded from `make test` and its container
- Any script that starts a container, sidecar, network or volume removes it in a `trap cleanup EXIT INT TERM` handler registered before the first one starts, so a failed or interrupted run leaves nothing behind
- A leftover container is found with `docker ps -a --filter "name=^${PROJECT_NAME}-"` and removed by its exact name with `docker rm -v` (the `-v` removes its anonymous volumes; a plain `docker rm` leaks them, and an image with a `VOLUME` line, such as the toolchain images, creates one per `docker run`), never by pattern and never with `prune`
- A test network is created as `${PROJECT_NAME}-XXXX` (8 lowercase hex characters, never a fixed name such as `${PROJECT_NAME}-test-net`) and removed by exact name in the trap, after its containers
- An image this project built (the last part of its repository name is the project name or starts with it and `-`, under any registry) is removed by exact `repository:tag` with `docker rmi` once the task no longer needs it, unless the user asked to keep it; a pulled base or service image is never removed
- Before reporting a task done, that listing is empty, and so are `docker network ls --filter "name=^${PROJECT_NAME}-"` and `docker volume ls --filter "name=^${PROJECT_NAME}-"`

### Portability Rule

Never hardcode a project-specific organization, project name, official site, or registry. Registry hosts may use the selected provider default from the platform mapping; registry paths always use dynamic organization and repository values. A custom registry host comes from a project variable, not a source literal:

| Context | Reference |
|---------|-----------|
| Dockerfile | `ARG PROJECT_ORG` / `ARG PROJECT_NAME` (passed via `--build-arg`) |
| GitHub Actions | `${{ github.repository_owner }}` / `${{ github.event.repository.name }}` / `${{ github.event.repository.html_url }}` |
| GitLab CI | `$CI_REGISTRY_IMAGE`, `$CI_PROJECT_NAMESPACE`, `$CI_PROJECT_NAME` |
| Gitea / Forgejo | provider-supplied equivalents to the GitHub variables |
| Jenkinsfile | `${env.JOB_NAME}`, `${env.GIT_URL}` (parse org/name) |
| Makefile | `PROJECT_ORG ?= $(shell git remote get-url origin \| ...)` |

This rule ensures every workflow, Dockerfile, and Makefile keeps working after a fork without editing values.

### Build-Time vs Runtime Linkage of Display Libraries

By default `casjaysdev/rust:latest` carries no GUI-stack C dev libraries at link time. A release binary never needs one: the Linux GUI loads no display library at link time or at run time ("Built-in GUI").

- **X11**: the pure-Rust `x11rb` crate. Never `x11-dl`, `x11`, `xlib-sys` or another crate that loads or links libX11.
- **Wayland**: `wayland-client` with its default Rust backend; never the `client_system` or `dlopen` features.
- **OpenGL / EGL / Vulkan**: when in scope, use Rust loaders that resolve symbols at runtime (e.g., `libloading`, or `glow` / `ash` configured for runtime loading) so the binary stays portable across hosts with different GPU stacks.
- After every default release build, the static-linkage check (`ldd`, `llvm23-otool -L`, `llvm23-objdump -p`, PART 5 → "Release Artifacts") MUST confirm there is no link-time dependency on `libX11` / `libwayland-client` / `libGL` / `libEGL` / `libVulkan`. The built-in GUI loads none of them on Linux ("Built-in GUI"). A static binary loads none of them at run time either.

### CI/CD Workflow Pattern

All Rust CI jobs run inside `casjaysdev/rust:latest`. Never `apk add`, `cargo install`, or `rustup` in a workflow `run:` step — every tool is already in the image. No `ensure-build-image` pre-flight, no `build-toolchain.yml` by default.

Canonical job pattern for `ci.yml` / `release.yml`:

```yaml
jobs:
  build:
    runs-on: ubuntu-26.04
    timeout-minutes: 120
    container:
      image: casjaysdev/rust:latest
      options: "--user 0:0"
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      - name: Capture build epoch
        run: |
          # Captured ONCE per job - every other time value derives from this
          BUILD_EPOCH=$(date -u +%s)
          echo "BUILD_EPOCH=$BUILD_EPOCH" >> "$GITHUB_ENV"
      - run: cargo --config .cargo/release-paths.toml build --release --target x86_64-unknown-linux-musl
        env:
          BUILD_EPOCH: ${{ env.BUILD_EPOCH }}
```

### X11 and Wayland Forwarding (Mandatory for GUI/Display Testing)

GUI verification uses a virtual display in the container and needs nothing from the host ("GUI verification"). The forwarding below is for a developer who does have a desktop and wants the window on it; those runs use the `gui` compose service (or equivalent `docker run` flags). Both X11 and Wayland forwarding MUST be supported; the spec does not pick one — the container detects what the host provides and forwards accordingly.

**X11 forwarding (host running Xorg or XWayland):**

```bash
# grant access to current user only; revoke when done
xhost +SI:localuser:$(id -un)

docker run --rm \
  --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
  -e DISPLAY="$DISPLAY" \
  -e XAUTHORITY=/tmp/.docker.xauth \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  -v "$XAUTHORITY":/tmp/.docker.xauth:ro \
  --device /dev/dri \
  -v "$PWD":/work -w /work \
  "$PROJECT_IMAGE" cargo run -- --ui gui

# revoke after the session
xhost -SI:localuser:$(id -un)
```

**Wayland forwarding (host running a Wayland compositor):**

```bash
docker run --rm \
  --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
  -e WAYLAND_DISPLAY="$WAYLAND_DISPLAY" \
  -e XDG_RUNTIME_DIR=/tmp/xdg \
  -v "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY":"/tmp/xdg/$WAYLAND_DISPLAY" \
  --device /dev/dri \
  -v "$PWD":/work -w /work \
  "$PROJECT_IMAGE" cargo run -- --ui gui
```

**Rules:**
- Both forwarding modes MUST be documented and working — pick one based on what the host session exposes
- `xhost +` (wide open) is forbidden; use scoped grants (`+SI:localuser:…`) and revoke after
- Do not run the container as root just to make sockets work; map UID/GID instead
- GPU access (`/dev/dri`) is allowed when the GUI stack benefits from it; keep it opt-in via a compose profile when not always needed
- Sound/MIDI/input device forwarding is allowed only when IDEA.md justifies it
- Audio (PulseAudio/PipeWire) forwarding follows the same scoped-socket pattern when needed

### Forbidden

- Running cargo, rustc, or any built binary on the host
- Treating Docker as a "CI-only" or "release-only" concern
- Recommending `cargo install` on the host to "just try it quickly"
- `--privileged`, `--net=host` outside of clearly justified, documented profiles
- `xhost +` without a scoped target

---

# PART 6: VERSION, SITE, AND BUILD METADATA

## `release.txt` (Local-Build Version, Optional)

- `release.txt` is a single-line version for local Makefile builds when present and non-empty
- It overrides the untagged rule for local builds and should stay in sync with package metadata
- Use semantic versions unless the project intentionally uses another documented scheme
- Only the Makefile reads it, for local builds; CI/CD workflows derive VERSION from the pushed tag (a leading `v` or `V` stripped) and never read it
- If missing or empty, the Makefile uses the untagged rule (short commit id; build time outside git)

## `site.txt` (Optional Official Site)

- Optional single-line URL file in project root
- Use it for the official site, homepage, docs root, support page, or update landing page
- Never guess it, never derive it from the project name, org, FQDN or a git remote, and never write an `example.com` or placeholder host into it or into `official_site`; unset means unset (no key, no file, empty `OFFICIAL_SITE`)
- If `site.txt` exists, it wins over `IDEA.md`, README, environment variables, and CI secrets
- If `site.txt` and `IDEA.md` disagree, `site.txt` wins; update IDEA.md to match or remove the stale variable

## Metadata Priority Rules

### Version
1. CI release: pushed tag with a leading `v` or `V` stripped (CI never reads `release.txt`)
2. Local builds: `VERSION` environment variable (user override only; AI never sets it)
3. `release.txt` (Makefile only, when present and non-empty)
4. explicit documented fallback (`devel`)

### Official Site
1. `site.txt` (when present)
2. `IDEA.md ## Project variables` (`official_site`)
3. explicit environment/CI override used only where documented
4. empty

## Build Metadata

Embed at build time when practical:
- version
- commit ID
- build epoch (Unix seconds, UTC — the build date is derived from it at runtime)
- official site (optional)

**Single captured time source — `BUILD_EPOCH`:** every build path (local script, Makefile, Dockerfile, CI job) captures the build time exactly once, as Unix seconds UTC, and derives everything else from it:

```bash
# Captured ONCE per build; every other time value derives from this
BUILD_EPOCH="$(date -u +%s)"
```

**Seven targets (`build`, `test`, `lint`, `release`, `docker`, `clean`, `help`). DO NOT ADD MORE.**

**Makefile pattern for build metadata and the Docker build macro** (the derived `BUILD_DATE` line sits immediately after the capture):

```makefile
PROJECT_NAME := {project_name}
PROJECT_ORG  := {project_org}
BINDIR      = $(PROJECT_TMP_DIR)/rust/bin
RELDIR      = $(PROJECT_TMP_DIR)/rust/release
TARGET      ?= x86_64-unknown-linux-musl

# Local builds only: VERSION env (user override, AI never sets it) > non-empty release.txt > untagged rule (short commit id, build time %Y%m%d%H%M outside git)
VERSION     ?= $(shell v=; [ -r release.txt ] && v=$$(tr -d '[:space:]' < release.txt); if [ -n "$$v" ]; then echo "$$v"; else git rev-parse --short=7 HEAD 2>/dev/null || date -u +%Y%m%d%H%M; fi)
# Evaluated once, so every target of one run builds the same version
VERSION := $(VERSION)
COMMIT_ID   := $(shell git rev-parse --short=7 HEAD 2>/dev/null || echo "N/A")
# BUILD_EPOCH is the single captured time source - captured once per build
BUILD_EPOCH := $(shell date -u +%s)
# Derived from BUILD_EPOCH - used only for the Docker OCI created annotation; never passed to cargo
BUILD_DATE  := $(shell date -u -d @$(BUILD_EPOCH) +"%Y-%m-%dT%H:%M:%SZ")

INTERNAL_NAME ?= $(PROJECT_NAME)
TMP_ROOT ?= $(if $(TMPDIR),$(TMPDIR),$(HOME)/.local/tmp)
PROJECT_TMP_DIR ?= $(TMP_ROOT)/$(PROJECT_ORG)/$(INTERNAL_NAME)
CARGO_CACHE ?= $(PROJECT_TMP_DIR)/rust/cargo
CARGO_TARGET ?= $(PROJECT_TMP_DIR)/rust/target
# Size cap of the Cargo target directory in MB (40 GB): a run that finds it at or over the cap empties it before building
CARGO_TARGET_MAX_MB ?= 40960
# Runs inside the toolchain container, in single-quoted `sh -c` scripts; a double-quoted script spells out the same test with `\$$`
TRIM_CARGO_TARGET = { [ $$(du -sm target | cut -f1) -lt $(CARGO_TARGET_MAX_MB) ] || find target -mindepth 1 -delete; }

# 8g, not 4g or 6g: a full test run is killed (exit 137) at 4g; 6g was the earlier default and left no headroom beside the Go projects' vulnerability scan, so the limit is the same 8g in every template
DOCKER_MEM  ?= 8g
DOCKER_CPUS ?= 2

# CPU weight under contention (Docker's default is 1024): a build never starves the host's other work
DOCKER_CPU_SHARES ?= 256

# Hard ceiling in seconds for ONE container run, so a hung step can never hold a container for hours (raise it for a very long cross-compile)
DOCKER_TIMEOUT ?= 3600


# COMMIT_ID and BUILD_EPOCH are exported into the build environment so build.rs embeds them
# Only Cargo's registry/ and git/ are cached: CARGO_HOME and RUSTUP_HOME hold the image's cargo, subcommands and toolchains, so a mount over them hides the toolchain
CARGO_DOCKER := timeout -k 30 $(DOCKER_TIMEOUT) docker run --rm --no-healthcheck \
	--name $(PROJECT_NAME)-$$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8) \
	--memory=$(DOCKER_MEM) --cpus=$(DOCKER_CPUS) --cpu-shares=$(DOCKER_CPU_SHARES) \
	-v $(PWD):/app \
	-v $(PROJECT_TMP_DIR):$(PROJECT_TMP_DIR) \
	-v $(CARGO_CACHE)/registry:/usr/local/share/cargo/registry \
	-v $(CARGO_CACHE)/git:/usr/local/share/cargo/git \
	-v $(CARGO_TARGET):/app/target \
	-w /app \
	-e CARGO_HOME=/usr/local/share/cargo \
	-e CARGO_TARGET_DIR=/app/target \
	-e VERSION=$(VERSION) \
	-e COMMIT_ID=$(COMMIT_ID) \
	-e BUILD_EPOCH=$(BUILD_EPOCH) \
	casjaysdev/rust:latest

TARGETS          ?= x86_64-unknown-linux-musl aarch64-unknown-linux-musl x86_64-pc-windows-gnu aarch64-pc-windows-gnullvm x86_64-apple-darwin aarch64-apple-darwin
# {project_org}/{internal_name}, lowercased: an OCI repository component must be lowercase
REGISTRY         ?= ghcr.io/$(shell printf '%s' '$(PROJECT_ORG)/$(INTERNAL_NAME)' | tr '[:upper:]' '[:lower:]')

.DEFAULT_GOAL := help
.PHONY: build release docker test lint clean help

build:
	@mkdir -p $(BINDIR) $(CARGO_CACHE) $(CARGO_TARGET)
	$(CARGO_DOCKER) sh -c "{ [ \$$(du -sm target | cut -f1) -lt $(CARGO_TARGET_MAX_MB) ] || find target -mindepth 1 -delete; } && cargo build --target $(TARGET)"
	@cp $(CARGO_TARGET)/$(TARGET)/debug/$(PROJECT_NAME) $(BINDIR)/$(PROJECT_NAME)

# =============================================================================
# LINT - Static analysis and format checks in Docker, no tests
# =============================================================================
lint:
	@$(CARGO_DOCKER) sh -c 'cargo fmt --check && cargo clippy -- -D warnings && if ls tests/*.sh >/dev/null 2>&1; then shellcheck tests/*.sh && shfmt -d -i 2 -ci tests/*.sh; fi'

test: lint
	@$(CARGO_DOCKER) sh -c " \
		mkdir -p \"$(PROJECT_TMP_DIR)/runs\" && \
		COVDIR=\$$(mktemp -d \"$(PROJECT_TMP_DIR)/runs/run-XXXXXX\") && \
		trap 'rm -rf \"\$$COVDIR\"' EXIT && \
		{ [ \$$(du -sm target | cut -f1) -lt $(CARGO_TARGET_MAX_MB) ] || find target -mindepth 1 -delete; } && \
		cargo tarpaulin --workspace --all-features --out Xml \
			--output-dir \$$COVDIR --fail-under 60 && \
		echo \"Tests complete - Coverage >= 60% required ✓\""

# Builds only: it never tags, pushes or publishes (CI/CD does); production build: the release profile, version embedded
release:
	@mkdir -p $(RELDIR)
	@rm -rf $(RELDIR)/*
	@for target in $(TARGETS); do \
		echo "Building $$target..."; \
		$(CARGO_DOCKER) sh -c "{ [ \$$(du -sm target | cut -f1) -lt $(CARGO_TARGET_MAX_MB) ] || find target -mindepth 1 -delete; } && cargo --config .cargo/release-paths.toml build --release --target $$target" || exit 1; \
		case $$target in \
			x86_64-unknown-linux-musl)  OUT=$(PROJECT_NAME)-linux-amd64 ;; \
			aarch64-unknown-linux-musl) OUT=$(PROJECT_NAME)-linux-arm64 ;; \
			x86_64-pc-windows-gnu)      OUT=$(PROJECT_NAME)-windows-amd64.exe ;; \
			aarch64-pc-windows-gnullvm) OUT=$(PROJECT_NAME)-windows-arm64.exe ;; \
			x86_64-apple-darwin)        OUT=$(PROJECT_NAME)-darwin-amd64 ;; \
			aarch64-apple-darwin)       OUT=$(PROJECT_NAME)-darwin-arm64 ;; \
		esac; \
		BIN=$(PROJECT_NAME); case $$target in *windows*) BIN=$(PROJECT_NAME).exe ;; esac; \
		cp $(CARGO_TARGET)/$$target/release/$$BIN $(RELDIR)/$$OUT; \
	done
	@echo "$(VERSION)" > $(RELDIR)/version.txt
	@cd $(RELDIR) && FILES="$$(ls)" && sha256sum $$FILES > sha256.txt && sha512sum $$FILES > sha512.txt

# Local platform only, loaded into the local image store; multi-arch publishing is CI/CD's job
docker:
	docker buildx build \
		--load \
		--build-arg VERSION=$(VERSION) \
		--build-arg COMMIT_ID=$(COMMIT_ID) \
		--build-arg PROJECT_ORG=$(PROJECT_ORG) \
		--build-arg PROJECT_NAME=$(PROJECT_NAME) \
		--build-arg BUILD_DATE=$(BUILD_DATE) \
		--build-arg BUILD_EPOCH=$(BUILD_EPOCH) \
		-t $(REGISTRY):$(VERSION) -t $(REGISTRY):latest \
		-f docker/Dockerfile .

clean:
	rm -rf $(BINDIR) $(RELDIR)

help:
	@echo "Targets:"
	@echo "  build    Debug binary to $(BINDIR)/"
	@echo "  test     Unit tests with coverage"
	@echo "  lint     Static analysis and format checks, no tests"
	@echo "  release  Production binaries for all platforms and checksums to $(RELDIR)/"
	@echo "  docker   Container image for the local platform (no push)"
	@echo "  clean    Remove $(BINDIR)/ and $(RELDIR)/"
	@echo "  help     This list"
```

`BUILD_DATE` is never independently captured — it exists only where a Docker build needs the `org.opencontainers.image.created` label (`--build-arg BUILD_DATE=`), derived as `BUILD_DATE="$(date -u -d "@${BUILD_EPOCH}" +%Y-%m-%dT%H:%M:%SZ)"`. The app itself never receives `BUILD_DATE`; it derives the date from the embedded epoch via `build_date()` below.

**Example `build.rs` pattern** — the build environment exports `VERSION`, `COMMIT_ID` and `BUILD_EPOCH` (CI: per the version rule; local: the Makefile); `build.rs` maps them (plus `site.txt`) to the `APP_*` variables `option_env!()` reads:

```rust
use std::{env, fs, path::Path};

fn main() {
    // Re-run this build script when site.txt changes, otherwise bumping it
    // would not invalidate the embedded constant.
    println!("cargo:rerun-if-changed=site.txt");

    if Path::new("site.txt").exists() {
        let site = fs::read_to_string("site.txt").unwrap();
        println!("cargo:rustc-env=APP_OFFICIAL_SITE={}", site.lines().next().unwrap_or("").trim());
    }

    // Map build-environment variables to the APP_* names option_env!() reads.
    // BUILD_DATE is deliberately NOT mapped - the app derives it from BUILD_EPOCH.
    for (src, dst) in [("VERSION", "APP_VERSION"), ("COMMIT_ID", "APP_COMMIT_ID"), ("BUILD_EPOCH", "APP_BUILD_EPOCH")] {
        println!("cargo:rerun-if-env-changed={}", src);
        if let Ok(val) = env::var(src) {
            println!("cargo:rustc-env={}={}", dst, val.trim());
        }
    }
}
```

**Example runtime constants** (`build_date()` uses `jiff` — an approved pure-Rust date/time crate, PART 5 → "Pure-Rust Library Stack"; add `jiff = "1"` to `[dependencies]`):
```rust
pub const VERSION: &str = option_env!("APP_VERSION").unwrap_or("devel");
pub const OFFICIAL_SITE: &str = option_env!("APP_OFFICIAL_SITE").unwrap_or("");
pub const COMMIT_ID: &str = option_env!("APP_COMMIT_ID").unwrap_or("N/A");
pub const BUILD_EPOCH: &str = option_env!("APP_BUILD_EPOCH").unwrap_or("0");

// Build date derived from BUILD_EPOCH (RFC 3339 UTC); "N/A" when unset
pub fn build_date() -> String {
    match BUILD_EPOCH.parse::<i64>() {
        Ok(n) if n > 0 => jiff::Timestamp::from_second(n)
            .map(|t| t.strftime("%Y-%m-%dT%H:%M:%SZ").to_string())
            .unwrap_or_else(|_| "N/A".into()),
        _ => "N/A".into(),
    }
}
```

---

# PART 7: RUNTIME DETECTION, CONFIGURATION, AND OUTPUT

## Runtime Detection Rules

All machine-dependent settings MUST be detected at runtime on the target machine, never copied from the developer machine.

| Setting | Detection Method | NEVER Do |
|---------|------------------|----------|
| OS / architecture | `std::env::consts`, target info | hardcode dev machine values |
| Home/config/data dirs | platform APIs / env vars | hardcode absolute dev paths |
| Locale | `LANG`, platform locale APIs | assume English-only unless documented |
| Theme preference | `theme` config key (default `dark`); OS theme APIs only when it is `auto` | assume dark/light universally |
| Terminal capability | TTY + TERM + negotiated features | assume ANSI/alt-screen support |
| Display stack | X11 (`DISPLAY`) **and** Wayland (`WAYLAND_DISPLAY`) detection — both backends supported, runtime-selected | assume GUI exists; ship X11-only or Wayland-only |
| CPU / memory | runtime detection if needed | tune only for dev hardware |

## Configuration Rules

- Config files store user choices, not auto-detected machine facts
- Defaults must be sensible for a fresh per-user install
- Support config file + environment variable + CLI override layering
- CLI override wins over env; env wins over config; config wins over defaults
- Secrets must not be stored in world-readable files
- **Unknown keys are removed:** a key neither this specification nor IDEA.md defines is deleted from the config file when it is loaded, with a `.bak` copy beside it, an atomic rewrite and kept comments
- **Migration support, no migrations:** the application carries an ordered, empty list of migration steps, a runner that at startup applies the steps newer than its record, and a test that runs a fixture step; while the list is empty the runner does nothing and writes nothing. After a step succeeds the runner writes that step's version as the record, so a completed step never runs again; a failed step leaves the record and runs again at the next start, so every step is safe to repeat. A test hands the runner its fixture step; the shipped list holds none. There is no legacy key name, renamed-file upgrade or schema conversion, and none is added until the user declares that migrations start at a named specification version.
- **Actual migrations are removed:** a project that carries any deletes them (migration steps, files, tools and commands, data conversions, legacy key, path and format handling, schema rebuilds, and their tests and documentation); the list, the runner and its test stay; every schema is written in its final form
- **A reset or migration cleanup never deletes the defaults in the code (NON-NEGOTIABLE).** "Delete", "wipe", "remove" and "reset" in these rules mean what an install has on its machine (config files, data, cache, log and backup directories, database tables and stored credentials) and the compatibility code named above. The default settings and values written in the code, the schema, the seed and built-in data and the embedded files all stay: they are what a wiped install starts from again.
- **Why a reset, and what the project does meanwhile.** The changes are too large to migrate, so existing installs are reset instead. While migrations are off the project removes every existing migration and the compatibility code around it, keeps the migration list and runner (rewritten clean, with no step), writes every schema, key and name in its final form, cleans up the code, renames and fixes what is wrong and fixes every bug it finds; nothing is written to keep an old form, name or file working.
- **The record.** The application records the `%Y%m%d%H%M` of this specification's title line as `spec_version` in its config file (the build constant `{PROJECT_NAME}_SPEC_VERSION`; a test fails when it disagrees with the title line of `AI.md`). A first run is a start that finds neither a record nor anything the application stored before (a database, or a file in its data directory); a missing config file alone does not make it one. A first run writes the record whether or not the reset is on, as the later of the constant and a reached `reset_cutoff`, which counts only while `app_reset` is truthy, and never older than a `reset_floor`; an existing install gets it written only by a reset or the migration runner.
- **The reset cutoff** is `202612311211`. It moves only when a change to this specification alters a setting or a database schema, and it is never later than the timestamp of the title line; a project's `reset_cutoff` may be later. The cutoff in force is the later of the two that has been reached.
- **A reset starts the counters over.** A reset is a clean slate, so every internal version counter goes back to its first value (`1`, or `0` where the counter starts at `0`): a migration or schema version `3` becomes the first again, and a name such as a cache `*_V4` is renamed `*_V1`. This covers every counter of that kind; the old numbers, names and the code that only reads them are deleted, never kept beside the new ones. It does NOT cover the product release version, `spec_version` and other timestamps, or versions owned by someone else (a dependency, a protocol, a file format of a standard). A defined default is never changed or removed by this: if the default of a setting is `color=red`, it stays `red`.
- **Reset is step 0 of startup, then startup runs as normal.** It deletes only when `SPEC.md` sets `app_reset` or a `reset_floor` (below); without either it only reads the record and gives the one WARN for an install older than the cutoff. It runs when the application starts to do its work, never for `--help`, `--version` or shell completions, before anything creates or changes state, in exactly this order:
  1. **Paths and instances.** Resolve every app directory. Every instance holds a shared advisory lock on `{config_dir}/instance.lock` (the file and its directory are created when missing) from here until it exits, whether or not its build can reset. A start with a stale record takes that lock exclusive before it changes anything; when it cannot, another instance is running and nothing is touched.
  2. **Read the record, read-only.** The install is **stale** when it is not a first run and its record is missing or older than the cutoff in force. When it is not stale, startup goes on.
  3. **Database**, when the application has one: drop every table the application owns, dependent tables first. A remote database itself, and tables that are not the application's, stay. When a configured database cannot be reached, delete nothing, report it and go on; the next start tries again.
  4. **Wipe the application's own data.** Delete everything in its config, data, cache, log and backup directories (those it has) and any entries it keeps in the OS credential store (found by the `{internal_name}` name they are stored under), the config file and `instance.lock` excepted. **Kept, when they exist:** the `ssl/`, `tor/` and `i2p/` directories and an audit log kept as files. A symbolic link is removed and never followed. Nothing outside the directories the application owns is touched: a configured path elsewhere, and every file the user chose, stays and is named in one WARN. The one write outside them is the record in a config file (step 5). An updater's copy of the previous binary beside the installed one is not install data and stays, with one WARN naming both versions.
  5. **Delete the config file last,** so that an interrupted wipe runs again, then write the new config with the record. A config file outside the directories the application owns is never deleted: its contents stay and only the record in it is written.
  6. **Continue as normal.** Log one WARN naming the recorded and required versions; everything after is an ordinary first run.
- An install at or after the cutoff is never reset.
- **An agent resets too.** A declared agent runs the same step 0 on its own data, with the constants of its own build.
- **The reset is destructive and asks for no confirmation.** When `SPEC.md` turns it on, it overrides the confirmation rules for destructive actions. The project's README and documentation say so plainly: what is deleted, what is kept, and that there is no backup to restore afterwards.
- **The reset is off unless `SPEC.md` turns it on (NON-NEGOTIABLE).** These rules delete data, so they apply to a project only when its `SPEC.md` holds this override, and never otherwise:

  ```markdown
  ## App reset

  app_reset: true
  reset_cutoff: 202601311200
  ```

  - **Only this, only there.** The line `app_reset:` stands under the heading `## App reset` of `SPEC.md`, outside code blocks and comments, with a truthy value ("Boolean Handling"). No file, an absent section or line, a falsey, empty or unrecognized value, or two lines that disagree all mean off. `AI.md` (the example above included), `IDEA.md`, `TODO.AI.md`, a configuration key, an environment variable, a CLI flag and an API call can never turn it on.
  - **The AI sets and removes it, for two reasons only.** The temporary rule below, and the user asking to turn the reset on or off or to force one; where the two differ the user's word wins. Beyond these, its only write is a newer `reset_cutoff` for a breaking change in a project that already has the reset on (below); it has no other ground to write these lines and never proposes a reset as a fix; the check of `SPEC.md` after a newer cutoff leaves it as it is.
  - **Decided at build time.** The binary carries one constant, `AppReset`, set from `SPEC.md` when it is built and `false` by default. With `false` and no floor, step 0 changes nothing but its lock file (the record of a first run is written by normal startup, not by step 0): it only reads the record to give the one WARN below, and drops and deletes nothing. A test fails when the constant and `SPEC.md` disagree.
  - **Off and behind the cutoff:** an install older than the `reset_floor` below is reset; any other is left as it is, one WARN says it is older than the cutoff and `app_reset` is not set, and startup continues.
  - **On:** an install is still reset only when its record is older than the cutoff, so a restart never resets it twice.
  - **`reset_cutoff` (optional).** A `%Y%m%d%H%M` under the same heading, read only while `app_reset` is truthy. The cutoff in force is the later of it and this specification's, and the value recorded at first run is the later of it and the title line's timestamp, so one value resets an install exactly once. The AI sets a newer value (the current time, `date -u +%Y%m%d%H%M`) when the user asks for another reset, or for the point the user names, and on its own, in the same commit, whenever it makes a breaking change in a project whose `app_reset` is truthy: a setting or the database schema changes in a way an existing install cannot take as it is (a rename, a removal, a type or constraint change, data that would have to move). An addition with a default is not one. A date or time the user gives in any form (`10pm two days from now`, `jan 16, 26`, `tonight`) is converted by the AI to `YYYYMMDDHHMM`: it is read as the user's local time and written in UTC, a date without a time means 00:00, a date without a year the current year, and the AI states the result back in both, asking only when the words fit two different moments. A value in the future is allowed and takes effect when that time is reached: until then it counts neither in the comparison nor in the value recorded at first run, so the first start after it resets an install made before it. A value that is not twelve digits fails the build. It is set at build time as the constant `AppResetCutoff`.
  - **`reset_floor`: installs from before migrations are always reset.** When the user has the reset turned off so that migrations start, the AI sets `app_reset: false` and writes `reset_floor: {the cutoff then in force}` under the same heading, in the same commit. From then on an install whose record is missing or older than the floor is reset in every later build, whatever `app_reset` says and however many builds it skipped; an install at or above the floor is never reset and is migrated. The floor is never lowered or removed, it is set at build time as the constant `AppResetFloor`, and a project that never had the reset on has none. While `app_reset` is off, the floor is the cutoff the steps below compare against.
  - **Turning it off:** `app_reset: false` together with `reset_floor`, as above; the section then stays in `SPEC.md`. A project that never had the reset on removes the section, or keeps `app_reset: false`.
- **Temporary, while migrations are off: the AI turns the reset on.** A new project, one with no application code when the AI first works on it, has no install to reset: the AI adds nothing there. In every other project the AI adds the override to `SPEC.md` (creating the file when there is none) when it next works on the project, with the extra line `set_by: specification` under the same heading. It adds nothing when `SPEC.md` already has an `app_reset` line, and never changes a line the user decided, `app_reset: false` included. When this specification no longer holds this paragraph, the AI turns every `## App reset` section marked `set_by: specification` into `app_reset: false` with its `reset_floor`, as above.
- **A newer reset cutoff also regenerates the project's Markdown.** The AI reads and does everything in PARTS 0–4 again: every Markdown file this specification has the project generate (loaders, `.claude/rules/`, README, license notices) is regenerated from the current `AI.md`, and generated rules and files it no longer defines are removed; a hand-written document is brought up to date, not deleted. `AI.md` is never changed by this. `IDEA.md` is not regenerated but is updated wherever it relies on a rule, key, name or feature of an older `AI.md`, without changing the product it describes. `SPEC.md` is checked against the current `AI.md`: an entry that is now covered or contradicted is removed or corrected. `TODO.AI.md` keeps only items that still apply. The regenerated `CLAUDE.md` records the cutoff, so this happens once per cutoff.

## Logging & Log Rotation

Applications write general application events to `app.log` and general application errors to `error.log` in the platform log directory. Implemented protocol services add separate logs under that directory using the "Protocol Logging" contract below. Rotation is built in — no external logrotate needed; this template defines the `rotate`/`retention` schema. Rotated files move to `{log_dir}/old/`; the live files stay in `{log_dir}`, and the application creates the folder when missing.

### Value Formats

Case never matters for units. A size is a whole number and `KB`, `MB`, `GB` (or `K`, `M`, `G`); a duration is a whole number and `s`, `m` (minutes), `h`, `d`, `w`, `mo` (months) or `y`. A bare rotation size is megabytes; a bare retention number is a count of files.

### Rotation Options

| Option | Description |
|--------|-------------|
| `never` | Never rotate |
| `daily` | Rotate daily |
| `weekly` | Rotate weekly |
| `monthly` | Rotate monthly |
| `yearly` | Rotate yearly |
| `NMB` | Rotate at N megabytes (e.g., `50MB`) |
| `NGB` | Rotate at N gigabytes (e.g., `1GB`) |
| Combined | Time + size, whichever first (e.g., `weekly,50MB`) |

### Retention Options

| Option | Description |
|--------|-------------|
| `0` | Keep no old logs: a rotated file is deleted at once (default) |
| `N` | Keep N old log files |
| `Nd`, `Nw`, `Nmo`, `Ny` | Keep logs for that long |
| `forever` | Keep forever (no automatic deletion) |

### Configuration

```yaml
logging:
  # Global log level: debug, info, warn, error
  level: warn
  # Rotation policy for every log
  rotate: weekly,50MB
  # Rotated files to keep
  retention: 0
  # Gzip rotated files; live files are never compressed
  compress: true

  # Each log accepts file and rotate (its own policy, overriding logging.rotate)
  app_log:
    file: app.log

  error_log:
    file: error.log

  protocol:
    "{service_id}":
      "{log_id}":
        file: "{service_conventional_filename}"
        format: "{service_format}"
```

The line format of `app.log` and `error.log` (`text` or `json`, default `text`) is a project-defined value: a constant in code, stated in IDEA.md `## Business logic` when it differs, never a key.

### Defaults

| Log | Rotation | Retention |
|-----|----------|-----------|
| app.log | weekly,50MB | 0 |
| error.log | weekly,50MB | 0 |

- `weekly,50MB` = rotate on weekly OR 50MB, whichever comes first
- `logging.retention: 0` (default) keeps no old logs: a rotated file is deleted at once

## Boolean Handling

**Every boolean is read through one helper pair (`env.truthy` and its falsey counterpart), case-insensitive and trimmed.**

| Truthy | Falsey |
|--------|--------|
| `1`, `y`, `t`, `yes`, `true`, `on`, `ok`, `okay`, `enable`, `enabled`, `yep`, `yup`, `yeah`, `ja`, `aye`, `si`, `oui`, `da`, `hai`, `affirmative`, `accept`, `allow`, `grant`, `agree`, `approve`, `confirm`, `permit`, `include`, `active`, `sure`, `totally`, `always` | `0`, `n`, `f`, `no`, `false`, `off`, `disable`, `disabled`, `nope`, `nah`, `nay`, `nee`, `nix`, `nein`, `non`, `niet`, `iie`, `lie`, `negative`, `reject`, `block`, `revoke`, `deny`, `disagree`, `decline`, `cancel`, `forbid`, `exclude`, `inactive`, `noway`, `never`, `none` |

- Empty or unset uses the default. An unrecognized configuration value is warned once and ignored; unrecognized input from a user is an error.
- `NO_COLOR` is a standard non-empty sentinel, not a boolean setting: follow the non-empty rule in "NO_COLOR Support" and do not pass it through the truthy/falsey helpers.
- **Never hardcode a boolean:** every boolean that is read (configuration, environment, flag, form field, cookie, query, prompt reply) goes through these truthy/falsey words; never compare it with a literal `yes`, `no`, `1`, `0`, `true`, `false` or `on`.
- **`ask` is neither truthy nor falsey:** it means ask the user. A setting that offers `ask` beside the boolean words prompts, and the reply is parsed with these words; an empty reply takes the prompt's default and any other unrecognized reply asks again. Where nobody can be asked (no TTY, a service, a non-interactive run) the prompt's default applies. On a setting that does not offer it, `ask` is an invalid value.

## Standard CLI Flags

### Universal Flags (ALL Binaries)

| Flag | Short | Values | Description |
|------|-------|--------|-------------|
| `--help` | `-h` | — | Show help and exit 0 |
| `--version` | `-v` | — | Show version and exit 0 |
| `--debug` | — | — | Enable debug output |
| `--color` | — | `auto` (default) / `on` / `off` (any truthy/falsey value) | ANSI output — `auto`: TTY detection; `on`: force ANSI (including under `TERM=dumb`, never under a non-empty `NO_COLOR`); `off`: disable ANSI and emojis |
| `--shell` | — | `completions` / `init` [SHELL] | Print the completion script or the init command and exit 0 (every binary with a CLI surface; "Shell Completions (Built-in)") |

- `--color auto` and `--color=auto` (space and `=` forms) must both work — `clap` handles this natively; no extra parsing needed.
- **No escalation** — `--help` and `--version` must never be gated behind privilege checks; never call `nix::unistd::getuid()` or any capability check before help/version output.

## Output Rules

- Automatic ANSI color and emoji output requires stdout to be a TTY. A non-empty `NO_COLOR` disables all ANSI color and emoji output, and nothing overrides it (no flag and no setting).
- `--color=off` always disables ANSI color and emojis. `--color=on` explicitly forces ANSI color and is the only override for `TERM=dumb`; it does not enable emojis or override other plain-output restrictions.
- `TERM=dumb` disables automatic and configured color and all emoji output. Explicit `--color=on` may force ANSI sequences, but configured color and emoji settings cannot override `TERM=dumb`.
- Respect non-TTY stdout/stderr for automatic output; explicit output flags may force ANSI only.
- Provide machine-readable output when the app advertises it (`--json`, `--plain`, etc.)
- Help/version output must show the **actual invoked binary name**
- **No escalation** — help at every level (main, subcommand, nested) must never call `sudo`, require root/admin, or check privilege state; exit immediately with the help text.

## Feedback and Input Controls

These apply to the GUI and, where the control exists there, the TUI.

### Toast, Snackbar, Banner or Modal

| Use | When | Examples |
|-----|------|----------|
| **Toast** | A short confirmation or notice that needs nothing from the user; it disappears by itself | "Settings saved", "Copied", "Connected to {name}" |
| **Snackbar** | The same kind of message when ONE optional action helps; bottom of the screen, one at a time, and ignoring it is safe | "Item deleted · Undo", "Upload failed · Retry", "Message archived · View" |
| **Banner or status indicator** | A state that lasts; it stays until the state ends | "Disconnected, reconnecting", "Offline", "Update available" |
| **Modal** | The user must decide or type something before going on, or the action cannot be undone | "Delete this database? This cannot be undone", unsaved changes on close |

A message that matters after it disappears is never only a toast or snackbar; an error on a form field is shown at the field.

**Clearing an input:** every text input, search box and text area that holds user text offers a clear (×) control, shown only while it holds a value and never on a read-only or disabled field. It sits in space reserved for it inside the field's edge, so it never covers the text, the caret or a selection, and never collides with another control of the field (reveal password, copy). It is reachable by keyboard, has an accessible label, returns focus to the field and triggers the same change handling as typing.

**A button never covers content:** a copy button (code block, token, read-only field) or any other button gets its own space, reserved padding or a place beside the content, so text is never under it at any width, zoom or text length, and selecting and copying by hand always works.

---

## Human-Readable Values (User-Facing Output)

**Every value shown on a user-facing surface — GUI windows and dialogs, TUI screens, and pretty CLI output — MUST be human-readable. Raw machine values belong to machine-readable output (`--json`, `--plain`) and log files only.**

| Kind | Rule | Examples |
|------|------|----------|
| **Durations** | Largest fitting unit, at most two units, correct singular/plural: <60 s → seconds · ≥60 s → minutes · ≥60 min → hours · ≥24 h → days | `1 second` · `45 seconds` · `3 minutes` · `2 minutes 5 seconds` · `2 hours` · `1 hour 30 minutes` · `3 days 4 hours` |
| **Sizes** | 1024 boundaries, full unit names, singular/plural, at most one decimal (drop `.0`): bytes → kilobytes → megabytes → gigabytes → terabytes | `1 byte` · `512 bytes` · `1 kilobyte` · `2.5 megabytes` · `5 gigabytes` · `1.2 terabytes` |
| **Counts** | Locale-aware thousands separators | `12,847` |
| **Timestamps** | English uses %B %d, %Y at %H:%M:%S %Z in this language's formatter syntax; each locale supplies its own `format.datetime`, month names and digits, in the local zone | `January 05, 2026 at 14:03:07 UTC` |

| Rule | Detail |
|------|--------|
| **Shared helpers** | One implementation: `format::duration()` / `format::size()` / `format::count()` in the shared/common formatting module — never per-surface ad-hoc formatting |
| **i18n** | Unit names use plurals.format.seconds with the locale's CLDR categories (Localization and Translation); never flat _one / _other keys or hardcoded English unit strings |
| **Raw value preserved** | GUI/TUI surfaces MAY carry the machine value in a tooltip or detail view; the visible text is always the human form |
| **Machine surfaces unchanged** | `--json`/`--plain` output and log files keep raw base units (seconds, bytes) — formatting is a presentation concern only |


### Localization and Translation

Standalone applications own this localization contract, defined completely in this template. Every user-facing string in GUI, TUI, CLI, help, accessibility labels and notifications is translated. Machine-readable output keeps stable field names and machine values; logs keep stable event identifiers and machine timestamps.

| Rule | Contract |
|------|----------|
| **Shipped locales** | Ship en, es, fr, de, it and ar in every application. An additional language requires its locale file, registry metadata (language code, native name, text direction and CLDR plural categories), a complete translation, and its README language-list entry in the same change. |
| **Catalog location and shape** | Store one UTF-8 JSON catalog per language at src/common/i18n/locales/{lang}.json. Each catalog has meta fields language, name, native_name, direction and version, then stable dotted message-key objects such as common.save, errors.invalid_input, format.datetime and plurals.items. en.json defines the message-key set; every catalog has the same message keys and the same named interpolation variables. |
| **Plural messages** | Put counted messages under plurals.{name} as objects keyed by CLDR category; never use flat keys such as seconds_one and seconds_other. English and German use one/other; Spanish, French and Italian use one/many/other; Arabic uses zero/one/two/few/many/other. other is required; zero may be added for an explicit zero-count message. Every category required by that locale is present, and every non-count placeholder is identical across categories and locales. Example: plurals.items.one = "{count} item", plurals.items.other = "{count} items"; Arabic supplies all six categories. |
| **Date and time** | Every locale defines format.date, format.time and format.datetime using the formatter syntax of the selected Rust date/time library. The project's SPEC.md records that library and its syntax as implementation choices; IDEA.md records only the user-visible date/time behavior. Locale files supply the localized layout, month names, digits and day-period words; app output uses the user's local time zone (TZ when valid, otherwise the operating-system zone). Machine-readable timestamps remain RFC 3339 UTC. |
| **Log event identifiers** | Each stable operational event has an `event_id` field with a fixed, lowercase, dot-separated identifier such as `config.load_failed` or `auth.login_rejected`. Define identifiers once in the shared logging module or its event catalog; do not derive them from message text, user input or localized strings, and do not reuse an identifier for a different event. Include the identifier on startup/shutdown, configuration, security, and persistent-state events; ordinary diagnostic traces need no identifier. |
| **Translation changes** | Add, change or remove a message in en.json and update the same key in every shipped locale in that change. Translate the meaning rather than copying English wording; preserve named placeholders and required plural categories. A missing key is a validation failure, not a user-visible key name or silent empty string. |

~~~json
{
  "meta": {
    "language": "en",
    "name": "English",
    "native_name": "English",
    "direction": "ltr",
    "version": "1.0.0"
  },
  "format": {
    "date": "%m/%d/%Y",
    "time": "%-I:%M %p",
    "datetime": "%B %d, %Y at %H:%M:%S %Z"
  },
  "plurals": {
    "items": {
      "one": "{count} item",
      "other": "{count} items"
    }
  }
}
~~~

English uses the long form in `format.datetime` (`January 02, 2026 at 14:03:07 UTC`) and the short form in `format.date` (`01/02/2026`).

### Translating

When adding or changing user-facing copy, update every locale catalog in the same change. Reviewers check that the translation preserves meaning, placeholders, plural categories, accessibility labels and date/time layout. A native-speaker review is welcome and does not block a change; the application test gate validates locale-file presence, message-key parity, placeholder parity and required CLDR categories.

## NO_COLOR Support

When `NO_COLOR` is set and non-empty, disable all ANSI color and emoji output: plain text, and nothing overrides it, not `--color=on` and not `terminal.color`/`terminal.emoji`. `TERM=dumb` still blocks configured color; while `NO_COLOR` is unset, only `--color=on` overrides it. `--color` takes `auto` or any truthy/falsey value (`on`/`off`, `yes`/`no`, `1`/`0`), as `--color=value` or `--color value`. `--color=off` always wins. If the TUI depends on richer formatting, fall back to CLI/plain output instead of forcing a degraded pseudo-TUI.

| Condition | GUI | TUI | CLI |
|-----------|-----|-----|-----|
| local desktop with display | allowed | fallback | fallback |
| SSH with TTY | no auto-GUI | allowed if terminal capable | fallback |
| `TERM=dumb` | no auto-GUI | avoid | use CLI |
| `NO_COLOR` non-empty | GUI unaffected unless project says otherwise | avoid color-dependent TUI | prefer CLI/plain |
| stdout piped | avoid GUI | avoid TUI | use CLI |

### Color Enablement Precedence

```rust
/// Return true if color output should be used
pub fn color_enabled(force_color: Option<bool>) -> bool {
    // A non-empty NO_COLOR disables all color; nothing overrides it.
    if std::env::var("NO_COLOR").map(|v| !v.is_empty()).unwrap_or(false) {
        return false;
    }
    if force_color == Some(false) {
        return false;
    }
    // TERM=dumb blocks configured and automatic color; an explicit --color=on is the sole override.
    if std::env::var("TERM").map(|v| v == "dumb").unwrap_or(false) {
        return force_color == Some(true);
    }
    if let Some(forced) = force_color {
        return forced;
    }
    if let Some(cfg) = get_config() {
        if cfg.terminal.color_set {
            return cfg.terminal.color;
        }
    }
    if std::env::var("NO_COLOR").map(|v| !v.is_empty()).unwrap_or(false) {
        return false;
    }
    atty::is(atty::Stream::Stdout)
}
```

CLI and TUI output MUST gate on `color_enabled(force_color)`, where
`force_color` is the parsed `--color=on|off` override or `None` for `auto` —
never a separate ad hoc `NO_COLOR` check. `ratatui`/`crossterm` do NOT
auto-detect `NO_COLOR` — check the resolved `color_enabled` result before
constructing styles and fall back to `Style::default()` (no `fg`/`bg`) when
it returns `false`. Raw ANSI escapes in the CLI path must use the same
resolved result.

## Project Commands

**The binary's own commands, such as `{project_name} search` or `{project_name} --dir {dir} restore {backup}`, exist only when `IDEA.md` declares them.** They are declared under `## Business logic`; a project with no commands has no section. The AI never invents, renames or removes one.

```markdown
### Commands

| Command | Arguments | Flags | Description |
|---------|-----------|-------|-------------|
| `search` | `<query>` | `--limit {n}=20` | Search the entries |
| `ls` | `[path]` | `--sort {name\|size}=name` | List entries |
| `remote add` | `<name> <url>` | `--force` | Add a remote |
| `restore` | `<backup>` | - | Restore a backup |

### Global flags

| Flag | Value | Default | Config key | Description |
|------|-------|---------|------------|-------------|
| `--dir` | `{dir}` | current directory | `defaults.dir` | Work in this directory |
```

| Part | Rule |
|------|------|
| **Command** | Lowercase words with hyphens; a space makes a nested command (`remote add`). No aliases unless the table lists them |
| **Arguments** | `<name>` is required, `[name]` is optional, `...` after the name takes several; `--` ends flag parsing |
| **Flags** | Long form only (`--name value` and `--name=value`); `{a\|b}` lists the allowed values; `=x` is the default; a flag with no value is boolean and takes every truthy and falsey value |
| **Global flags** | Declared by the project, valid before or after the command. A flag with a stored default names its config key, `defaults.{flag}` |
| **Built-in names** | No project command or flag reuses a built-in name. The universal flags keep their meaning and are never redefined. |
| **Order** | `{project_name} [global flags] [command [command flags] [arguments]]`; with no command the binary behaves as this specification says for no arguments |
| **Errors** | An unknown command or flag, a missing argument or a bad value is a usage error: the message names it, shows the command's help and exits `2`. A failed command exits `1` |
| **Help** | `--help` lists the commands with their descriptions; `{command} --help` shows that command's arguments, flags and defaults, and never needs privileges |
| **Completion and man page** | Every command and flag is in the shell completions and the man page |
| **Text** | Descriptions and messages use translation keys; command and flag names are never translated |
| **Output** | Follows the color, `NO_COLOR` and TTY rules; machine-readable output goes to stdout and messages to stderr |
| **Implementation** | `clap`, never hand-rolled parsing; each command is one handler that calls the same service code the GUI and TUI use, never a second implementation |
| **Tests** | Each command has tests for success, a usage error and a failure, and for `--help` |

## Theme System (GUI / TUI / CLI)

**Default: dark. Always.** Every GUI and TUI supports three modes:

| Mode | Behaviour |
|------|-----------|
| `dark` | Dark background, light text — the default |
| `light` | Light background, dark text |
| `auto` | Follows the OS preference |

Rules:

- The mode is the config key `theme` (`dark` default, `light`, `auto`) in the user config file. The GUI/TUI settings screen has one theme control that cycles dark, light, auto and writes the key. There is no `--theme` flag: the standard flag set (see "Standard CLI Flags") is unchanged, and `--color` controls color output only (`auto`/`yes`/`no`), never light versus dark.
- The user's choice always wins over OS detection and persists across restarts.
- `auto` resolves through OS theme detection (see "Theme detection") and re-resolves on live OS changes without a restart where the OS API supports it. Where no preference can be read (most terminals, BSD without a GUI), `auto` resolves to dark.
- The mode is resolved once into a single `Theme` value that is passed down the UI tree. Widgets never read the OS theme and never hold color values themselves.
- Automatic color is disabled by non-empty `NO_COLOR`, `TERM=dumb`, or non-TTY stdout. `--color=off` always disables color; `--color=on` forces ANSI, including under `TERM=dumb` (never under a non-empty `NO_COLOR`); configured `terminal.color: true` applies only while `NO_COLOR` is unset and never overrides `TERM=dumb`; nothing overrides a non-empty `NO_COLOR`. These output choices never change the stored `theme` setting.
- Colors come only from the design tokens (`~/.claude/memory/ui_ux_conventions.md` → Design Token System) and only in the pre-checked token pairings (WCAG 2.1 AA, 4.5:1 minimum). The OS or toolkit high-contrast mode is honored where it exposes one.

### Theme struct (GUI and true-color TUI)

```rust
// Theme is built once from the design tokens for the resolved mode and passed through the UI tree.
// It is the only place hex values live; widgets read fields, never literals.
pub struct Theme {
    pub bg: Color, pub bg_subtle: Color, pub bg_elevated: Color,
    pub bg_overlay: Color, pub bg_inset: Color,
    pub fg: Color, pub fg_muted: Color, pub fg_subtle: Color,
    pub fg_disabled: Color, pub fg_on_accent: Color, pub fg_link: Color,
    pub border_subtle: Color, pub border: Color, pub border_strong: Color,
    pub accent: Color, pub accent_hover: Color, pub accent_pressed: Color,
    pub accent_subtle: Color, pub accent_fg: Color,
    pub success: StatusColors, pub warning: StatusColors,
    pub error: StatusColors, pub info: StatusColors,
}

// StatusColors carries the three token roles every status color needs.
pub struct StatusColors { pub fg: Color, pub bg: Color, pub border: Color }
```

How each surface uses it:

- **GUI:** the toolkit theme is built from the resolved `Theme`, never from the toolkit's own OS-driven default; the accent and the light/dark mode come from the resolved mode.
- **Screen readers, GUI mode (interim rule):** a GUI toolkit without a platform accessibility adapter (UI Automation, AT-SPI2, NSAccessibility) cannot expose its widgets to a screen reader, so the GUI is never the only way to do anything: every GUI and TUI function also exists as a CLI command, whose plain line-oriented output is the screen-reader path (the full-screen TUI is not), the help says so, and the GUI is never forced on a user. A toolkit that ships its adapters meets the full screen-reader requirement and this bullet is removed.
- **TUI:** true-color terminals (`COLORTERM` = `truecolor` or `24bit`) use the `Theme`; any other terminal uses the 16-color ANSI mapping below. Plain CLI output uses the ANSI mapping only.

## Color Palette (TUI/CLI)

**This is a single native binary — there is no Web CSS palette. Hex values exist only in the `Theme` built from the design tokens; 16-color terminals and CLI output map the same roles to ANSI indices instead:**

| Role | Dark ANSI | Light ANSI |
|------|-----------|------------|
| `foreground` | `BrightWhite` | `Black` |
| `muted` | `White` | `DarkGray` |
| `subtle` / `disabled` | `BrightBlack` | `BrightBlack` |
| `on_accent` | `Black` | `White` |
| `primary` / `accent` | `BrightMagenta` | `Blue` |
| `secondary` / `success` | `BrightGreen` | `Green` |
| `warning` | `BrightYellow` | `Yellow` |
| `error` | `BrightRed` | `Red` |
| `info` | `BrightBlue` | `Blue` |

```rust
// TerminalPalette holds ANSI 16-color indices (0-15) for TUI/CLI.
// ratatui::style::Color::Indexed() and the ESC[38;5;{n}m escape both
// accept these indices directly.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TerminalPalette {
    pub foreground: String,
    pub muted: String,
    pub subtle: String,
    pub disabled: String,
    pub on_accent: String,
    pub primary: String,
    pub success: String,
    pub warning: String,
    pub error: String,
    pub info: String,
    pub border: String,
}

pub fn terminal_palette_dark() -> TerminalPalette {
    TerminalPalette {
        foreground: "15".into(), muted: "7".into(), subtle: "8".into(),
        disabled: "8".into(), on_accent: "0".into(), primary: "13".into(),
        success: "10".into(), warning: "11".into(), error: "9".into(),
        info: "12".into(), border: "13".into(),
    }
}

pub fn terminal_palette_light() -> TerminalPalette {
    TerminalPalette {
        foreground: "0".into(), muted: "8".into(), subtle: "8".into(),
        disabled: "8".into(), on_accent: "15".into(), primary: "4".into(),
        success: "2".into(), warning: "3".into(), error: "1".into(),
        info: "4".into(), border: "4".into(),
    }
}
```

---

## Reuse Before Creating

**Before writing new code for anything — a function, a variable/constant, or a UI component/style — check whether an equivalent already exists in the project and reuse or extend it. Only create something new when nothing existing covers the need.** This is a general project-wide rule; it governs every artifact type and is not restricted to any one feature.

### Functions

Before writing a new function, search for an existing one with the same or similar behavior — in the same module, in `helpers.rs`, in existing handlers/validators/detection logic (e.g. the UI-mode detection and theme-detection functions above) — and call or extend it instead of re-implementing the logic. Two near-identical functions that differ only in a hardcoded value are a sign the existing function should take that value as a parameter instead of being copy-pasted.

### Variables & Constants

Before adding a new constant or config key, check existing constants/enum variants (e.g. `UiMode::Tui`/`UiMode::Gui`/`UiMode::Cli`) and the config schema for one that already means the same thing. Two names for the same underlying value is a bug waiting to happen, not two separate settings.

### Components

Before building a new TUI view, GUI widget, or CLI output helper, check for an existing one and reuse or extend it instead of building a near-duplicate with a different name.

### Styling (TUI/CLI/GUI — not CSS)

**This is a single native binary — there is no Web CSS to reuse.** Styling reuse instead means: never invent a second color palette, a second set of semantic role names, or a second theme-detection mechanism alongside the ones already defined above.

- **TUI/CLI:** always style through the existing `Theme` (true-color) or `TerminalPalette` struct (16-color/CLI) and its semantic fields (`foreground`, `muted`, `subtle`, `disabled`, `on_accent`, `primary`, `success`, `warning`, `error`, `info`, `border`) and the existing `terminal_palette_dark()`/`terminal_palette_light()` functions — never a new hardcoded ANSI index or a second palette struct. New TUI/CLI output reuses `ratatui::style::Color::Indexed()` built from the palette; a genuinely new style still derives from a `TerminalPalette` field, never a literal color value.
- **GUI:** never invent a custom color palette or a literal hex value at a widget call site: read the `Theme` passed down the UI tree (hex values live only in the `Theme` built from the design tokens, see Theme System above). A genuinely new semantic color is added to the token-built `Theme`, not inlined.

```rust
// CORRECT — new TUI element styled from the existing palette, no new
// hardcoded ANSI index or duplicate palette struct
let style = Style::default().fg(Color::Indexed(palette.warning.parse().unwrap()));
```

```rust
// WRONG — hardcodes a new ANSI index instead of reusing the existing
// TerminalPalette.warning field
let style = Style::default().fg(Color::Indexed(11));
```

This rule governs the entire spec — it is not restricted to the Color Palette section, and it is not restricted to whatever the reader might assume is the "main" UI surface (TUI vs. GUI vs. CLI). Every section describing a function, variable, or UI surface inherits this rule automatically; sections do not need to restate it.

---

# PART 8: TESTING, QUALITY, AND DEBUGGING

## Required Quality Gates

All gates execute inside the project Docker container (PART 5 → "Docker Rule"). The "Logical Command" column shows the cargo invocation; the actual command is Docker-wrapped.

| Gate | Logical Command | Wrapped Form (example) |
|------|-----------------|------------------------|
| Formatting | `cargo fmt --all --check` | `$(CARGO_DOCKER) cargo fmt --all --check` |
| Linting | `cargo clippy --workspace --all-targets --all-features -- -D warnings` | `$(CARGO_DOCKER) cargo clippy …` |
| Tests | `cargo test --workspace --all-features` | `$(CARGO_DOCKER) cargo test …` |
| Docs | `cargo doc --workspace --no-deps` | `$(CARGO_DOCKER) cargo doc …` |
| Vulnerability scan | `cargo audit` | `$(CARGO_DOCKER) cargo audit` |
| Licenses + advisories + bans + sources | `cargo deny check licenses advisories bans sources` | `$(CARGO_DOCKER) cargo deny check …` |
| Attribution drift | `cargo about generate --all-features about.hbs` (output diffed against the GENERATED region of `LICENSE.md`) | see PART 10 → "Suggested CI Steps" |
| Coverage | `cargo tarpaulin --workspace --all-features --fail-under …` | see "Coverage Gate" below |
| GUI smoke (X11) | `cargo run -- --ui gui` against an X11 socket | see PART 5 → "X11 and Wayland Forwarding" |
| GUI smoke (Wayland) | `cargo run -- --ui gui` against a Wayland socket | see PART 5 → "X11 and Wayland Forwarding" |

## Coverage Gate

`ci.yml` MUST enforce a minimum test coverage threshold. The threshold is declared in `IDEA.md ## Project variables` (`coverage_minimum: 75`). If `IDEA.md` does not specify a value, the **default is 60%**. The `test:` Makefile target already enforces a hardcoded 60% floor (PART 6 → "Build Metadata"); when `IDEA.md` declares a different threshold, update that hardcoded value to match — the Makefile check and the CI gate below must never disagree.

- Use `cargo tarpaulin` (preferred for Linux musl) or `cargo llvm-cov` (works on more targets) — both pre-installed in `casjaysdev/rust:latest`
- CI MUST fail when coverage drops below the threshold; a passing build with uncovered code is a silent regression
- Coverage is computed against `cargo test --workspace --all-features` output, run inside the toolchain image

```bash
# Example (Docker-wrapped) — fails if total coverage < threshold
THRESHOLD="${COVERAGE_MIN:-60}"
docker run --rm \
  --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
  -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
  cargo tarpaulin --workspace --all-features --fail-under "$THRESHOLD"
```

## Testing Rules

- Core business logic must have unit tests
- Integration tests go in `tests/`
- UI-specific code should keep as much logic as possible outside the UI layer so it is unit-testable
- GUI/TUI smoke tests are required when those surfaces exist
- Snapshot/golden tests are allowed for stable text output and rendering state, but must be intentionally reviewed
- Fixes must include a test when the behavior is testable
- Timestamp and Unix-time conversion tests MUST use 64-bit values and cover epoch seconds `2147483647`, `2147483648`, `2208988800`, and `253402207200`; verify parsing, formatting, and serialization preserve each value. These unit tests run in the normal test gate.

## Spec-Driven Tests (What the Tests Must Catch)

**Tests are written from this spec, so every violation of the spec fails a test.** "The tests pass" must mean "the project does what the spec says".

| Spec element | Required test |
|--------------|---------------|
| Ordered sequence (startup and shutdown, first-run steps) | Assert the order, not only the end state. Example: the spec orders loading the settings before the UI reads them; a start that reads first fails the test. A unit test records the named steps with fakes; the integration or instrumented test confirms the real result |
| Checklist item (`□`, `- [ ]`) that describes observable behavior | One test per item that fails when the item is violated; an item no test can observe (wording, documentation) is checked in review |
| MUST / NEVER rule | A positive and a negative test (a POST-only action rejects any other method; a value that must never be logged never appears in the log) |
| Defined error, status, exit code or message | A test that triggers it and asserts the exact code and message |
| Default value and limit | A zero-config test asserting the default, and tests at, below and above each limit |
| Every UI state (loading, empty, error, success, disabled, degraded) | A test that puts the app in that state and asserts what the user sees |

- Each test is named after the spec rule it proves (for example `startup_migrates_settings_before_ui`), so a failure points at the rule
- Ordered steps are observable: the code runs an ordered sequence through named steps that a unit test can record, never one opaque function
- A spec rule that cannot be tested as written is a spec defect: record it in `TODO.AI.md`; never guess
- A failing test is fixed by fixing the code; a test is never skipped, deleted or loosened to make a change pass

## Debug Rules

- Release builds default to user-friendly error messages
- Debug/development mode may include verbose logs and backtraces
- Do not expose sensitive data in logs
- Panic/backtrace behavior must be intentional and documented
- GUI/TUI debug tooling must not leak into normal production UX by default

**Output streams and exit codes (MUST):** data and requested output go to stdout; every error message, usage error, warning and `SKIP:` reason goes to stderr, never stdout, and every non-zero exit is preceded by one line on stderr saying what failed. Exit codes follow one standard set: `0` success (`--help`, `--version`, a graceful shutdown included) · `1` general/runtime error (includes a recovered panic and a failed check) · `2` usage error (bad flags/args, matches Go's own `flag` package and Rust's `clap`) · `65` bad input data (`EX_DATAERR`) · `66` input or resource not found (`EX_NOINPUT`) · `69` a required service or capability is unavailable (`EX_UNAVAILABLE`) · `74` I/O error (`EX_IOERR`) · `75` temporary failure (`EX_TEMPFAIL`) · `77` permission denied or authentication failed (`EX_NOPERM`) · `78` invalid configuration (`EX_CONFIG`). `126`, `127` and `128+n` belong to the shell and are never returned on purpose. Use the most specific code and document every code above `2` in `--help`; never invent another one.

**Panic messaging under `panic = "abort"` (MUST):** this template's release profile sets `panic = "abort"` (see Build Rules) — correct for a short-lived CLI/GUI/TUI binary, but it means a panic terminates the process immediately via `abort()` and CANNOT be caught/continued with `catch_unwind`. To still avoid a raw Rust backtrace reaching a normal user, install a custom panic hook at the top of `main()` that prints a clean, user-facing message before the unavoidable abort happens:

```rust
fn main() -> std::process::ExitCode {
    std::panic::set_hook(Box::new(|info| {
        if debug_mode() {
            eprintln!("panic: {info}\n\n{}", std::backtrace::Backtrace::force_capture());
        } else {
            eprintln!("error: {info}");
        }
    }));
    run()
}
```

Note the process still terminates via the platform's abort signal (exit code `134`/`SIGABRT` on Unix, not a controlled `1`) once the hook returns — the hook only controls what's printed, not the final exit code. Do not rely on this path for expected/recoverable errors; return `Result` from fallible functions and map errors to `ExitCode::from(1)` in `main()` instead of panicking for anything the program can reasonably anticipate.

**Signal handling outside daemon mode (MUST):** a plain CLI/GUI/TUI binary (i.e., not running in PART 14's RFC daemon mode) MUST still install a `Ctrl+C`/`SIGTERM` handler (via `tokio::signal::ctrl_c()` for async binaries, or the `ctrlc` crate for sync ones) around its main operation so an interrupt during a long-running command (a download, a build, an IPC session) triggers cleanup (temp files, open IPC sockets/handles, partial output) before exiting `1` — never leave the process to terminate mid-write via the platform default. Daemon mode's own richer signal contract (SIGHUP reload, graceful drain) is defined separately in PART 14 and takes precedence when that mode is active.

## Directory Naming

**Plural** — all directories use plural names (`handlers/`, `models/`, `routes/`, `utils/`). Rust module directories follow the same rule — `src/handlers/mod.rs` not `src/handler/mod.rs`. Tooling dirs are also plural (`scripts/`, `tests/`, `completions/`). Fixed exceptions, as in the layouts: a directory named for one subsystem or surface keeps its singular name (`app/`, `cli/`, `client/`, `config/`, `gui/`, `platform/`, `server/`, `tui/`, `ui/`, `vendor/` and the like); a directory that holds many items of one kind is plural.

## Performance Rules

- Optimize based on measured behavior, not guesses
- Scale caches/worker counts from runtime capabilities when relevant
- Keep minimal-system defaults sensible
- Avoid unnecessary allocations and duplicate state copies in hot paths
- Never spawn unbounded tasks/threads — always cap with a semaphore, worker pool, or cancellation

---

# PART 9: SECURITY & PRIVACY

## Security-First Design

- Least privilege by default
- Per-user storage by default
- Explicit consent for networked, destructive, or privileged operations
- Validate all untrusted input
- Prefer safe Rust and audited crates
- Use `rustls` for TLS. On macOS and Windows, the platform-native TLS APIs (`security-framework` on Apple, Schannel via `windows`/`windows-sys` on Windows) are also acceptable since they reach the OS through Apple frameworks / Windows system DLLs that are already in our allowed runtime set. On Linux/BSD, do **not** fall back to GnuTLS or system OpenSSL — they would require a `*-sys` exception per PART 0, and `rustls` covers the use case
- **Post-quantum key exchange:** use the `rustls` `aws-lc-rs` provider for every listener and outbound client. Install the provider explicitly once at startup with `rustls::crypto::aws_lc_rs::default_provider().install_default()`; its default key-exchange list puts `X25519MLKEM768` ahead of the classical groups, so do not configure the obsolete `prefer-post-quantum` feature or replace that provider list. The `ring` provider is supported but has no ML-KEM group. `aws-lc-rs` (pre-granted above) vendors C, which is allowed because every release target still passes the static check. Every crate that brings its own TLS uses the same provider (`reqwest` 0.12 with `rustls-tls-webpki-roots-no-provider`, or `ureq` with `rustls-no-provider` and an `Agent` configured for AWS-LC, as the HTTP client row says), so `cargo tree -i ring` prints nothing. Symmetric keys and hash outputs are 256-bit (AES-256-GCM, SHA-256), which keeps about 128 bits against a quantum attacker, so they stay and no 128-bit key is used for anything that must last. A stored or signed object names its algorithm so it can change later, and a post-quantum algorithm is used as a hybrid with the classical one. A negotiation test runs an isolated TLS client/server handshake: when both peers offer `X25519MLKEM768`, assert that group was negotiated; when the peer offers only classical groups, assert the handshake succeeds with a classical group. The release static-link check is separate and runs on each release artifact.
- Use `secrecy` for in-memory secret handling
- For OS-level secret storage, use pure-Rust crates that speak the platform protocol directly: `secret-service` (Linux/BSD freedesktop Secret Service over D-Bus), the `security-framework` Rust binding to Apple frameworks (counts as an Apple-frameworks dependency, not third-party C), and the `windows` / `windows-sys` crates for Windows DPAPI / Credential Manager. Do **not** link to `libsecret` / `libgnome-keyring` / `kwallet` directly — those would be `*-sys` C deps and would need an IDEA.md exception per PART 0 → "Rust-Only Application"

## Secrets and Sensitive Data

- Never log raw secrets
- Redact tokens, passwords, API keys, auth headers, and personal data from logs and diagnostics; access logs are the one exception for personal data: they record the fields of their format, client IP, Referer and User-Agent included
- Config files containing secrets must use restrictive permissions
- Export/import features must clearly label sensitive content

## Update / Download Safety

If the app downloads updates or remote content:

- require explicit user intent or documented auto-update policy
- verify integrity/signatures where supported
- never run downloaded code implicitly
- document trust assumptions in IDEA.md

Plugin downloads are an additional case and apply only when IDEA.md defines a hardened plugin contract per PART 0 → "Single Static Binary"; the four rules above apply to them as well.

## Dependency Governance

- Keep dependencies minimal
- Remove unused crates promptly
- **Renovate is the only supported dependency-update tool** — covers Cargo deps, GitHub Actions SHAs, and Docker image digests from a single `renovate.json` at the repo root. Works on GitHub, GitLab, Gitea, Forgejo, and Jenkins.
- **Dependabot is forbidden** — GitHub-only, duplicates Renovate's work on GitHub, and cannot serve the other four providers. Never enable both.
- Public repos MUST ship `renovate.json` so Cargo / Actions / Docker updates land as PRs automatically; Renovate uses `pinDigests: true` to keep all `uses:` lines pinned to immutable SHAs
- Renovate only updates the SHA; the **runtime-still-supported** verification (e.g., node24 vs deprecated runtimes) remains a manual check on every SHA bump (PART 10 → "Third-party Action Pinning")
- Security advisories are blockers until triaged
- Run `cargo audit` as part of CI to catch known vulnerabilities
- **Reviewed advisory exception:** an advisory with no fixed release reachable through a crate this document requires is listed in `deny.toml` `[advisories] ignore` and `.cargo/audit.toml` with its ID, the reason, the crate that pulls it in and a review date at most 180 days ahead; an expired date fails the gate. Known case: RUSTSEC-2026-0724 through `accesskit_unix` (`zbus` 5, no AccessKit release on `zbus` 6 yet: upstream issue 927) is listed only while `cargo tree -i zbus@5` shows no other path to it

## Telemetry Rule

No hidden telemetry. Any analytics, crash reporting, or update pings must be documented and controllable.

---

# PART 10: CI/CD, RELEASES, AND AUTOMATION

## CI/CD Rules

**A run never wastes build time:** every job sets a time limit (`timeout-minutes`, GitLab `timeout`, Jenkins `timeout`), so a hung step ends the run instead of holding a runner until the provider gives up. The limit is sized to what the job does, about twice its normal duration (a multi-architecture image build, a cold compile or a database suite can legitimately take hours); a job that legitimately needs longer raises its limit, never removes it. The cheap gates (format, lint, secret scan, vulnerability check) finish before any long build or publish starts.

| Rule | Description |
|------|-------------|
| Run history cleanup | After a successful run, the AI has standing permission to delete every older completed failed run and its logs for the same workflow and ref, without asking. If no successful run exists for that workflow/ref, retain failures for diagnosis. Preserve running and successful runs, tags, releases and published artifacts. The provider is the one `git remote get-url origin` names (GitHub, Gitea, Forgejo, GitLab and so on); use existing authenticated access to it only; never add credentials, secrets or permissions. Artifact retention remains separate. |
| **Container-written files** | A CI step or script that mounts a host directory into a container leaves it removable by the user that cleans it: the container runs as that user (`--user "$(id -u):$(id -g)"`), or, when it must run as root or the service account, it removes or `chown`s the files back from inside a container before it exits (in the cleanup trap). A cleanup that cannot delete is a defect, never hidden with `\|\| true`. |
| **Scripts CI calls** | A script that both a developer and CI run starts a toolchain container only when it is not already in one: inside a container (`/.dockerenv`, `/run/.containerenv` or `$container`) that has the tool on `PATH` it runs the tool directly, because a job container has no Docker client or daemon. A tool found on a bare host or runner never counts. A job that must start containers (image build, image scan, database compatibility) runs on the host runner with no `container:`. |
| **Shell context values** | In GitHub Actions, Gitea Actions and Forgejo Actions, pass every `github.*` value used by a `run:` script through that step's `env:` map and use the shell variable. Never interpolate a context expression directly into shell text. This rule covers `run:` scripts; provider expressions in YAML fields such as `if:`, `with:` and `env:` remain valid. |
| Explicit commands | CI must run explicit `cargo` / `make` commands, not hide core release logic behind undocumented wrappers |
| Least privilege | CI tokens/permissions default to read-only |
| Pinned actions | Third-party actions pinned to full commit SHAs; verify runtime and maintenance status on every SHA update |
| No unsafe fork secrets | Fork PRs do not receive secrets or publish permissions |
| Secret scanning | truffleHog on push, PR and weekly: `verified` and `unknown` block range scans, `verified` blocks full-history scans; exclusions only in `.github/trufflehog-exclude.txt`; doc examples use `{user}:{password}` placeholders (see Secret Scan Job) |
| Version precedence | CI release = pushed tag with a leading `v` or `V` stripped; CI never reads `release.txt`; local Makefile builds = `VERSION` env (user override, AI never sets it) > non-empty `release.txt` > untagged rule (short commit id; outside git the UTC build time `%Y%m%d%H%M`) |
| **Generated text is fully expanded** | Release notes, release names and descriptions, asset names and links, labels and any other text a workflow generates MUST contain real values, never a literal `${VAR}`, `${{ … }}` or a spec placeholder such as `{project_name}`. Shell: build a file with an unquoted heredoc or `printf` (a quoted heredoc is only for text that must stay literal). GitHub/Gitea/Forgejo YAML values use `${{ env.X }}`; shell `${X}` is not expanded there. GitLab keywords outside `script:` (`release:` name, description and assets, `artifacts:paths`) expand only `$VAR` / `${VAR}`, never `${VAR:0:7}` or `${VAR#v}`: compute the value in an upstream job and pass it with a dotenv report. Jenkins: Groovy `"…"` strings interpolate, `'…'` strings do not. Any workflow that builds its own notes or description file runs the guard step below before publishing |
| Site precedence | `site.txt` wins when present |
| Verifiable outputs | Releases publish aggregate `sha256.txt` / `sha512.txt` checksum files and an SBOM (always); provenance/attestation when the platform supports it |
| Single build time source | Every build job — on every provider (GitHub Actions, Gitea/Forgejo, GitLab CI, Jenkins) — captures `BUILD_EPOCH="$(date -u +%s)"` exactly once and exports it to the build environment so `build.rs` embeds it (PART 6). `BUILD_DATE` is never independently captured; where a Docker build needs the OCI `image.created` label, derive it (`date -u -d "@${BUILD_EPOCH}" +%Y-%m-%dT%H:%M:%SZ`) and pass both via `--build-arg BUILD_EPOCH=` / `--build-arg BUILD_DATE=` |
| No Makefile in CI | Workflow `run:` steps invoke explicit commands with all environment variables inlined — never `make {target}`. The Makefile is for local developer convenience only. CI MUST NOT depend on Makefile targets that could drift silently. |
| Portability | Never hardcode a project-specific organization, project name, or official site in workflows. A registry host may use the selected provider default from the platform mapping; registry paths use provider-supplied organization and repository values, and a custom host comes from a project variable. Workflows must keep working after a fork without editing project-specific values. |
| Renovate only | `renovate.json` at repo root is the only supported dependency-update tool — it covers GitHub Actions SHAs, Docker image digests, Cargo deps, and works across all five providers from a single config. Dependabot is **forbidden** (GitHub-only; duplicates Renovate on GitHub; cannot serve the other four providers). |
| `act` pre-commit validation | Before committing any change to `.github/workflows/*.yml`, run `act --list -W {file}` on each changed file. Fix all errors before committing. The `validate-workflows.sh` PreToolUse hook enforces this automatically. |
| Concurrency groups | Every push/PR workflow declares `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true }`. Release workflows also use `cancel-in-progress: true` — a newer tag push supersedes the in-flight release build. |
| Artifact retention | Every `actions/upload-artifact` step sets `retention-days: 7` (or shorter) — no infinite retention of build outputs. |

## Workflow Permissions

Set `contents: read` at the workflow level as the read-only baseline. Grant write permissions only on the specific job that performs the release or publish step — never workflow-wide.

| Permission | Scope | Why |
|------------|-------|-----|
| `contents: read` | All jobs (baseline) | Checkout |
| `contents: write` | Release job only | Create GitHub release, upload assets |
| `packages: write` | Image publish job only | Push images to the registry ("Container Image Publishing") |
| `id-token: write` | Release job only | OIDC token for Sigstore/cosign artifact signing |
| `attestations: write` | Release job only | GitHub artifact attestation (SBOM, provenance) |

```yaml
# Workflow-level: read-only baseline
permissions:
  contents: read

jobs:
  build:
    # Inherits read-only — no overrides needed
    runs-on: ubuntu-26.04
    timeout-minutes: 120
    ...

  release:
    needs: build
    permissions:
      # create GitHub release + upload assets
      contents: write
      # push to ghcr.io
      packages: write
      # OIDC token for cosign signing
      id-token: write
      # GitHub artifact attestations (SBOM, provenance)
      attestations: write
    ...
```

Third-party registry publishing uses repository secrets, not GitHub token permissions (e.g. `CARGO_REGISTRY_TOKEN` for crates.io).

## Third-party Action Pinning

Every external action (`uses: owner/action@...`) MUST be pinned to a full commit SHA — never a mutable tag or branch:

```yaml
# Wrong — tag can silently change or be deleted
- uses: actions/checkout@v4

# Correct — SHA is immutable
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
```

**When updating a pinned SHA**, verify three things:

1. **Action is still maintained** — check the upstream repo is not archived, deprecated, or abandoned
2. **Runtime is still supported** — open the action's `action.yml` at the new SHA and check `runs.using`; if it names a runtime that GitHub has deprecated or scheduled for removal, the action will silently fail after that date. Example: `node20` is removed from GitHub-hosted runners on **2026-09-23** — any action still on `node20` must be updated to a SHA where it has migrated to `node24` — all common `actions/*` and `docker/*` actions have already done so
3. **No supply-chain change** — skim the diff between the old and new SHA; unexpected new dependencies, changed entrypoints, or network calls added to setup steps are red flags

**Renovate** (`renovate.json`) is the only supported dependency update tool — it updates GitHub Actions SHAs, Docker image digests, and Cargo deps across all providers in a single config (see `cicd_conventions.md`). Renovate does not do the runtime verification — that is always a manual check.

### Provider CLIs and Local Runner

**Internet access is available and must be used** — never say "I don't have internet access". Fetch docs, versions, READMEs, and any fact that changes over time rather than guessing from training data.

**User-provided URLs:** always fetch with `\curl -q -LSs {url}` — never WebFetch. WebFetch is for AI-initiated lookups only.

**Tool preference for lookups:** `WebSearch` (open-ended query) → `WebFetch` (known URL, no pipe) → `\curl -q -LSs` (pipe to `jq`/`grep`/file) → provider CLI for provider API ops.

**Provider CLIs** (prefer over raw `curl` when installed):
- `gh` — GitHub (Apache-2.0)
- `glab` — GitLab (MIT)
- `tea` — Gitea and Forgejo (MIT, compatible API)

**`act`** (nektos/act, MIT) — run GitHub Actions locally with `act -j {job}` to verify before pushing. Not a CI replacement — always let real CI run.

## Minimum Public Repo Workflows

Every project ships workflow files for all five CI/CD providers. Same gates, different syntax — no vendor lock-in.

**Workflow creation order — not all workflows carry the same risk:**
1. **Security-only workflows** (secret scan, SHA/digest policy, dependency audit) — no build dependency; safe to add anytime
2. **`ci.yml`, `release.yml`, `beta.yml`, `alpha.yml`, `devel.yml`, `daily.yml` and `docker.yml`** — add **last**, only after all code is complete, `make test` passes, and the lint gate is clean; these trigger a full build on push and will fail immediately if the code is not ready

Rust projects have no `build-toolchain.yml` by default — `casjaysdev/rust:latest` is maintained externally and needs no per-project rebuild workflow; the workflow exists only beside a justified `docker/Dockerfile.build`.

| Provider | Workflow location | Syntax |
|----------|------------------|--------|
| GitHub | `.github/workflows/ci.yml` / `release.yml` / `beta.yml` / `alpha.yml` / `devel.yml` / `daily.yml` / `docker.yml` | GitHub Actions |
| GitLab | `.gitlab-ci.yml` (stages: build, test, security, release) | GitLab CI |
| Gitea | `.gitea/workflows/ci.yml` / `release.yml` / `beta.yml` / `alpha.yml` / `devel.yml` / `daily.yml` / `docker.yml` | GitHub Actions (act runner) |
| Forgejo | `.forgejo/workflows/ci.yml` / `release.yml` / `beta.yml` / `alpha.yml` / `devel.yml` / `daily.yml` / `docker.yml` | GitHub Actions (act runner) |
| Jenkins | `Jenkinsfile` (parallel stages: Build / Test / Security / Release) | Declarative Pipeline |

**Workflow purposes:**

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` | push + pull_request + weekly schedule (security jobs only on schedule); called by every publishing workflow as its gate | `cargo fmt --check`, `cargo clippy`, `cargo test`, coverage gate, `cargo --config .cargo/release-paths.toml build --release --target x86_64-unknown-linux-musl`, truffleHog secret scan, workflow-policy SHA check, `cargo audit`, Trivy image scan |
| `release.yml` | tag push (a stable tag, with or without a leading `v` or `V`) + `workflow_dispatch` | Build statically linked artifacts for the supported target matrix, sign, publish to the hosting provider's Releases API, and upload the SBOM and checksums |
| `beta.yml` | push of a `*-beta` tag + `workflow_dispatch` | Build the same artifacts and publish them as a pre-release |
| `alpha.yml` | push of an `*-alpha` tag + `workflow_dispatch` | Build the same artifacts and publish them as a pre-release |
| `devel.yml` | push of a `*-devel` tag + `workflow_dispatch` | Build the same artifacts and publish them as a pre-release |
| `daily.yml` | daily at 3am UTC + non-documentation push to `main` + `workflow_dispatch` | Build the same artifacts and replace the single `daily` release |
| `docker.yml` | non-documentation push to `main`, version tags (stable, `*-beta`, `*-alpha`, `*-devel`) + workflow_dispatch | Publish the multi-architecture container image ("Container Image Publishing") |

**Beta, alpha, devel and daily releases** are built like a stable release (same targets, signing, checksums and SBOM):

| Release | Trigger | Version | Release name |
|---------|---------|---------|--------------|
| Stable | `MAJOR.MINOR.PATCH` tag, leading `v` or `V` optional | `1.2.3` | the tag as pushed, marked latest |
| Beta | push of a `-beta` tag (`YYYYMMDDHHMMSS-beta` or `MAJOR.MINOR.PATCH-beta`) | the tag without the letter | the tag as pushed, marked pre-release |
| Alpha | push of an `-alpha` tag (`YYYYMMDDHHMMSS-alpha` or `MAJOR.MINOR.PATCH-alpha`) | the tag without the letter | the tag as pushed, marked pre-release |
| Devel | push of a `-devel` tag (`YYYYMMDDHHMMSS-devel` or `MAJOR.MINOR.PATCH-devel`) | the tag without the letter | the tag as pushed, marked pre-release |
| Daily | daily at 3am UTC and code-changing pushes to `main` | short commit id, never a `v` | `Daily Build {commit_id}` on the one rolling `daily` tag; each build replaces it |


### Release Publication, Credentials and Provenance

Every stable, beta, alpha, devel and daily release job publishes its binaries, release notes, aggregate checksums and SBOM to the hosting provider's release page. Jenkins publishes to that same provider release API; keeping artifacts only in Jenkins is not a release. The GitHub/Gitea/Forgejo workflow files use that provider's API endpoint, never a hard-coded GitHub endpoint for another host.

| Provider | Credential | Minimum permission |
|----------|------------|--------------------|
| GitHub Actions | GITHUB_TOKEN supplied to the job | contents: write only on the release job; add id-token: write and attestations: write only for GitHub artifact attestation |
| Gitea Actions | Repository secret `GITEA_RELEASE_TOKEN` | A token limited to the one repository with the minimum release write permission supported by the instance; a built-in job token is acceptable only when the instance grants it release API write access |
| Forgejo Actions | Repository secret `FORGEJO_RELEASE_TOKEN` | A token limited to the one repository with the minimum release write permission supported by the instance; a built-in job token is acceptable only when the instance grants it release API write access |
| GitLab CI | $CI_JOB_TOKEN with the native release: job keyword | No separately stored release token; when a job calls the Releases API directly, use a project access token with api scope |
| Jenkins | Secret-text credential selected by `JENKINS_RELEASE_CREDENTIAL_ID`: `github-release-token`, `gitea-release-token`, `forgejo-release-token` or `gitlab-release-token` | The credential matches the hosting provider and has only the permission listed for that provider |

No release credential grants write permission to pull-request jobs. Jenkins uses its provider credential only in the tag-gated Release stage and uploads the same assets the provider-native workflow publishes. Checksums and the SBOM are always attached to the provider release. Provenance is attached only when the CI identity can produce a verifiable provider-native or Sigstore attestation; use the CI identity/OIDC permission for attestation, never the release-upload token. If the provider or Jenkins identity has no supported attestation path, publish the release without claiming provenance.

In addition to the workflows, every repository ships:

- `renovate.json` — single dependency-update config covering GitHub Actions SHAs, Docker digests, Cargo deps; works on all five providers (see PART 9 → "Dependency Governance")

**`security` job conditionality (applies to all providers):**
- Secret scan (truffleHog) — always runs; full git history required
- Workflow policy (SHA/digest pinning check) — always runs
- `vuln-scan` (cargo audit) — conditional on `Cargo.lock` present
- `image-scan` (Trivy) — conditional on Dockerfile present; runs after image build

**Container-job user rule:** every `container:` job MUST set `options: "--user 0:0"`. The runner (and actions/checkout's post-job cleanup) execs into the job container — e.g. `cat /etc/*release` for OS diagnostics — as a user the image's `/etc/passwd` may not define, which fails or flakes the job after all real work already passed, wasting the entire run. Numeric `0:0` needs no `/etc/passwd` lookup at all, so it is immune regardless of the image's user table.

**GitHub Actions job ordering (`needs:`):**

- `ci.yml`: `lint` and `test` run in parallel → `build` needs: lint and test; coverage collection and the 60% enforcement are steps of the `test` job, never a separate job; security jobs (`secret-scan`, `workflow-policy`, `vuln-scan`, `image-scan`) run in parallel with each other
- `release.yml`: `build` → `release` (needs: build); release job always re-runs its own build inline
- `beta.yml`, `alpha.yml`, `devel.yml` and `daily.yml`: the same `build` → `release` order
- No release or image is published when a check fails: every publishing workflow (`release`, `beta`, `alpha`, `devel`, `daily`, `docker`) runs tests, lint, the secret scan and the vulnerability check in the same run, and its publish job depends on them; a separate `ci.yml` run never counts. Cheap checks come before long builds
- Cross-workflow ordering via branch protection; never `workflow_run`

**GitLab CI**: security jobs run in the `security` stage (parallel by default). Release stage triggered by `$CI_COMMIT_TAG`.

**Jenkins**: `Security` stage uses `parallel {}`. Beta, alpha and devel (their tags) and daily (cron and `main`) releases have stages of their own. `Release` stage uses `when { tag pattern: '^[vV]?[0-9]+\\.[0-9]+\\.[0-9]+$', comparator: 'REGEXP' }`.

CI MUST fail on all providers when tests, coverage gates, secret scans, dependency checks, or release validation fail. Never accept a weaker gate on one provider than another.

### Container Image Publishing

`make docker` builds the local platform only. CI publishes the multi-architecture image (`linux/amd64` and `linux/arm64`) built from `docker/Dockerfile`, on every provider the project ships workflows for. A push to `main` that changes more than documentation publishes `:{commit}`; a stable version tag adds `:{version}`, `:latest` and `:{YYMM}`; a `*-beta`, `*-alpha` or `*-devel` tag adds `:{version}`, a `*-beta` tag also `:beta` and an `*-alpha` tag also `:alpha` (a `*-devel` tag never moves `:devel`). When `docker/Dockerfile.dev` exists, a push to `main` also publishes `:devel` from it.

| Provider | File and job | Registry | Credential | Permission |
|----------|--------------|----------|------------|------------|
| GitHub | `.github/workflows/docker.yml` | `ghcr.io` | `secrets.GITHUB_TOKEN` | `packages: write` on the publish job |
| Gitea | `.gitea/workflows/docker.yml` | the server's own host | `secrets.PKG_REGISTRY_TOKEN`, a package-scoped token (the job token is not accepted by the registry) | the token's package write scope |
| Forgejo | `.forgejo/workflows/docker.yml` | the server's own host | `secrets.PKG_REGISTRY_TOKEN`, as for Gitea | the token's package write scope |
| GitLab | `docker` job of `.gitlab-ci.yml`, release stage | `$CI_REGISTRY_IMAGE` | `$CI_REGISTRY_USER` and `$CI_REGISTRY_PASSWORD` (set by GitLab) | none to declare |
| Jenkins | `Docker` stage of the `Jenkinsfile` | the `REGISTRY` environment value | the Secret text credential selected by `JENKINS_PACKAGE_CREDENTIAL_ID`, username `PROJECT_ORG` | the token's package write scope |

Every publishing workflow also pushes the same tags to a third-party registry when `DOCKER_USERNAME` is set: host `DOCKER_REGISTRY` (default `docker.io`), namespace `DOCKER_ORG` falling back to `DOCKER_USERNAME`, and the secret `DOCKER_TOKEN`. On GitHub, Gitea and Forgejo the names are repository or organization variables plus the secret; on GitLab they are CI/CD variables. On Jenkins, `JENKINS_EXTERNAL_REGISTRY_CREDENTIAL_ID` selects the Secret text credential stored in Jenkins, and `withCredentials` binds its secret value to the `DOCKER_TOKEN` environment variable. The credential ID is never `DOCKER_TOKEN`; that name is reserved for the bound secret variable. Without `DOCKER_USERNAME` these steps are skipped.

The login chooses its token by server: `secrets.GITHUB_TOKEN` on `github.com` and `secrets.PKG_REGISTRY_TOKEN` everywhere else. There is no fallback between them: on Gitea or Forgejo a missing `PKG_REGISTRY_TOKEN` fails the login, and the job token is never sent in its place.

On Jenkins the `Jenkinsfile` sets `JENKINS_PACKAGE_CREDENTIAL_ID` in its `environment` block to the ID of a Secret text credential (`github-package-token`, `gitea-package-token`, `forgejo-package-token` or `gitlab-package-token`) holding a token with package write access. The `Docker` stage binds it with `withCredentials` and runs `docker login {registry host} -u ${PROJECT_ORG} --password-stdin`; the token alone authenticates, and the username is `PROJECT_ORG`. `JENKINS_RELEASE_CREDENTIAL_ID` is separate and is used only by the tag-gated Release stage. `JENKINS_EXTERNAL_REGISTRY_CREDENTIAL_ID` separately selects the optional third-party registry token; `DOCKER_TOKEN` is the environment variable to which that token is bound. Credential selector variables contain Jenkins credential IDs, never raw secrets.

GitLab and Jenkins publish with `docker buildx build --platform linux/amd64,linux/arm64 --push` and the same tags. The GitHub, Gitea and Forgejo file is the same file:

```yaml
name: Docker

on:
  push:
    branches: [main]
    paths-ignore:
      - '**.md'
      - 'docs/**'
    tags:
      - '[vV][0-9]*'
      - '[0-9]*'
      - '*-beta'
      - '*-alpha'
      - '*-devel'
  workflow_dispatch:

concurrency:
  group: docker-${{ github.ref }}
  cancel-in-progress: ${{ github.ref == 'refs/heads/main' }}

permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-26.04
    timeout-minutes: 60
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1

      - name: Set up QEMU
        uses: docker/setup-qemu-action@99012661954931238ded8c8b007157a8430204e1  # v4.4.0

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069  # v4.4.1

      - name: Set image name, tags and build info
        run: |
          case "$GITHUB_SERVER_URL" in
            https://github.com) REGISTRY=ghcr.io ;;
            *) REGISTRY="${GITHUB_SERVER_URL#*://}" ;;
          esac
          IMAGE="$REGISTRY/$(printf '%s' "$GITHUB_REPOSITORY" | tr '[:upper:]' '[:lower:]')"
          COMMIT_ID="$(git rev-parse --short=7 HEAD)"
          VERSION="$COMMIT_ID"
          TAGS="$IMAGE:$COMMIT_ID"
          case "$GITHUB_REF" in
            refs/tags/*-beta) VERSION="${GITHUB_REF#refs/tags/}"; VERSION="${VERSION#[vV]}"; TAGS="$TAGS,$IMAGE:$VERSION,$IMAGE:beta" ;;
            refs/tags/*-alpha) VERSION="${GITHUB_REF#refs/tags/}"; VERSION="${VERSION#[vV]}"; TAGS="$TAGS,$IMAGE:$VERSION,$IMAGE:alpha" ;;
            refs/tags/*-devel) VERSION="${GITHUB_REF#refs/tags/}"; VERSION="${VERSION#[vV]}"; TAGS="$TAGS,$IMAGE:$VERSION" ;;
            refs/tags/*) VERSION="${GITHUB_REF#refs/tags/}"; VERSION="${VERSION#[vV]}"; TAGS="$TAGS,$IMAGE:$VERSION,$IMAGE:latest,$IMAGE:$(date -u +%y%m)" ;;
          esac
          {
            echo "REGISTRY=$REGISTRY"
            echo "IMAGE=$IMAGE"
            echo "COMMIT_ID=$COMMIT_ID"
            echo "VERSION=$VERSION"
            echo "TAGS=$TAGS"
            BUILD_EPOCH="$(date -u +%s)"
            echo "BUILD_EPOCH=$BUILD_EPOCH"
            echo "BUILD_DATE=$(date -u -d "@$BUILD_EPOCH" +%Y-%m-%dT%H:%M:%SZ)"
          } >> "$GITHUB_ENV"

      - name: Log in to the registry
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550  # v4.8.0
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.server_url != 'https://github.com' && vars.PKG_REGISTRY_USER || github.actor }}
          password: ${{ github.server_url == 'https://github.com' && secrets.GITHUB_TOKEN || secrets.PKG_REGISTRY_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0
        with:
          context: .
          file: docker/Dockerfile
          platforms: linux/amd64,linux/arm64
          push: true
          provenance: false
          tags: ${{ env.TAGS }}
          build-args: |
            VERSION=${{ env.VERSION }}
            COMMIT_ID=${{ env.COMMIT_ID }}
            BUILD_DATE=${{ env.BUILD_DATE }}
            BUILD_EPOCH=${{ env.BUILD_EPOCH }}
            PROJECT_ORG=${{ github.repository_owner }}
            PROJECT_NAME=${{ github.event.repository.name }}
          annotations: |
            manifest:org.opencontainers.image.version=${{ env.VERSION }}
            manifest:org.opencontainers.image.revision=${{ env.COMMIT_ID }}
            manifest:org.opencontainers.image.source=${{ github.server_url }}/${{ github.repository }}
            manifest:org.opencontainers.image.licenses={distribution_license}

      - name: Log in to third-party registry
        if: vars.DOCKER_USERNAME != ''
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550  # v4.8.0
        with:
          registry: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}
          username: ${{ vars.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Copy to third-party registry
        if: vars.DOCKER_USERNAME != ''
        env:
          TAGS: ${{ env.TAGS }}
          THIRD_PARTY: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}/${{ vars.DOCKER_ORG || vars.DOCKER_USERNAME }}
        run: |
          DEST="$(printf '%s' "$THIRD_PARTY/${GITHUB_REPOSITORY##*/}" | tr '[:upper:]' '[:lower:]')"
          printf '%s\n' "$TAGS" | tr ',' '\n' | while IFS= read -r ref; do
            [ -n "$ref" ] || continue
            docker buildx imagetools create -t "$DEST:${ref##*:}" "$ref"
          done

      - name: Build and push daily
        if: github.ref == 'refs/heads/main' && hashFiles('docker/Dockerfile.dev') != ''
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0
        with:
          context: .
          file: docker/Dockerfile.dev
          platforms: linux/amd64,linux/arm64
          push: true
          provenance: false
          tags: ${{ env.IMAGE }}:devel
          build-args: |
            COMMIT_ID=${{ env.COMMIT_ID }}
            BUILD_DATE=${{ env.BUILD_DATE }}
            BUILD_EPOCH=${{ env.BUILD_EPOCH }}
            PROJECT_ORG=${{ github.repository_owner }}
            PROJECT_NAME=${{ github.event.repository.name }}

      - name: Log in to third-party registry
        if: (github.ref == 'refs/heads/main' && hashFiles('docker/Dockerfile.dev') != '') && vars.DOCKER_USERNAME != ''
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550  # v4.8.0
        with:
          registry: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}
          username: ${{ vars.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Copy to third-party registry
        if: (github.ref == 'refs/heads/main' && hashFiles('docker/Dockerfile.dev') != '') && vars.DOCKER_USERNAME != ''
        env:
          TAGS: ${{ env.IMAGE }}:devel
          THIRD_PARTY: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}/${{ vars.DOCKER_ORG || vars.DOCKER_USERNAME }}
        run: |
          DEST="$(printf '%s' "$THIRD_PARTY/${GITHUB_REPOSITORY##*/}" | tr '[:upper:]' '[:lower:]')"
          printf '%s\n' "$TAGS" | tr ',' '\n' | while IFS= read -r ref; do
            [ -n "$ref" ] || continue
            docker buildx imagetools create -t "$DEST:${ref##*:}" "$ref"
          done
```

### Security Jobs in `ci.yml` Example (GitHub / Gitea / Forgejo)

truffleHog is the mandatory secret scanner — **never** `gitleaks` for this repository scan (its action requires a commercial license for org repos); a feature that scans SUBMITTED source inside a build uses the scanner its SPEC.md pins, as a project component and never as this CI job. Trivy is the mandatory image scanner. Both pin to full commit SHAs. These jobs live in `ci.yml` and also run on the weekly schedule trigger.

```yaml
name: CI

on:
  push:
  pull_request:
  schedule:
    # weekly Monday 06:00 UTC
    - cron: '0 6 * * 1'
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  secret-scan:
    runs-on: ubuntu-26.04
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
        with:
          fetch-depth: 0
      - name: Pick the scan scope
        id: scope
        env:
          CONTEXT_EVENT_AFTER: ${{ github.event.after }}
          CONTEXT_EVENT_BEFORE: ${{ github.event.before }}
          CONTEXT_EVENT_NAME: ${{ github.event_name }}
          CONTEXT_PR_BASE_SHA: ${{ github.event.pull_request.base.sha }}
          CONTEXT_PR_HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          ZERO=0000000000000000000000000000000000000000
          if [ "${CONTEXT_EVENT_NAME}" = "pull_request" ]; then
            echo "base=${CONTEXT_PR_BASE_SHA}" >> "$GITHUB_OUTPUT"
            echo "head=${CONTEXT_PR_HEAD_SHA}" >> "$GITHUB_OUTPUT"
            echo "results=verified,unknown" >> "$GITHUB_OUTPUT"
          elif [ "${CONTEXT_EVENT_NAME}" = "push" ] && [ "${CONTEXT_EVENT_BEFORE}" != "$ZERO" ]; then
            echo "base=${CONTEXT_EVENT_BEFORE}" >> "$GITHUB_OUTPUT"
            echo "head=${CONTEXT_EVENT_AFTER}" >> "$GITHUB_OUTPUT"
            echo "results=verified,unknown" >> "$GITHUB_OUTPUT"
          else
            echo "results=verified" >> "$GITHUB_OUTPUT"
          fi
      - uses: trufflesecurity/trufflehog@3dc82c45120c916f3c5bbc5d56f4a75bbb70cb47  # v3.101.0
        with:
          base: ${{ steps.scope.outputs.base }}
          head: ${{ steps.scope.outputs.head }}
          extra_args: --results=${{ steps.scope.outputs.results }} --exclude-paths=.github/trufflehog-exclude.txt

  workflow-policy:
    runs-on: ubuntu-26.04
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      - name: Verify all third-party actions are pinned to a 40-char SHA
        run: |
          set -eo pipefail
          bad=$(grep -RnE '^[[:space:]]*uses:' .github/ .gitea/ .forgejo/ 2>/dev/null | grep -v 'docker://' | grep -vE '@[0-9a-f]{40}([[:space:]]|$)' || true)
          if [[ -n "$bad" ]]; then
            echo "::error::Unpinned actions found (must be 40-char SHAs):"
            echo "$bad"
            exit 1
          fi
      - name: Verify third-party CI images are digest-pinned
        run: |
          python3 - <<'PY'
          import pathlib
          import re
          import sys

          roots = [pathlib.Path(path) for path in (
              ".github", ".gitea", ".forgejo", ".gitlab-ci.yml", "Jenkinsfile",
          )]
          files = sorted({
              file for root in roots
              if root.exists()
              for file in ([root] if root.is_file() else root.rglob("*"))
              if file.is_file()
          })
          patterns = (
              r"(?:^|\s)image:\s*['\"]?([^\s,'\"#{}]+)",
              r"docker\.image\(\s*['\"]([^'\"]+)",
              r"docker://([^\s#'\"]+)",
          )
          exempt = re.compile(
              r"casjaysdev/[a-z0-9._-]+(:latest)?|python:slim|node:slim|debian:stable-slim"
          )
          bad = []
          for file in files:
              for number, line in enumerate(file.read_text(errors="replace").splitlines(), 1):
                  if line.lstrip().startswith(("#", "//")):
                      continue
                  for pattern in patterns:
                      for ref in re.findall(pattern, line):
                          if exempt.fullmatch(ref) or re.search(r"@sha256:[0-9a-fA-F]{64}$", ref):
                              continue
                          bad.append(f"{file}:{number}: {ref}")
          if bad:
              print("::error::Third-party CI images must use immutable sha256 digests:")
              print("\n".join(bad))
              sys.exit(1)
          PY

  vuln-scan:
    runs-on: ubuntu-26.04
    timeout-minutes: 60
    container:
      image: casjaysdev/rust:latest
      options: "--user 0:0"
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      # step-level gate: hashFiles() is not valid in a job-level if
      - name: cargo audit
        if: hashFiles('Cargo.lock') != ''
        run: cargo audit
  image-scan:
    runs-on: ubuntu-26.04
    timeout-minutes: 120
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      # step-level gates: hashFiles() is not valid in a job-level if
      - uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069  # v4.4.1
        if: hashFiles('docker/Dockerfile') != ''
      - name: Build local image for scanning
        if: hashFiles('docker/Dockerfile') != ''
        run: |
          docker build --pull --no-cache -f docker/Dockerfile -t scan-target:ci .
      - name: Trivy image scan
        if: hashFiles('docker/Dockerfile') != ''
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25  # v0.36.0
        with:
          image-ref: scan-target:ci
          severity: CRITICAL,HIGH
          exit-code: '1'
```

The workflow-policy example checks both action revisions and third-party CI
images. It covers provider workflow files under `.github/workflows/`,
`.gitea/workflows/`, `.forgejo/workflows/`, `.gitlab-ci.yml`, and `Jenkinsfile`.
Every external action uses a full 40-character commit SHA; every third-party
image in `container.image`, job or service `image`, Jenkins
`docker.image(...)` or a `docker://` action uses `name@sha256:` followed by 64
hexadecimal digits. The maintained `casjaysdev/{image}:latest` images are used
unpinned, `casjaysdev/rust:latest` being the Rust toolchain image, and so are the
Debian-based images a script that needs bash runs in (`python:slim`,
`node:slim`, `debian:stable-slim`). Dockerfile `FROM` lines and Compose files
follow the container rules of this specification and are outside this check.
An unresolved variable-based image reference in a workflow is a failure.

**Per-provider notes:**

- GitLab: `secret-scan` runs as a docker job using the verified digest for `trufflesecurity/trufflehog` with `GIT_DEPTH: 0`; `image-scan` uses the verified digest for `aquasec/trivy`.
- Jenkins: `Security` stage uses `parallel {}`; truffleHog and Trivy each run via `docker.image(...).inside { ... }`.
- All providers: same gates, same severities, same exit conditions — no weaker subset on any provider.

### Secret Scan Job (truffleHog)

**`secret-scan` in `ci.yml` is a host-runner job (no `container:`, no `needs`) that runs `trufflesecurity/trufflehog`, pinned by SHA like every action, with `fetch-depth: 0` so the whole history is available. What it scans, and what blocks, depends on the event:**

| Event | Scope | Results that FAIL the job |
|-------|-------|---------------------------|
| Pull request | `base.sha` to `head.sha` | `verified` and `unknown` |
| Push to an existing branch | `event.before` to `event.after` | `verified` and `unknown` |
| New-branch push (`before` is all zeros), weekly schedule, manual run | The full history | `verified` only |

| Rule | Detail |
|------|--------|
| **Flag** | `--results=verified,unknown` or `--results=verified`, always with `--exclude-paths=.github/trufflehog-exclude.txt`. The old `--only-verified` flag is not used. `unknown` means verification was attempted and could not complete; `unverified` (checked and found inactive) is reported and does not fail the job |
| **Never `default_branch`** | `base` is never `repository.default_branch`: after a push it equals the pushed commit and truffleHog skips the scan ("BASE and HEAD commits are the same") |
| **Documentation examples** | `AI.md`, `IDEA.md`, `README.md` and `docs/` never contain a credential-shaped string. Connection strings use `{user}:{password}` placeholders; a flagged example is rewritten, not allowlisted, because a copied spec file is read-only in the projects that receive it |
| **Excluded paths** | `.github/trufflehog-exclude.txt` (the same path on every provider), passed as `--exclude-paths=.github/trufflehog-exclude.txt`. One regex per line, no comments (it is a data file). It lists ONLY files that are not production code: `^Cargo\.lock$` (dependency hashes), `(^|/)tests/fixtures/` (test fixtures) and `^AI\.md$` (the read-only copy of this specification, which carries example values; the template repository scans the original itself). Source, test code, docs, configuration and the exclude file itself are never listed. Adding a path needs a reason in the commit message. Everything else is handled by the placeholder rule or the allowlist below |
| **Test fixtures** | Fixtures live ONLY in `tests/fixtures/` (the one directory the exclude file lists). Their values are obviously fake (`EXAMPLE`, `xxxx`, `{placeholder}`) and never a real credential, because that directory is not scanned. A test that needs a credential-shaped string builds it at run time in the test code, which IS scanned |
| **Allowlist** | Only a reviewed true false positive in project code or a test fixture, with truffleHog's inline `trufflehog:ignore` comment on that line. There is no root config file for it |
| **Other providers** | GitLab and Jenkins run the same contract in Docker: `trufflehog git file://. --since-commit HEAD~1 --results=verified,unknown --exclude-paths=.github/trufflehog-exclude.txt --fail` for a range, `trufflehog git file://. --results=verified --exclude-paths=.github/trufflehog-exclude.txt --fail` for the full history |

## Post-Push CI Verification

`act --list` and a local `cargo test` pass only prove the workflow's syntax/job graph is valid and the code works in the local environment — they are not the real CI build. Every push to `main` triggers a real CI run on the provider's infrastructure with real secrets, real matrix jobs, and the real `casjaysdev/rust:latest` toolchain image; any of those can fail even when every local check passed. Treating "local checks passed" as equivalent to "the build is green" is itself a bug.

After every push, check the triggered run's status:
- **GitHub**: `gh run list --branch {branch} --commit {sha} --limit 1` then `gh run watch {run-id} --interval 60 --exit-status` (or one `gh run view {run-id} --json status,conclusion`)
- **GitLab**: `curl -qsSf -H "PRIVATE-TOKEN: $GITLAB_TOKEN" ".../repository/commits/{sha}/statuses"`
- **Gitea / Forgejo**: `curl -qsSf -H "Authorization: token $TOKEN" ".../commits/{sha}/status"`
- **Jenkins**: read the job's `lastBuild/api/json` for `result` (no faster than every 60 seconds)

Build failed → this is a bug, not a note for later; diagnose the root cause and fix it with a follow-up commit — never leave the default branch red. Build pending/running → the task is not done yet; wait as "Waiting for CI" below says (never a tight polling loop). No CI config in the project → this step is a no-op.

**Waiting for CI (rate-limit safe).** A run takes minutes to tens of minutes, and every status call counts against the provider's API limit (GitHub allows 5,000 authenticated requests an hour, and `gh run watch` polls every 3 seconds by default), so the wait is ONE bounded wait, never a loop of status calls:
- **Find the run once:** `gh run list --branch {branch} --commit {sha} --limit 1`; the run normally appears within seconds, so retry that lookup at most 3 times, 15 seconds apart, and then stop and report "no run was triggered".
- **Then one long wait, in the background:** `gh run watch {run-id} --interval 60 --exit-status` started as a tracked background task whose exit wakes the work (its exit code is the result), or, with no `gh`, one `curl` status call every 60 seconds or slower. Never `gh run view` or `curl` in a loop shorter than 60 seconds, never several waits for one push, and never a wait for a run that cannot exist (a `[skip ci]` commit, a documentation-only push, a project with no CI config).
- **Budget:** at most about 30 status calls for one run. If the run is still going after the budget, report it as running with its URL and stop; do not keep polling.
- **Rate limit hit:** a `403` or `429` (or `gh api rate_limit` showing `remaining` near 0) ends the wait immediately: report the reset time and do not retry before it. Several repositories pushed in one task are checked one after another, once each, and only the latest push of a repository is checked.
- **Result:** one final `gh run view {run-id} --json status,conclusion,url` after the watch returns (or the last status call); a failure is then diagnosed from that run's failed-job log, fetched once.

## Suggested CI Steps

Every Rust toolchain job in `ci.yml` and `release.yml` uses the job-level `container: image: casjaysdev/rust:latest` with `options: "--user 0:0"`; its steps invoke `cargo` and the image tools directly, without nested `docker run`. Jobs that need a host Docker daemon or provider-native security actions stay on the host runner and do not run Rust toolchain commands. The Docker-wrapped commands in this section show the equivalent local/Makefile invocation only. CI MUST NOT install a Rust toolchain on the runner or run quality-gate commands inside the runtime image (`docker/Dockerfile`), which contains only the final binary.

**Single time source (all providers — GitHub Actions, Gitea/Forgejo, GitLab CI, Jenkins):** every CI job that builds binaries or images captures `BUILD_EPOCH="$(date -u +%s)"` exactly once (GitHub / Gitea / Forgejo: `echo "BUILD_EPOCH=${BUILD_EPOCH}" >> "$GITHUB_ENV"`; GitLab CI and Jenkins: a shell/environment variable set at the top of the stage). Every `cargo build` step exports `BUILD_EPOCH` in its environment so `build.rs` embeds it, every image build that ships passes `--build-arg BUILD_EPOCH="${BUILD_EPOCH}"` (an image-scan build ships nothing and uses `--pull --no-cache` instead), and `BUILD_DATE` is only ever derived from it — `BUILD_DATE="$(date -u -d "@${BUILD_EPOCH}" +%Y-%m-%dT%H:%M:%SZ)"` — where an OCI `org.opencontainers.image.created` annotation needs it. `BUILD_DATE` is never independently captured and never consumed by the cargo build.

### Required Concurrency and Retention Headers

Every push/PR workflow (`ci.yml`) MUST declare:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Release workflows (`release.yml`, `beta.yml`, `alpha.yml`, `devel.yml`, `daily.yml`) MUST use `cancel-in-progress: true` — a newer tag push supersedes the in-flight release build, so the superseded run should be cancelled rather than left to finish.

Every `actions/upload-artifact` step MUST set a finite `retention-days`:

```yaml
- uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9  # v7.0.2
  with:
    name: {project_name}-${{ matrix.target }}
    path: binaries/
    # release-job artifacts may use up to 30; build-job CI artifacts use 7
    retention-days: 7
```

```bash
# Prepare output directory for release artifacts (binaries, checksums, SBOM)
mkdir -p binaries

# Captured ONCE per job - every other time value derives from this (PART 6)
BUILD_EPOCH="$(date -u +%s)"

# Run gates inside the image (casjaysdev/rust:latest — all tools pre-installed)
docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" cargo fmt --check
docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" cargo clippy -- -D warnings
docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" cargo test \
  --workspace --all-features
docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" cargo doc --workspace --no-deps

# License + advisory enforcement (PART 11 → "License Compliance")
docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
  cargo deny check licenses advisories bans sources

# Attribution-drift check: regenerate the GENERATED region and compare to committed.
mkdir -p "${PROJECT_TMP_DIR:?set to the stable project temp root}/runs"
LICENSE_CHECK_DIR="$(mktemp -d "$PROJECT_TMP_DIR/runs/license-check-XXXXXX")"
trap 'rm -rf "$LICENSE_CHECK_DIR"' EXIT
docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
  cargo about generate --all-features about.hbs > "$LICENSE_CHECK_DIR/LICENSE.generated.md"
sed -n '/<!-- GENERATED:/,$p' LICENSE.md > "$LICENSE_CHECK_DIR/LICENSE.committed-generated.md"
python3 -c '
import sys
from pathlib import Path

root = Path(sys.argv[1])
for name in ("LICENSE.committed-generated.md", "LICENSE.generated.md"):
    path = root / name
    lines = path.read_text(encoding="utf-8").replace("\r\n", "\n").replace("\r", "\n").splitlines()
    while lines and not lines[-1].strip():
        lines.pop()
    path.write_text("\n".join(line.rstrip() for line in lines) + "\n", encoding="utf-8")
' "$LICENSE_CHECK_DIR"
# cargo-about does not group licenses deterministically, so both sides are compared as sorted lines
for side in committed-generated generated; do
  LC_ALL=C sort "$LICENSE_CHECK_DIR/LICENSE.$side.md" > "$LICENSE_CHECK_DIR/$side.sorted"
done
diff "$LICENSE_CHECK_DIR/committed-generated.sorted" "$LICENSE_CHECK_DIR/generated.sorted"

# VERSION comes from the CI version rule (release = pushed tag with a leading v or V stripped); never from release.txt
# Build statically linked release binaries (one per supported target).
# `cargo --target` keeps the full Rust target triple. The published artifact
# is renamed to {project_name}-{platform}-{arch}{.ext} with -musl / vendor / ABI
# tokens stripped (see PART 2 → "Binary Model").
for TARGET in x86_64-unknown-linux-musl aarch64-unknown-linux-musl \
              x86_64-pc-windows-gnu aarch64-pc-windows-gnullvm \
              x86_64-apple-darwin aarch64-apple-darwin; do
  docker run --rm \
    --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
    -e VERSION="$VERSION" \
    -e BUILD_EPOCH="$BUILD_EPOCH" \
    -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
    cargo --config .cargo/release-paths.toml build --release --target "$TARGET"

  # Map triple → artifact name: x86_64-unknown-linux-musl → linux-amd64
  case "$TARGET" in
    x86_64-unknown-linux-musl)     ARTIFACT="{project_name}-linux-amd64" ;;
    aarch64-unknown-linux-musl)    ARTIFACT="{project_name}-linux-arm64" ;;
    x86_64-pc-windows-gnu)         ARTIFACT="{project_name}-windows-amd64.exe" ;;
    aarch64-pc-windows-gnullvm)    ARTIFACT="{project_name}-windows-arm64.exe" ;;
    x86_64-apple-darwin)           ARTIFACT="{project_name}-darwin-amd64" ;;
    aarch64-apple-darwin)          ARTIFACT="{project_name}-darwin-arm64" ;;
  esac

  # Windows binaries carry the .exe extension in the build output; others do not.
  case "$TARGET" in
    *-pc-windows-*) BIN="{project_name}.exe" ;;
    *)              BIN="{project_name}" ;;
  esac
  cp "target/$TARGET/release/$BIN" "binaries/$ARTIFACT"

  # Verify static/expected linkage for this target — fails the build if
  # unexpected dynamic deps appear. Use the appropriate inspector per target family:
  #   Linux musl     → ldd  (expect "not a dynamic executable" / "statically linked")
  #   Apple darwin   → llvm23-otool -L (expect only Apple-provided frameworks)
  #   Windows GNU    → llvm23-objdump -p (expect only Windows system DLLs; image has no MSVC toolchain)
  case "$TARGET" in
    *-unknown-linux-musl)
      docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
        sh -c "ldd target/$TARGET/release/{project_name} 2>&1 | grep -qE 'not a dynamic executable|statically linked'"
      ;;
    *-apple-darwin)
      docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
        sh -c "llvm23-otool -L target/$TARGET/release/{project_name}"
      ;;
    *-pc-windows-*)
      docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
        sh -c "llvm23-objdump -p target/$TARGET/release/{project_name}.exe"
      ;;
  esac
done

# Generate the SBOM (CycloneDX) — published alongside the release artifacts.
# `--override-filename bom.cdx` writes `bom.cdx.json` next to Cargo.toml;
# copy it into binaries/ for inclusion in the release.
docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" -v "$PWD":/work -w /work "$PROJECT_IMAGE" \
  cargo cyclonedx --format json --override-filename bom.cdx
cp bom.cdx.json "binaries/{project_name}-bom.json"

# Aggregate checksums over every release asset, generated last so the SBOM is
# included. The file list is captured first so the checksum files never hash
# themselves. Both files are uploaded as release assets.
WORKDIR="$PWD"
cd "$WORKDIR/binaries"
FILES="$(ls)"
sha256sum $FILES > sha256.txt
sha512sum $FILES > sha512.txt
cd "$WORKDIR"
```

For GUI smoke tests in CI, use a virtual X server (e.g., `Xvfb`) and a headless Wayland compositor (e.g., `cage`, `weston --backend=headless`) **inside** the container or as a sidecar service — both backends MUST be exercised, not just one.

**GUI verification needs no desktop on the development machine, and is never left open for lack of one.** Native window behavior (start, layout, resize, input, theme) is verified in a container (or an Incus VM) on a virtual display, on both backends:

- **X11:** `Xvfb`; resize with `xdotool windowsize`, read the result with `xdotool getwindowgeometry`, capture with ImageMagick `import -window root`.
- **Wayland:** `sway` with `WLR_BACKENDS=headless`, `WLR_RENDERER=pixman` and `WLR_LIBINPUT_NO_DEVICES=1`; resize with `swaymsg resize set`, read the result from `swaymsg -t get_tree`, capture with `grim`. The packaged `sway` binary carries a file capability, so this container runs with `--cap-add SYS_NICE`.
- **Rendering** is software (Mesa: `mesa-dri-gallium`, `mesa-vulkan-swrast`). The toolchain image carries these tools; one it lacks is installed in the disposable test container.

Assert the window geometry after each resize and look at the screenshots. Real GPU drivers and the macOS and Windows window systems are outside this: the report says so, and no task stays open for them.

## Workflow Error Messaging

Use `::error::` workflow commands for validation failures — they appear as red annotations on the Actions summary page, not just buried in logs:

```bash
echo "::error::Tag 'foo' does not exist in this repository"
echo "::error file=.github/workflows/release.yml,line=12::message tied to a source location"
```

Always write messages so a developer reading only the step name + message understands what failed and what to do next.

**Generated-text guard.** A workflow that builds its own notes or description file checks it before publishing, so an unexpanded variable can never reach a release:

```yaml
- name: Guard generated text
  run: |
    if grep -nE '\$\{|\{\{|\{(project_name|project_org|version)\}' RELEASE_NOTES.md; then
      echo "::error::RELEASE_NOTES.md still contains an unexpanded variable or placeholder. Build it with an unquoted heredoc or printf so shell variables expand."
      exit 1
    fi
```

## Release Pre-flight Validation

The GitHub Releases API returns HTTP 422 `"tag_name is not a valid tag"` when the tag does not exist at API call time or is malformed, so the release job owns the tag. **Publishing a version again replaces it:** when a release for the tag already exists (a tag pushed or recreated again), the job deletes that release and its assets and builds and publishes it fresh, so it is always current; stable, beta, alpha, devel and daily releases alike, on every provider. Only the release with the same tag is deleted, never another one (`1.0.8-devel` and `1.0.9-devel` are different releases); only `daily` replaces its single rolling release. **No release or image is published when a check fails:** every publishing workflow (release, beta, alpha, devel, daily, docker) runs test, lint, secret scan and vulnerability check in the same run and its publish jobs depend on them: GitHub, Gitea and Forgejo call `ci.yml` as a reusable workflow (job `checks`), GitLab and Jenkins order the check stages before every publishing stage. A tag that is missing or points elsewhere is deleted and recreated on the built commit; a tag already there is left alone, so the job never starts a second run. `release.yml`, `beta.yml`, `alpha.yml` and `devel.yml` may carry `workflow_dispatch` to re-run an existing tag: the run is started with that tag selected as the ref and there is no tag input.

A release job writes the tag and the release, so its credential needs repository write as well as release write: `contents: write` on GitHub, a token with repository write on Gitea and Forgejo, a masked `GITLAB_TOKEN` project access token with the `api` scope on GitLab, and a credential with the same rights on Jenkins.

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
  with:
    # required: full history needed to inspect and push tags
    fetch-depth: 0

- name: Ensure release tag
  env:
    GH_TOKEN: ${{ github.token }}
    CONTEXT_REF: ${{ github.ref }}
  run: |
    ref="${CONTEXT_REF}"
    if [[ "$ref" != refs/tags/* ]]; then
      echo "::error::release.yml triggered on non-tag ref '$ref'. Releases require a tag push (refs/tags/{tag})."
      exit 1
    fi
    tag="${ref#refs/tags/}"
    if ! [[ "$tag" =~ ^[vV]?[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
      echo "::error::Tag '$tag' is not a stable release tag (MAJOR.MINOR.PATCH, optional leading v or V; a -beta tag belongs to beta.yml, an -alpha tag to alpha.yml, a -devel tag to devel.yml)."
      exit 1
    fi
    if printf '%s' "$tag" | grep -qP '[[:space:][:cntrl:]]'; then
      echo "::error::Tag '$tag' contains whitespace or control characters and is not a valid GitHub tag name."
      exit 1
    fi
    # a release already published for this tag is replaced (GitHub; other providers use their release API)
    if gh release view "$tag" >/dev/null 2>&1; then gh release delete "$tag" --yes; fi
    # the tag is recreated when it is missing or points elsewhere; one already on this commit is left, so no second run starts
    if [ "$(git rev-parse -q --verify "refs/tags/$tag^{commit}")" != "$(git rev-parse HEAD)" ]; then
      git tag -d "$tag" 2>/dev/null || true
      git push origin ":refs/tags/$tag" 2>/dev/null || true
      git tag "$tag"
      git push origin "refs/tags/$tag"
    fi
    echo "Tag '$tag' is on $(git rev-parse HEAD)"
```

## Release Integrity

Tagged/manual releases should publish:
- binaries/packages
- aggregate `sha256.txt` and `sha512.txt` manifests covering every other published asset; neither manifest is included in either list
- release notes
- SBOM (`CycloneDX` from `cargo-cyclonedx`; `SPDX JSON` is acceptable if a project chooses that format instead) — always
- provenance / attestation — when the release platform supports it

If signing or attestation is required but keys/permissions are unavailable, stop and ask instead of faking compliance.

---

# PART 11: DOCUMENTATION & LICENSE

## README Minimum Sections

- Badges (linked — see Badges rule below)
- About
- Features
- Installation
- Usage
- Mode behavior for the surfaces declared in IDEA.md; include a GUI section only when GUI is declared, and that section MUST cover both X11 and Wayland
- Configuration
- Development (MUST document the Docker-based workflow — no host cargo invocations)
- Testing (MUST show Docker-wrapped commands; GUI tests show X11 and Wayland forwarding when GUI is declared)
- License

### Badges

**Every badge MUST be a linked badge** — `[![alt](image_url)](link_url)` is the only valid form. A bare `![alt](image_url)` with no wrapping link is never acceptable. Each badge links to the resource it represents:

| Badge | Links to |
|-------|----------|
| CI / build status | CI runs page — detect platform: `.github/workflows/*.yml` → GitHub Actions; `.gitea/workflows/*.yml` → Gitea/Forgejo; `.gitlab-ci.yml` → GitLab CI; `Jenkinsfile` → Jenkins |
| Release / version | Releases page |
| License | `LICENSE.md` |
| Docs | Documentation site URL |

Never use a GitHub Actions badge for a GitLab or Gitea project — the CI badge must match the actual hosting platform.

**Badge Templates by Platform:**

```markdown
# GitHub Actions
[![CI](https://github.com/{project_org}/{project_name}/actions/workflows/ci.yml/badge.svg)](https://github.com/{project_org}/{project_name}/actions/workflows/ci.yml)

# Gitea/Forgejo Actions
[![CI](https://git.example.com/{project_org}/{project_name}/actions/workflows/ci.yml/badge.svg)](https://git.example.com/{project_org}/{project_name}/actions)

# GitLab CI
[![Build](https://gitlab.com/{project_org}/{project_name}/badges/main/pipeline.svg)](https://gitlab.com/{project_org}/{project_name}/-/pipelines)

# Jenkins
[![Build](https://jenkins.example.com/buildStatus/icon?job={project_org}/{project_name})](https://jenkins.example.com/job/{project_org}/job/{project_name}/)
```

**Release/License/Docs badges also adapt to platform (the Docs row links to the docs host when one answers, else to the repository's `docs/`, see the docs-badge rule below):**

```markdown
# GitHub
[![Release](https://img.shields.io/github/v/release/{project_org}/{project_name})](https://github.com/{project_org}/{project_name}/releases)
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
[![Docs](https://readthedocs.org/projects/{rtd_project}/badge/?version=latest)](https://{rtd_url})

# GitLab
[![Release](https://gitlab.com/{project_org}/{project_name}/-/badges/release.svg)](https://gitlab.com/{project_org}/{project_name}/-/releases)
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
[![Docs](https://readthedocs.org/projects/{rtd_project}/badge/?version=latest)](https://{rtd_url})

# Gitea/Forgejo (use shields.io with custom endpoint or static badge)
[![Release](https://img.shields.io/badge/dynamic/json?url=https://git.example.com/api/v1/repos/{project_org}/{project_name}/releases/latest&query=$.tag_name&label=release)](https://git.example.com/{project_org}/{project_name}/releases)
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
[![Docs](https://readthedocs.org/projects/{rtd_project}/badge/?version=latest)](https://{rtd_url})

# {rtd_project} and {rtd_url} - Use one of:
#   {project_org}-{project_name} / {project_org}-{project_name}.readthedocs.io
#   {project_name} / {project_name}.readthedocs.io
#   Custom project name / {custom_rtd_address}
```

**License badge:** `LICENSE.md` holds two licenses and the attributions ("Licensing Policy"), so GitHub shows "View license" rather than one name; that is expected. The badge states both:

```markdown
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
```

**Docs badge — Read the Docs when it answers, else the repository's `docs/`:**

| Docs Platform | Badge |
|---------------|-------|
| ReadTheDocs | `[![Docs](https://readthedocs.org/projects/{project_org}-{project_name}/badge/?version=latest)](https://{project_org}-{project_name}.readthedocs.io)` |
| GitHub Pages | `[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://{project_org}.github.io/{project_name})` |
| Self-hosted | `[![Docs](https://img.shields.io/badge/docs-online-blue)]({docs_url})` |
| Repository | `[![Docs](https://img.shields.io/badge/docs-repository-blue)]({repo_url}/tree/{default_branch}/docs)` (the provider's own tree URL form) |
| None | **Do not add docs badge** (private repository and no docs host) |

## LICENSE.md Requirements

`LICENSE.md` is the canonical attribution document. It MUST contain:

1. **The source and binary licenses**: the `# 1. Source Code` (MIT, with the project's copyright line) and `# 2. Built Binaries` (GPL-3.0-or-later) parts of "Licensing Policy"
2. **Third-party dependency attributions** — for every direct and transitive crate in `Cargo.lock` whose license requires attribution (MIT, BSD-2/3-Clause, Apache-2.0, ISC, MPL-2.0, Zlib, BSL-1.0, LGPL, GPL, Unicode-DFS-2016, etc. — i.e., everything except true public domain). Public-domain / CC0-1.0 crates SHOULD still be listed for transparency
3. **Verbatim NOTICE / COPYING / LICENSE preservation** — preserve upstream notice files verbatim whenever the upstream license requires it. Two common triggers: (a) crates that vendor C code (e.g., `aws-lc-rs`, `rusqlite` with `bundled`) — preserve the upstream C project's NOTICE / COPYING / LICENSE alongside the crate's own license; (b) Apache-2.0 dependencies that ship a NOTICE file — preserve verbatim
4. **Embedded asset notices** — fonts, icons, theme data, sample data, locale catalogs etc. that are embedded in the binary; each shipped asset's license/attribution as required by its source
5. **Generation banner** — a header comment naming the tool that generated the third-party section and the lock file (`Cargo.lock`) it was generated from, with no hash or date (the drift check regenerates the region and compares it)

**Rule:** `LICENSE.md` is generated, not hand-written, for the third-party section (see "License Compliance" below). The source and binary license parts and the upstream NOTICE preservation pieces are hand-written and MUST be merged with the generated section, not overwritten by it.

## Embedded Datasets and Content (Provenance Before Embedding)

**Embedded data.** `src/data/` holds the static data files embedded in the binary: JSON, plain text, Markdown, man pages (`.1` to `.9`), CSV, YAML and other non-executable data the program reads, in subdirectories as needed (for example `src/data/man/1/`, `src/data/man/2/` and `src/data/man/7/`), and the whole tree is embedded. It never holds source code, secrets, security databases or anything written at run time. Translation catalogs are the one exception to the location: they stay with the i18n package in `src/common/i18n/locales/`.

**Provenance applies to licensed works, not to data.** A licensed work is something distributed under its own license or terms that the project ships: a font, an icon set, an image, sound or video asset, a GeoIP-style database, a published dataset or corpus, a third-party translation catalogue, or code. Only a licensed work has provenance to document. Everything else is used as given (`src/data/**`, test fixtures, sample data and any content the owner supplies, copied or exported from web pages included): no provenance record, license or permission check, ownership question or `source` key, ever. The owner supplying it is the authorization, and the AI never asks about it.

| For a licensed work | Rule |
|----------|------|
| **Source and item-level license** | Record origin, author or publisher, version, license identifier and text/reference, retrieval date, and modifications for each independently licensed item (including each page in a multi-source corpus) |
| **Terms** | Verify the license permits this exact copying, modification, packaging, and redistribution. Independent content may keep its own license when distributed separately; attribution alone does not grant permission |
| **Attribution** | The notice the terms require (author, license, link, changes made) |
| **Record** | In the project's third-party notices (`LICENSE.md`, "Third-Party Licenses") and on the attribution surface (`/server/about`, or the README when the project has no web page) |
| **Per-record provenance** | When records come from several sources, every record or file carries a `source` key that names its entry in the third-party notices |
| **Unknown or unusable terms** | A licensed work the AI would obtain itself, whose license is unknown or forbids redistribution, is not used: the AI takes another or writes original content |
| **Generated content** | Content the AI writes at the owner's direction is the owner's, is listed under "Original content" on the attribution surface, and names no third party and never an invented source |
| **Project translations** | Strings translated for the project under the localization rule (by the AI or a human translator, "Localization and Translation" → "Translating") are the project's own work and need no source record; a human translator's pull request is under the project license. A translation copied from another project, a service or a third-party catalogue is third-party content and follows every row above |

## Licensing Policy

**This section is the one definition of the project's licensing.** Every other mention of a license in this document refers to it, and where one differs, this section wins.

### Three Licenses, Three Parts of `LICENSE.md`

| Part of `LICENSE.md` | Covers | License |
|----------------------|--------|---------|
| `# 1. Source Code` | This repository's own files | MIT (a standalone script project uses WTFPL) |
| `# 2. Built Binaries` | Every binary built from the repository, and every image, package and installer that holds one | GPL-3.0-or-later; AGPL-3.0-or-later when it includes an AGPL dependency |
| `# 3. Attributions` | Third-party code, data, fonts, icons and other content | Each its own license |

```markdown
# 1. Source Code

MIT License

Copyright (c) {year} {project_org}

(the MIT License text, verbatim)

# 2. Built Binaries

The binaries built from this repository, and the images and packages that hold them, are
distributed under the GNU General Public License, version 3 or later (GPL-3.0-or-later).
The source of each release is the tag it was built from: {repository_url}

(the GPL-3.0 text, verbatim)

# 3. Attributions

(embedded assets, upstream NOTICE files and every third-party dependency with its license)
```

- `distribution_license` (IDEA.md `## Project variables`) is the binary's license: unset means `GPL-3.0-or-later`. Image labels, package metadata and release notes name it. Source manifests and source file headers keep `MIT`.
- The source of every released binary is public at its release tag.
- An AGPL build shows a link to its source in the running application.

### Dependency Licenses

| Status | Licenses |
|--------|----------|
| Allowed, with attribution | `MIT`, `BSD-2-Clause`, `BSD-3-Clause`, `Apache-2.0` (also `WITH LLVM-exception`), `ISC`, `MPL-2.0`, `Zlib`, `BSL-1.0`, `Unicode-DFS-2016`, `Unicode-3.0`, `CC0-1.0`, `Unlicense`, `LGPL-2.1-*`, `LGPL-3.0-*`, `GPL-2.0-or-later`, `GPL-3.0-*` |
| Allowed only when IDEA.md names it | `AGPL-3.0-*` |
| Denied: cannot be combined with GPL-3.0 or not open source | `GPL-2.0-only`, `AGPL-1.0-*`, `SSPL-1.0`, `BUSL-*`, `Commons-Clause`, `Elastic-2.0`, `Confluent-Community-*`, `OpenSSL` (the old OpenSSL/SSLeay text), `BSD-4-Clause`, unknown or unclassified |

A dual-licensed dependency is accepted when any one alternative is allowed. Keep every upstream notice; an LGPL or GPL dependency also needs its license text and a link to its source. Independent manuals, datasets, fonts and images distributed alongside the application may keep their own licenses when every condition is met: record provenance and license per item.

**The check.** `cargo deny check licenses` matches complete SPDX identifiers, never prefixes: `GPL-2.0-or-later` is allowed, `GPL-2.0-only` is denied, and an ambiguous identifier must fail unless a scoped, reviewed exception proves the upstream terms permit it. `about.toml` accepts the same identifiers.

```toml
# deny.toml
[licenses]
allow = [
  "MIT", "BSD-2-Clause", "BSD-3-Clause", "Apache-2.0", "Apache-2.0 WITH LLVM-exception",
  "ISC", "MPL-2.0", "Zlib", "BSL-1.0", "Unicode-DFS-2016", "Unicode-3.0", "CC0-1.0", "Unlicense",
  "LGPL-2.1-only", "LGPL-2.1-or-later", "LGPL-3.0-only", "LGPL-3.0-or-later",
  "GPL-2.0-or-later", "GPL-3.0-only", "GPL-3.0-or-later",
]
# root certificate data only, never a blanket allow; LICENSE.md carries the agreement text
exceptions = [
  { crate = "webpki-roots", allow = ["CDLA-Permissive-2.0"] },
  # font data embedded by the GUI
  { crate = "epaint_default_fonts", allow = ["OFL-1.1", "Ubuntu-font-1.0"] },
]
```

An AGPL crate IDEA.md names gets its own per-crate entry in `exceptions`, never a blanket allow.

**Embedded fonts.** `epaint_default_fonts` (the `default_fonts` of `egui`) is font data under `OFL-1.1` and `Ubuntu-font-1.0`. Both are allowed for that crate only, in `deny.toml` and in `about.toml` (`[epaint_default_fonts] accepted = [...]`); `LICENSE.md` carries their texts.

## License Compliance

License compliance is enforced by tooling and gated in CI; it is not left to manual review.

### Required Tooling

| Tool | Purpose | Config file |
|------|---------|-------------|
| `cargo-deny` | Enforce the license allowlist / denylist; flag advisories; flag duplicate transitive crates | `deny.toml` (project root) |
| `cargo-about` | Generate the third-party attribution section of `LICENSE.md` from `Cargo.lock` | `about.toml` (accepted-licenses config) **and** `about.hbs` (Handlebars output template), both at project root |
| `cargo-cyclonedx` | Generate the SBOM (CycloneDX format) referenced in PART 5 → "Release Artifacts" and PART 10 → "Release Integrity" | (CLI flags; no separate config file) |

All three tools run inside `casjaysdev/rust:latest` — `rustfmt`, `clippy`, `cargo-audit`, `cargo-deny`, `cargo-tarpaulin`, and `cargo-llvm-cov` are pre-installed. Never install them in CI workflow `run:` steps.

### Allowed and Denied Licenses

The lists are in "Licensing Policy"; this section covers the tooling that enforces them.

### Root Certificate Data

`webpki-roots` is data under `CDLA-Permissive-2.0`, not code. The license asks one thing of whoever shares the data: make the text of the agreement available with it. So `LICENSE.md` lists the crate and carries the full agreement text, and both license tools get a scoped exception:

```toml
# deny.toml
[licenses]
exceptions = [
  { crate = "webpki-roots", allow = ["CDLA-Permissive-2.0"] },
  # font data embedded by the GUI
  { crate = "epaint_default_fonts", allow = ["OFL-1.1", "Ubuntu-font-1.0"] },
]

# about.toml
[webpki-roots]
accepted = ["CDLA-Permissive-2.0"]

[epaint_default_fonts]
accepted = ["OFL-1.1", "Ubuntu-font-1.0"]
```

### IDEA.md Exception Path

A project MAY use an AGPL crate only if **all** of:

1. `IDEA.md` adds (or extends) the `**License exceptions:**` block under `## Business logic`, naming the crate, the upstream license, and the rationale (IDEA.md keeps exactly three top-level sections — this is a block, never a new `##` section)
2. `IDEA.md ## Project variables` sets `distribution_license: AGPL-3.0-or-later`, and the release materials state it ("Licensing Policy")
3. README, `LICENSE.md`, and any user-visible "About" surface are updated to reflect the actual distribution license, not just the source license
4. `deny.toml` is updated with a scoped allow entry for the specific crate + version, not a blanket category unblock

There is no other path to use an AGPL crate; a denied license has none. Adding it to `deny.toml` without going through these steps is a spec violation.

### Required `Cargo.toml` Metadata

Every workspace member's `Cargo.toml` MUST include:

```toml
[package]
# current stable Rust edition declared in Cargo.toml (PART 5 → "Toolchain Rules")
edition      = "2024"
# MSRV pin matching rust-toolchain.toml (PART 5 → "Toolchain Image")
rust-version = "1.XX"
# or the SPDX expression for the IDEA.md-declared license
license      = "MIT"
authors      = ["…"]
repository   = "…"
# follows the official-site precedence chain in PART 6 → "Metadata Priority Rules / Official Site": site.txt > IDEA.md `official_site` > documented env override > empty
homepage     = "…"
description  = "…"
```

The `license` field uses an SPDX expression. Do not set `license-file`; `LICENSE.md` is the canonical attribution document for this project, not a Cargo `license-file` target. A non-SPDX project license requires an IDEA.md exception that documents how the project license is declared and shipped.

### Generation Pattern

`LICENSE.md` has two regions:

```markdown
<!-- HAND-WRITTEN: the three parts of "Licensing Policy", upstream NOTICE files, embedded asset notices -->

# 1. Source Code

(MIT text here)

# 2. Built Binaries

(GPL-3.0-or-later statement, source location and GPL-3.0 text)

# 3. Attributions

## Embedded Assets

(font / icon / locale attributions here)

## Upstream NOTICE Files

(verbatim NOTICE / COPYING from any vendored C dependency)

<!-- GENERATED: third-party crate attributions -->
<!-- Generated by cargo-about from Cargo.lock — do not edit by hand -->

## Third-Party Crate Attributions

(cargo-about output here)
```

The generated region is regenerated on every dependency change. The hand-written region is preserved across regenerations. The header line names the lock file and nothing else that varies: it carries no commit hash (a commit cannot contain its own hash) and no date, so a regeneration without a dependency change is byte-identical and the drift check compares the whole region. The tool writes the header itself (`about.hbs` emits it as its first line).

### User-Visible Attribution Surface

Embedded license data MUST be reachable by the user at runtime, not just shipped in the source repo:

- **CLI**: `--licenses` (alias: `--credits`) prints the full embedded `LICENSE.md` to stdout
- **TUI**: a "Licenses" / "Credits" entry in the help / about screen, scrollable
- **GUI**: an "About → Open Source Licenses" entry that opens a scrollable view of the full text

All three surfaces read the same `LICENSE.md` blob embedded at compile time via `include_str!` (PART 0 → "Self-Contained Assets"). The version, commit ID, and build date (derived from `BUILD_EPOCH` via `build_date()`, PART 6) are shown alongside.

### CI Gate (mandatory)

The canonical CI invocation lives in PART 10 → "Suggested CI Steps" (the `cargo deny check …` command and the `cargo about generate --all-features about.hbs` + `sed`/`diff` drift check). This section defines the **policy**; PART 10 owns the script template. Do not duplicate the commands here when editing — keep PART 10 as the single source.

Drift between `Cargo.lock` and the generated section of `LICENSE.md` is a CI failure, not a warning. The lockfile is the source of truth for what licenses we ship, and `LICENSE.md` MUST match it.

## Documentation Style

- Keep docs precise and operational
- Prefer command snippets that actually match the Rust project layout
- If GUI/TUI/CLI differ in behavior, document the differences explicitly

---

# PART 12: CHECKLISTS

## Bootstrap Checklist

- [ ] `IDEA.md` exists
- [ ] `IDEA.md` has `## Project description`
- [ ] `IDEA.md` has `## Project variables`
- [ ] `IDEA.md` has `## Business logic`
- [ ] `project_name`, `project_org`, `internal_name`, and `internal_org` exist
- [ ] If a pre-existing `CLAUDE.md` or `.claude/CLAUDE.md` existed, project-specific content was migrated into IDEA.md
- [ ] `CLAUDE.md` / `.claude/CLAUDE.md` are short loaders, not duplicate specs
- [ ] `AGENTS.md` exists at project root as an exact copy of `CLAUDE.md` (real file, not a symlink)
- [ ] `.claude/memory/` directory exists (with an empty `MEMORY.md` index if no entries yet) and is committed, not gitignored
- [ ] `release.txt` is read only by the Makefile for local builds
- [ ] `site.txt` exists only if there is a real official site URL
- [ ] `docker/Dockerfile` (always, when project ships a container), `docker/Dockerfile.dev` (project-specific — when a debug-mode image is shipped), `docker/docker-compose.yml`, `docker/docker-compose.dev.yml`, `docker/docker-compose.test.yml`, and `docker/rootfs/usr/local/bin/entrypoint.sh` exist as needed; `Dockerfile` is the runtime image
- [ ] `.dockerignore` exists at project root with Rust-specific entries (`target/`, plus the standard exclusions from `dockerfile_conventions.md` → ".dockerignore")
- [ ] `docker/Dockerfile.build` does not exist unless a genuine custom need justifies it (then `FROM casjaysdev/rust:latest`, the reason in a comment at its top) — Rust projects use `casjaysdev/rust:latest` by default
- [ ] If IDEA.md documents a `*-sys` exception requiring system dev libs at build time, only the minimum set needed by that crate is added to the image — by default the image carries no GUI-stack C dev libs (PART 0 → "Rust-Only Application")
- [ ] If GUI is in scope, X11 and Wayland forwarding sample commands are documented and work against real Xorg/XWayland and Wayland sessions
- [ ] `rust-toolchain.toml` pins the toolchain; `.cargo/release-paths.toml` remaps paths and sets the static-link rustflags of the four statically linked targets for release builds; no `.cargo/config.toml` sets `+crt-static`
- [ ] `Cargo.toml` release profile uses `opt-level = "z"`, `lto = true`, `codegen-units = 1`, `strip = true`, `panic = "abort"`
- [ ] Repo has `assets/` (build-time source) and a Rust embedding module (`include_bytes!` / `rust-embed`) wiring it into the binary
- [ ] No source files in any language other than Rust contribute to the binary (small Docker shell helpers excepted)
- [ ] `Makefile` exists with exactly the targets `build`, `release`, `docker`, `test`, `lint`, `clean`, `help`
- [ ] `deny.toml` exists at project root with the spec's default allowlist / denylist (PART 11 → "License Compliance")
- [ ] `about.toml` and `about.hbs` exist at project root and `cargo-about` produces the third-party attribution section
- [ ] `cargo-deny`, `cargo-about`, and `cargo-cyclonedx` are pre-installed in the Docker image
- [ ] `Cargo.toml` for every workspace member sets `[package].license`, `authors`, `repository`, `description`
- [ ] `LICENSE.md` has the hand-written region (source and binary licenses, upstream NOTICE files, embedded asset notices) AND the generated region (cargo-about output) clearly delimited

## Implementation Checklist

- [ ] `ci.yml` and `release.yml` use `container: image: casjaysdev/rust:latest` — no `ensure-build-image` pre-flight, no `build-toolchain.yml` (a justified `docker/Dockerfile.build` replaces this with its pulled `:build` image)
- [ ] Core logic is shared across the GUI, TUI and CLI surfaces declared in IDEA.md
- [ ] Runtime mode auto-detect follows GUI → TUI → CLI priority among the surfaces declared in IDEA.md
- [ ] If GUI is declared, it is not auto-selected in SSH/MOSH/remote-shell contexts
- [ ] If GUI is in scope, both X11 and Wayland backends are supported and runtime-selected
- [ ] Display I/O loads no C library: X11 via `x11rb`, Wayland via `wayland-client` without `client_system`
- [ ] If TUI is declared, it is avoided for `TERM=dumb`, non-TTY, and plain-output contexts
- [ ] If CLI is declared, it works for non-interactive/scripted use
- [ ] If CLI is declared, `--shell completions` and `--shell init` work in every supported shell, and completion works in any position and order
- [ ] Privilege escalation is optional and explicit-request only
- [ ] Config/data/cache/log paths use per-user defaults unless system scope was explicitly requested
- [ ] One stable temp root is `${TMPDIR:-$HOME/.local/tmp}/{project_org}/{internal_name}/`; build, test, and CI reuse the canonical Rust caches, and run-specific children are removed after use
- [ ] All assets (fonts, icons, themes, default config, schemas, locales) are embedded at compile time
- [ ] Dependencies are pure Rust where a viable pure-Rust crate exists (PART 5 → "Pure-Rust Library Stack"); each `*-sys` crate is justified in IDEA.md and statically linked
- [ ] `cargo tree` was reviewed — no surprise transitive `*-sys` dependencies
- [ ] Every AGPL code dependency has the required license review and scoped exception; `distribution_license` reflects the actual application distribution license only when that license changes (PART 11 → "License Compliance")
- [ ] Each declared interactive surface exposes licenses: CLI `--licenses`, TUI "Licenses" entry, GUI "About → Open Source Licenses" — all reading the same embedded `LICENSE.md`
- [ ] App runs end-to-end from the binary alone on an air-gapped machine — no first-run downloads
- [ ] No plugin or runtime extension loading from disk unless IDEA.md defines a hardened plugin contract
- [ ] `release.txt` / `site.txt` precedence is preserved
- [ ] Docs and examples use Cargo/Rust terminology — wrapped in Docker invocations
- [ ] No build/test/run instructions tell the user to invoke cargo on the host
- [ ] If IDEA.md declares an RFC protocol daemon: the PART 14 daemon checklist passes
- [ ] The instance model of "Instance Models" is implemented: a single-instance app hands a second launch to the running one; many-instance apps write shared state atomically
- [ ] If IDEA.md declares a local client/server (IPC) split: sockets live in `$XDG_RUNTIME_DIR/{project_name}/` with `0700`/`0600` modes, the main-socket registry model is implemented, and no TCP listener exists (PART 2 → "Local Client/Server (IPC) Mode")
- [ ] Keep project work inside `{project_dir}`; paths outside it are not governed by this template, and must not be inspected or changed as a workaround
- [ ] Research uncertain or changing facts using current authoritative documentation, standards/RFCs, release notes, security advisories/CVEs, or other relevant sources before deciding
- [ ] Declared RFC protocol daemons use the conventional service log filenames and applicable RFC/ecosystem formats; configurable format selection is provided where multiple formats exist, and routine protocol failures do not create per-request webhooks or operator alerts
- [ ] Default executable identity is `{project_name}`; an explicit IDEA.md rename is reflected consistently in the executable and its help/version identity, and any separately declared `{project_name}-agent` keeps its documented role name
- [ ] Report completion only after all applicable AI.md requirements and IDEA.md features are implemented, all required tests and validation gates pass, and the change is committed; never skip or weaken a gate to make it pass

## Quality Checklist

All gates run inside the project Docker image — never on the host.

**Commit-time lint gate:** the primary session runs the linter, through the project's configured gate runner if it has one:

```bash
docker run --rm \
    --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
    -v "$PWD":/work -w /work casjaysdev/rust:latest \
    cargo clippy --workspace --all-targets --all-features -- -D warnings
```

Do not delegate this gate: lint-agent reports do not count. Fix every finding and
rerun the lint gate until it passes.

- [ ] `cargo fmt --all --check` (Docker-wrapped)
- [ ] `cargo clippy --workspace --all-targets --all-features -- -D warnings` (Docker-wrapped)
- [ ] `cargo test --workspace --all-features` (Docker-wrapped)
- [ ] `cargo doc --workspace --no-deps` (Docker-wrapped)
- [ ] `cargo deny check licenses advisories bans sources` passes (Docker-wrapped)
- [ ] `cargo about generate` output matches the generated region of `LICENSE.md` (Docker-wrapped diff check)
- [ ] If GUI is in scope: smoke test exercised under both X11 and Wayland forwarding
- [ ] Tests cover every new or changed observable behavior required by the spec; no test or gate is skipped or weakened to make it pass

## Security Checklist

- [ ] No hidden telemetry
- [ ] No secrets in logs
- [ ] `.github/trufflehog-exclude.txt` exists and lists only `AI.md`, `Cargo.lock` and the fixtures directory `tests/fixtures/` (plus any other non-production file, with a reason in its commit)
- [ ] No automatic privilege escalation
- [ ] No unsafe downloaded-code execution
- [ ] Dependency/license/security checks remain enabled

## No Migrations and Reset Checklist

- [ ] The migration list and its runner exist, with a fixture test, and the list is empty: no migration step, conversion, backfill or legacy key handling ("No Migrations")
- [ ] Every table is written in its final form; no `ADD COLUMN` older than the reset cutoff
- [ ] The version is recorded at first run as `spec_version`
- [ ] The reset exists only when `SPEC.md` sets `app_reset` truthy or a `reset_floor`; `AppReset`, `AppResetCutoff` and `AppResetFloor` are build-time constants and a test fails when they disagree with `SPEC.md`; an install older than the floor is reset with `app_reset` off
- [ ] A database is SQLite in `{data_dir}/db/`

## Release Checklist

- [ ] CI version comes from the pushed tag (a leading `v` or `V` stripped); only the Makefile reads `release.txt`
- [ ] Official site comes from `site.txt` when present
- [ ] Release notes match actual changes
- [ ] Aggregate `sha256.txt` and `sha512.txt` manifests are published as release assets, covering every other artifact and excluding both manifests from their lists
- [ ] Each default release artifact is a single statically linked binary with no companion `.so` / `.dylib` / `.dll` / asset bundle
- [ ] Static-linkage check (`ldd` / `llvm23-otool -L` / `llvm23-objdump -p`) was run and recorded for every default artifact
- [ ] `LICENSE.md` regenerated and committed if `Cargo.lock` changed; CI license-drift check is green
- [ ] Release materials accurately identify the project license and separately licensed components; required copyleft, source, relinking, replacement, and notice obligations are met
- [ ] Artifact filenames follow `{project_name}-{platform}-{arch}{.ext}` with `-musl`/vendor/ABI tokens stripped
- [ ] Artifacts cover the supported target matrix declared in IDEA.md (defaults: `{project_name}-linux-{amd64,arm64}`, `{project_name}-windows-{amd64,arm64}.exe`, `{project_name}-darwin-{amd64,arm64}`); a declared agent has matching `{project_name}-agent-{platform}-{arch}{.ext}` artifacts
- [ ] SBOM generated via `cargo-cyclonedx` and published with the release; provenance/attestation included when the platform supports it
- [ ] Packaging metadata matches the GUI/TUI/CLI surfaces declared in IDEA.md

## Review Gates

These are constraints to check against AI.md, IDEA.md, project data and current authoritative sources, not automatic stop-and-ask triggers. Resolve them using the documented authority and type rules; ask only when a project-specific behavior choice remains undefined after that review. Irreversible changes require the confirmation defined by the applicable safety rules.

- required project variables cannot be proven
- migration would discard meaningful project-specific content
- privileged/system-wide action is needed but was not explicitly requested
- licensing or security policy conflict cannot be resolved from the spec
- requested behavior contradicts documented product scope in IDEA.md
- a proposed dependency would force a non-Rust source file into the build, dynamic linking into the release binary, or a runtime asset alongside the binary
- a feature request implies shipping multiple files, an installer-only flow, or a first-run download
- a proposed GUI toolkit only supports X11 or only supports Wayland — not both
- a proposed AGPL or unlisted-license code dependency — review its exact integration and obligations before adding it; independently bundled content follows the item-level provenance and license rules (PART 11 → "License Compliance")

## Success Criteria

A compliant Rust project following this specification:
- is driven by `IDEA.md` project variables while `AI.md` stays read-only
- preserves the governance/documentation discipline of this specification
- models a single-binary, fully self-contained Rust application built around GUI / TUI / CLI surfaces (plus the conditional RFC protocol daemon mode of PART 14 and the conditional local client/server IPC mode of PART 2)
- ships exclusively Rust source code (small Docker shell helpers excepted)
- produces one default statically linked binary per target with all assets embedded
- runs end-to-end from the binary alone on an air-gapped machine
- supports both X11 and Wayland on Linux when GUI is in scope (a BSD GUI is not supported yet)
- builds, tests, and runs only inside the project's Docker image — never on the host
- auto-selects GUI, then TUI, then CLI using environment-aware detection
- uses optional explicit privilege escalation only when requested
- uses Rust/Cargo tooling (via `make` targets and Docker) consistently across development, testing, and CI/CD

---

# PART 13: IDEA.md REFERENCE

**NEVER modify this PART. Read-only reference for IDEA.md structure.**

The canonical layout, variable rules, immutability constraints, and migration procedure are defined at the top of this file under "IDEA.md Required Layout" (the section preceding PART 0). PART 13 here is the worked-example reference — every example below uses the same three-section structure.

---

## IDEA.md Structure

Every IDEA.md has exactly three top-level sections, in this order:

1. `## Project description` — free-form prose: what the project is, who uses it, what problem it solves
2. `## Project variables` — `key: value` lines that provide the canonical values AI.md resolves for `project_name`, `project_org`, `internal_name`, `internal_org`, etc.
3. `## Business logic` — features, data models, user flows, trust boundaries, abuse cases, platform constraints, security assumptions (WHAT, not HOW)

See "IDEA.md Required Layout" at the top of this file for the authoritative rules: variable-key naming, the stable `internal_name` / `internal_org` rule, the missing-value setup flow, and the migration procedure for legacy `CLAUDE.md` files.

---

## IDEA.md Template

```markdown
## Project description

{Brief description of what this project does, its primary users, and what problem it
solves. Free-form prose, 1–3 paragraphs.}

## Project variables

project_name:     {project_name}
project_org:      {project_org}
# STABLE — equals project_name on first install; change only on an explicit rename or fork reset
internal_name:    {project_name}
# STABLE — equals project_org on first install; change only on an explicit rename or fork reset
internal_org:     {project_org}
app_name:         {App Display Name}
crate_name:       {project_name}
official_site:    {full URL with scheme as the user gave it — or empty (the default; never invented)}
maintainer_name:  {Maintainer Name — defaults to {project_org} if unset}
maintainer_email: {maintainer@example.com — or empty; used only if set}

## Business logic

**Target users:**
- {User type 1}
- {User type 2}

**Surfaces (declare which apply — see PART 2 → "GUI/TUI/CLI Capability Rule"):**
- GUI: {yes / no — and on which platforms}
- TUI: {yes / no}
- CLI: {yes / no}

**Features:**
- **{Feature category 1}**: {brief description}
- **{Feature category 2}**: {brief description}

**Data models:**
- {Entity}: {fields and meaning, where stored}

**User flows:**
- {Flow}: {step 1 → step 2 → outcome}

**Business rules:**
- {Validation, constraint, invariant}

**Platform constraints:**
- {OS support, hardware requirements, display-server requirements}

**Trust boundaries & abuse cases:**
- {Untrusted input source → where it is validated / what trusts what}
- {Abuse case: what a hostile input or user could attempt → expected mitigation posture}

**Security exceptions:** {intentionally allowed security-sensitive choice + documented reason — or `none`}

**Outbound network use (if any — see PART 9 → "Security-First Design"):**
- {Remote service consumed, purpose, auth model}

**Stored data location (per-user — see PART 4 → "Path Rule"):**
- {What is stored at the per-user paths}

**License exceptions (always present — write `none` when no AGPL or vendored-C dep is used; see PART 11 → "License Compliance"):**
- {crate, upstream license, rationale, `distribution_license` consequence if applicable}

### Terminology

{Only when the project has terms of its own; otherwise omit this subsection.}

| Term | Meaning | Not |
|------|---------|-----|
| {term} | {one sentence} | {words never used for it, or —} |
```

**Rules for the example contents above:**

- No implementation details — describe behavior, not algorithms or libraries. AI.md PARTs 0–11 define HOW; PART 12 verifies compliance.
- This specification targets GUI / TUI / CLI applications (PART 0 → "One Coherent Product").
- Cross-reference AI.md PARTs by number for any pattern that already exists there (Docker → PART 5, security → PART 9, license exceptions → PART 11, etc.).
- `internal_name` and `internal_org` are stable after first set and reset only on an explicit rename or at a fork's first setup (see "IDEA.md Required Layout" → Project variables rules).

---

## IDEA.md Examples

**Example 1: Notes (GUI + CLI, fully offline)**

```markdown
## Project description

A local-first notes application with a native GUI for daily use and a CLI for scripting.
Notes are stored on the user's machine — no cloud sync, no telemetry, fully offline.

## Project variables

project_name:     notes
project_org:      casjay
internal_name:    notes
internal_org:     casjay
app_name:         Notes
crate_name:       notes
official_site:    https://notes.example.com
maintainer_name:  Jane Doe
maintainer_email: jane@example.com

## Business logic

**Target users:**
- Individual users wanting a fast, offline notes app
- Power users scripting note creation / search via shell

**Surfaces:**
- GUI: yes (Linux X11 + Wayland, macOS, Windows)
- TUI: no
- CLI: yes (`notes new`, `notes search`, `notes ls`)

**Features:**
- **Note management**: create, edit, archive, delete with markdown support
- **Search**: full-text search across all notes
- **Organization**: tag-based grouping; no folders
- **Export**: dump notes to a directory of `.md` files

**Data models:**
- Note: id, title, body (markdown), tags[], created_at, updated_at

**User flows:**
- Quick capture: Ctrl+N opens compose → write → Ctrl+S saves → return to list
- Search: Ctrl+K opens overlay → type → live-filter results

**Business rules:**
- Archive is reversible; delete is permanent
- All edits are local; no network
- Title can be empty; body cannot

**Platform constraints:**
- GUI requires X11 or Wayland on Linux (PART 0 → "X11 AND Wayland Are Both Required"); a BSD GUI is not supported yet
- No internet access required; works fully offline (PART 0 → "Self-Contained Assets")

**Trust boundaries & abuse cases:**
- All data is local and owned by the user; the only untrusted input is imported markdown, which is parsed for rendering and never executed
- Abuse case: a crafted markdown file targeting the parser → memory-safe parsing, no HTML/script execution, size limit on import

**Security exceptions:** none

**Outbound network use:** none

**Stored data location (per-user):**
- Notes database: `~/.local/share/casjay/notes/db/notes.db`
- Config: `~/.config/casjay/notes/config.toml`
- Cache: `~/.cache/casjay/notes/`

**License exceptions:**
- `rusqlite` with `bundled` feature for the local notes database. Pure-Rust alternative (`limbo`) is not yet stable for production; statically vendored SQLite C is acceptable per PART 0 → "Rust-Only Application" exception path. The binary stays GPL-3.0-or-later.
```

**Example 2: Feeds (TUI + CLI, consumes a remote API)**

```markdown
## Project description

A terminal-first RSS / Atom feed reader. Subscribes to feeds, fetches new items in the
background, and presents them in a keyboard-driven TUI. A `feeds` CLI exposes the same
operations for automation.

## Project variables

project_name:     feeds
project_org:      casjay
internal_name:    feeds
internal_org:     casjay
app_name:         Feeds
crate_name:       feeds
official_site:
maintainer_name:  Jane Doe
maintainer_email: jane@example.com

## Business logic

**Target users:**
- Terminal-first users who follow many feeds
- Anyone wanting offline-friendly RSS reading without a hosted service

**Surfaces:**
- GUI: no
- TUI: yes (primary)
- CLI: yes (`feeds add`, `feeds sync`, `feeds export`)

**Features:**
- **Subscription**: add / remove / rename feeds; OPML import / export
- **Sync**: fetch all feeds in parallel; respect HTTP cache headers
- **Reading**: keyboard navigation; mark read / unread; star items
- **Filtering**: by feed, by tag, by unread state

**Data models:**
- Feed: id, url, title, last_etag, last_modified, last_synced
- Item: id, feed_id, guid, title, body, published_at, read, starred

**User flows:**
- Launch → background sync starts → pick a feed → arrow keys to navigate → Enter to read
- `feeds sync` from cron pulls new items without launching the TUI

**Business rules:**
- Items are deduplicated by GUID within a feed
- Sync respects ETag / Last-Modified to avoid re-fetching unchanged feeds
- Network failures degrade gracefully (read-only mode over cached items)

**Platform constraints:**
- TUI requires a TTY (PART 3 → "Smart Detect Rules"); for headless cron use the `feeds sync` CLI subcommand

**Trust boundaries & abuse cases:**
- Remote feed content (XML/HTML) is fully untrusted → hardened parsing, HTML sanitized to text, scripts and external resource loads never executed
- Feed URLs are user-supplied → fetched over HTTPS only; non-HTTP schemes refused; no credentials attached
- Abuse case: a hostile feed serving oversized or decompression-bomb responses → response size and time limits on sync

**Security exceptions:** none

**Outbound network use:**
- HTTPS GET to feed URLs the user adds. TLS via `rustls` (PART 9 → "Security-First Design"). No telemetry, no tracking, no third-party analytics.

**Stored data location (per-user):**
- Feed / item database: `~/.local/share/casjay/feeds/db/feeds.db`
- Config: `~/.config/casjay/feeds/config.toml`
- Cache (article bodies, images): `~/.cache/casjay/feeds/`

**License exceptions:**
- `rusqlite` with `bundled` feature for the local feeds database. Same rationale as the Notes example. The binary stays GPL-3.0-or-later.
```

**Example 3: dotctl (CLI only, manages dotfiles)**

```markdown
## Project description

A small CLI for managing user dotfiles: stow / unstow symlinks, version-pin individual
files, and verify that what is on disk matches what the user committed.

## Project variables

project_name:     dotctl
project_org:      casjay
internal_name:    dotctl
internal_org:     casjay
app_name:         dotctl
crate_name:       dotctl
official_site:
maintainer_name:  Jane Doe
maintainer_email: jane@example.com

## Business logic

**Target users:**
- Developers managing dotfiles across multiple machines

**Surfaces:**
- GUI: no
- TUI: no
- CLI: yes (`dotctl link`, `dotctl unlink`, `dotctl status`, `dotctl diff`)

**Features:**
- **Link / unlink**: create or remove symlinks from a dotfiles repo into the user's home
- **Status**: report which managed files match, differ, or are missing
- **Diff**: show the diff between repo and on-disk versions
- **Atomic apply**: link operations are dry-run-able and reversible

**Data models:**
- ManagedFile: source_path (in repo), target_path (in home), state (linked / unlinked / divergent)

**User flows:**
- `dotctl status` shows the current state matrix
- `dotctl link --dry-run` previews what would change; `dotctl link` applies it

**Business rules:**
- Never overwrite a regular file without explicit `--force`
- Symlinks are created relative to the dotfiles repo so the home directory remains portable

**Platform constraints:**
- POSIX-style filesystem operations; Windows support uses real NTFS symlinks via `std::os::windows::fs::symlink_file` / `symlink_dir` (not junctions — a separate reparse-point mechanism), which require Developer Mode or elevated privileges to create

**Trust boundaries & abuse cases:**
- Repo contents are the user's own but treated as untrusted path input: every target path is validated to resolve inside `$HOME`
- Abuse case: a repo entry attempting path traversal (`../../etc/...`) or a symlink escape outside `$HOME` → refused; nothing outside `$HOME` is ever written

**Security exceptions:** none

**Outbound network use:** none

**Stored data location (per-user — PART 4 → "Path Rule"):**
- Config: `~/.config/casjay/dotctl/config.toml`
- State (last known link map): `~/.local/share/casjay/dotctl/state.json`

**License exceptions:** none
```

---

# PART 14: RFC PROTOCOL SERVER / DAEMON MODE (CONDITIONAL)

**This PART applies only when IDEA.md `## Business logic` declares the project an RFC protocol server (daemon). If it does not, this PART is inert and adds no requirements.**

**Local client/server (IPC) applications — tmux/nvim-style Unix-socket splits — are NOT protocol daemons and never use this PART**; they are governed by PART 2 → "Local Client/Server (IPC) Mode".

## What This Mode Is

A protocol daemon is an infrastructure server in the tradition of nginx/httpd/caddy (HTTP), proftpd/vsftpd (FTP), postfix/exim (SMTP), dovecot (IMAP/POP3), squid (HTTP proxy), or bind/unbound (DNS). It is still a single-binary application under this specification — it is NOT an API server and NOT a web frontend server:

| Type | Speaks | Governing spec |
|------|--------|----------------|
| API server | JSON/REST over HTTP for its own API | the API server specification |
| Full-stack web server | its own HTML frontend + optional REST | the web server specification |
| **Protocol daemon (this PART)** | **a standard wire protocol, exactly as its RFC defines** | this specification + this PART |

**Every listening socket speaks a standard, RFC-governed wire protocol. The daemon never exposes an invented protocol, and never mixes non-protocol traffic (dashboards, JSON APIs, health endpoints) into protocol sockets.**

## IDEA.md Declaration

IDEA.md `## Business logic` MUST declare:
- that the project is a protocol server (daemon)
- every protocol implemented, with its governing RFC numbers
- which optional protocol extensions are in scope

Example:

```markdown
### Protocols

| Protocol | RFCs | Extensions |
|----------|------|------------|
| SMTP (MTA) | RFC 5321, RFC 5322 | STARTTLS (RFC 3207), AUTH (RFC 4954), 8BITMIME (RFC 6152) |
| Submission | RFC 6409 | — |
```

## RFC Conformance Rules

| Rule | Detail |
|------|--------|
| **The RFC is the contract** | Wire behavior implements the RFCs IDEA.md declares. RFC 2119/8174 key words apply: RFC MUST requirements are hard gates; any SHOULD-level deviation requires an IDEA.md entry with reasoning |
| **Never invent wire protocols** | No proprietary commands, replies, or framing on protocol sockets |
| **Extensions via the protocol's own mechanism** | ESMTP EHLO keywords, IMAP CAPABILITY, FTP FEAT, HTTP headers/upgrade — advertised through the protocol's negotiation, declared in IDEA.md |
| **Protocol constants from the RFC** | Reply codes, status codes, and grammar come from the RFC — never invented values |
| **Interop is the ground truth** | Conformance is verified against real-world clients, not only unit tests |

## Common Protocol → RFC Map (Reference Only — IDEA.md's Declared List Governs)

| Protocol | Core RFCs | Example daemons |
|----------|-----------|-----------------|
| HTTP/1.1 | 9110, 9111, 9112 | nginx, httpd, caddy |
| HTTP/2 · HTTP/3 | 9113 · 9114 | nginx, caddy |
| HTTP proxy (CONNECT) | 9110 | squid |
| FTP | 959, 2228, 3659 | proftpd, vsftpd |
| SMTP / submission | 5321, 5322, 6409 | postfix, exim |
| IMAP4rev2 / POP3 | 9051 (3501), 1939 | dovecot |
| DNS | 1034, 1035 | bind, unbound |
| TLS / STARTTLS | 8446, 3207 | — |
| WebSocket | 6455 | — |

## Runtime Model

| Rule | Detail |
|------|--------|
| **Serve entrypoint** | `{project_name} serve` starts the daemon; IDEA.md may define aliases |
| **Foreground only** | The process runs in the foreground and never self-daemonizes (no fork/detach) — systemd or the container runtime supervises it |
| **UI mode** | `serve` forces CLI mode; the GUI/TUI auto-detect of PART 3 never applies to a service process. Optional GUI/TUI surfaces are management consoles over the same shared core |
| **Console output** | Startup banner, then console silence in normal operation — protocol traffic and periodic work log to files only; the console shows WARN/ERROR |

## Signals & Lifecycle

| Signal | Action |
|--------|--------|
| `SIGTERM` / `SIGINT` | Graceful shutdown: stop accepting, drain active sessions up to `daemon.shutdown_timeout` (default 30 seconds), then exit 0 |
| `SIGHUP` | Reload config and TLS certificates without dropping established sessions; if the new config is invalid, keep running on the old config and log ERROR |
| `SIGUSR1` | Reopen log files (for external rotation tooling; built-in rotation per PART 7 still applies) |

Signal handling uses `tokio::signal` (async runtimes) or `signal-hook` (sync daemons).

**`--config-test` (`-t`) is REQUIRED:** parse and validate the full config, print errors to stderr, exit 0 (valid) or 78 (invalid, `EX_CONFIG`) — mirrors `nginx -t`. It never touches sockets or running state.

## Sockets, Ports & Privileges

- IPv4 + IPv6 listeners (dual-stack by default; per-listener config)
- IANA standard port defaults for the protocol; every listener configurable
- **Privileged ports (<1024): bind first, then drop privileges** — target credentials are resolved before the drop, and the daemon never continues running as root after binding (`nix` crate setuid/setgid pattern)
- TLS: cert/key paths in config, reloaded on SIGHUP; implicit TLS vs STARTTLS per the protocol's RFC

## Health & Metrics Sidecar (Optional — OFF by Default)

```yaml
daemon:
  # Seconds to drain active sessions on SIGTERM
  shutdown_timeout: 30
  sidecar:
    # OFF by default — protocol sockets stay pure protocol
    enabled: false
    # Loopback only unless explicitly configured otherwise
    address: 127.0.0.1
    # REQUIRED when enabled — no implicit default port
    port: 0
```

| Rule | Detail |
|------|--------|
| **Disabled = no HTTP listener** | When `sidecar.enabled: false` (default), the daemon opens no HTTP socket at all |
| **Health route** | `GET /server/healthz`, no token: JSON `{"status": "healthy"|"degraded"|"unhealthy", "version": "...", "uptime": "...", "timestamp": "RFC 3339"}`; `200` for `healthy` and `degraded`, `503` for `unhealthy` |
| **Metrics routes** | `GET /server/metrics/{service}`: `prometheus` is the text exposition of every metric, `grafana` an importable dashboard JSON covering those metrics, `loki` a JSON delivery status of the local Loki sink (`enabled`, `last_success`, `last_error`) with no log content, URL or credential. Another service name is `404` |
| **Metrics auth** | Each service has its own bearer token (`daemon.sidecar.token.{service}`), generated on first start when unset, stored `0600` and compared in constant time; a missing or wrong token is `401`. The sidecar never proxies Loki queries or log pushes |
| **Loopback bind** | `127.0.0.1` by default; binding a non-loopback address requires explicit config |
| **Never on protocol sockets** | Health/metrics never ride the protocol listeners — even when the daemon's protocol is HTTP itself, the sidecar is a separate listener |

**Health-test verdict:** Transport success and health success are separate assertions. HTTP `200` means the response follows the HTTP mapping; it does not mean the reported state is `healthy` because `degraded` intentionally also returns `200`. A test expecting full health MUST parse the documented response and assert `status == "healthy"`, plus assert that every component the fixture declares required and enabled has reached its documented ready/`ok` state. A degradation test passes only when it explicitly expects `degraded` and asserts the corresponding check or reason. `curl -f`, HTTP `200`, or an installed executable alone is never a full-health pass. If a documented outbound-network `SKIP` applies, report the overlay test as skipped, not fully healthy.

**Unexpected `degraded` diagnosis:** Read `degraded_reasons`, non-`ok` `checks.*`, and related `features.*` states when the response defines them; otherwise inspect the health contract's diagnostics and related service logs. Confirm the fixture enables the component and the runtime image contains its required package/executable for the service's runtime user. Then confirm the service actually starts with the expected configuration, permissions, ports and connectivity, and reaches readiness within the documented timeout. Verify the health handler observes and aggregates that actual readiness. Fix the image dependency, fixture configuration, service startup/lifecycle, or health implementation/probe as indicated. Never make a healthy-path test pass by accepting `degraded` or masking an unavailable required component.

## Protocol Logging

- Each implemented protocol records transaction/access outcomes and errors in files and record formats that follow its applicable RFC or authoritative standard where defined, and otherwise the established conventions of the target platform and protocol ecosystem. Keep records in one conventional service log when that is the established layout (for example, mail queue, connection and delivery outcomes in `maillog` or `mail.log`); use separate streams when the ecosystem distinguishes them, such as HTTP access/error logs and DNS query, query-error and zone-transfer logs. HTTP access formats may use Apache Common, Apache Combined, Nginx-compatible or JSON; FTP transfer logs may use `xferlog`. Never claim a filename is RFC-mandated unless the RFC says so, and do not create logs for undeclared protocols.
- Protocol-format requirements do not override "Secrets and Sensitive Data": redact secret values before serialization while retaining the required record shape and field order. Use the format's missing-value marker for redacted fields. Access logs record every field of the selected format, including the client IP (unmodified), request method and path, status, response size, User-Agent and Referer; never add credentials, cookies, request bodies or arbitrary headers, and redact sensitive query parameters.
- Configure each declared service log stream with `logging.protocol.{service_id}.{log_id}.file` and `logging.protocol.{service_id}.{log_id}.format`. `{service_id}` identifies the implemented protocol service; `{log_id}` identifies one declared stream such as `queries`, `query-errors`, `xfer-in`, `xfer-out`, `access` or `error`. Both are lowercase slugs using `[a-z0-9_-]+`, with no dots or slashes, so `protocol.{service_id}.{log_id}` is an unambiguous log type. Give each stream its own documented conventional filename, unique safe configurable basename (no path separators or traversal), format default and allowed formats under the platform log directory. Apply this template's rotation/retention schema to every stream.
- Routine query, transaction, delivery and peer-connection failures are logged at the appropriate severity in the corresponding service log stream and follow the protocol response/retry behavior; they do not each trigger an operator email, webhook or alert, including for a failed DNS lookup or a mail relay connection failure. Only independent product or security events defined by IDEA.md or this template, or sustained service-level changes with defined trigger, deduplication and recovery rules, may alert; routine protocol transaction outcomes are never such alerts.
- The wire is a machine surface: protocol bytes are exactly what the RFC prescribes — the human-readable formatting rules of PART 7 apply to CLI/status/TUI/GUI output only, never to wire output

## Testing

- Every implemented RFC MUST requirement has a conformance test; SHOULD-level behavior is tested when in scope
- Interop smoke tests run in `docker/docker-compose.test.yml` against real clients (`curl` for HTTP, `lftp` for FTP, `swaks` for SMTP, `openssl s_client` for TLS, `dig` for DNS)
- Malformed-input tests: negative/fuzz cases return the RFC-mandated error replies and never crash the daemon
- A failed RFC MUST requirement is a bug — never a documented quirk

## Daemon Checklist

- [ ] IDEA.md declares protocols, RFC numbers, and in-scope extensions
- [ ] All wire behavior traces to the declared RFCs; no invented commands, replies, or framing
- [ ] `serve` runs foreground in CLI mode; no self-daemonization
- [ ] SIGTERM drains gracefully within `shutdown_timeout`; SIGHUP reloads config/certs without dropping sessions; an invalid reload keeps the old config running
- [ ] `--config-test` validates the config and exits 0 (valid) or 78 (invalid)
- [ ] Privileged ports use bind-then-drop; the daemon never runs steady-state as root
- [ ] IPv4+IPv6 listeners with IANA defaults, all configurable
- [ ] Sidecar is OFF by default; when enabled it binds loopback and matches the health and metrics contracts of "Health & Metrics Sidecar"
- [ ] Transaction logs use the protocol's standard format; console is silent in normal operation
- [ ] Interop smoke tests pass against real clients in Docker
