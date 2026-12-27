# Native Jot

A shared Rust storage core with two desktop builds:

- `jot-native-prototype` — the isolated test build. It requires `--db PATH`,
  refuses the live database path, and keeps experimental placement opt-in.
- `jot` — the installable build (`native/desktop/jot.pro`). It uses the same
  default path as the installed app, `~/.config/dev.jot.app/pad.db`, migrates
  legacy logs on first startup, and enables Hyprland placement by default.

The Linux switch has been performed with the guarded script: the installed
`~/.local/bin/jot` is now the native build, while the Tauri binary and a
verified SQLite backup are kept under `~/.local/share/jot-native-backups/`.
The Super+W binding was not changed.

## Interface

Settings fills the whole Jot window with a flat `#090809` surface, 16px
padding, no floating card, radius or dim overlay. Text uses the editor's
monospace 13px `#FAFCFB` typography; the Jot settings title and close cross
are 17px, section headings are 15px in the date-tag blue `#87a9b0`, and 1px
dividers separate sections. Black buttons are 34px tall with 8px
horizontal padding, 4px vertical padding and `#b59790` borders that brighten
on hover. It keeps
the Account, Hotkey (Linux / Hyprland), Clear pad and About sections and the
1.5s Copy feedback.

The header has a 1px divider, 16px side padding, a smaller gear icon, and
status badges with room to spare: the cloud badge (38px) comes first, then the
device badge (40px), with the group at about the 84% mark of the header. The
gap between the cloud and device icons is 25px (the cloud marker sits inside
that space) and the gap between the device icon and its spinner/tick is 5px;
the cloud badge itself is a static icon with a small state marker. The gear is a
circular 17px icon in the same `#b59790` accent as the date, at full opacity;
it sits inside an Item wrapper so the Button cannot stretch it. Hovering either
badge shows a fully opaque black tooltip in the same monospace 13px font
(immediate on hover, 4s timeout), clamped inside the window. The editor has 10px
top and 16px side padding below the header divider, scrolls to keep the caret
line fully visible (8px bottom margin), and never leaves half a line cut off at
the bottom. Enter finishes the current line with its inline date tag. The
bottom status text is gone: the spinner appears while saving and the tick when
saved. The cloud icon is grey with a `×` while signed out or unsynced, grey with
a spinner while a cloud task runs, muted red `#c38b7b` with `!` after a sync
error, and beige `#b59790` with a tick once synced. Save failures tint the
device icon `#c38b7b` and show "Local save failed" in the tooltip.

## Data compatibility

The Rust core uses the same SQLite `pad`/`settings` schema. `Pad::migrate_legacy`
applies the same one-time upgrades as the old JavaScript store, gated by the
`tag_format` setting: divider headers become coloured inline date tags, then
`·` separators become `|`. It is transactional and refuses to overwrite text
that changes during migration.

On the first production start, a SQLite-consistent backup is written to
`pad.db.jot-native-backup.db` and integrity checked before migration. Existing
backups are never overwritten, and a marker prevents a second backup. The C
entry point is `jot_core_migrate`; maintenance commands such as `--backup-to`
never migrate.

Saves compare the last loaded text with the database, so a conflicting edit
fails instead of overwriting it. Text that Qt cannot represent exactly
(including embedded NUL or unpaired UTF-16 surrogates) disables editing, with
a "Copy original notes" recovery action. Clear keeps one undo copy in the
same transaction. Legacy `·` tags remain highlighted and editable.

## Build

```sh
cargo build --manifest-path native/core/Cargo.toml
cargo build --release --manifest-path native/core/Cargo.toml

mkdir -p /tmp/opencode/jot-native-build
cd /tmp/opencode/jot-native-build
qmake6 /home/soorya/Projects/jot/native/desktop/jot-native.pro
make

mkdir -p /tmp/opencode/jot-native-prod-build
cd /tmp/opencode/jot-native-prod-build
qmake6 /home/soorya/Projects/jot/native/desktop/jot.pro
make
```

## Tests

```sh
cargo test --manifest-path native/core/Cargo.toml

mkdir -p /tmp/opencode/jot-native-test-build
cd /tmp/opencode/jot-native-test-build
qmake6 /home/soorya/Projects/jot/native/tests/native-tests.pro
make
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software ./jot-native-tests

python3 /home/soorya/Projects/jot/native/tests/run_cli_tests.py
python3 /home/soorya/Projects/jot/native/tests/run_wayland_probe.py
dbus-run-session --config-file=/home/soorya/Projects/jot/native/tests/private-dbus.conf \
  python3 /home/soorya/Projects/jot/native/tests/production_tests.py
dbus-run-session --config-file=/home/soorya/Projects/jot/native/tests/private-dbus.conf \
  python3 /home/soorya/Projects/jot/native/tests/memory_compare.py
```

`production_tests.py` exercises the installable binary against a disposable
`XDG_CONFIG_HOME`, verifies the safety backup and migrated content, runs the
`jot` CLI commands, and checks that the real live notes are unchanged.

`memory_compare.py` runs both builds hidden on the current Wayland session
with a private runtime and bus. On this machine it measured 223.3 MiB PSS for
Tauri (three processes) and 50.0 MiB PSS for native (one process), 77.6% less.

The production build installs a named Hyprland window rule at startup (with a
short retry in case Hyprland is still starting) so the pad is floated and
placed at the top-right on its first map, avoiding the centre-to-corner jump.
Hyprland drops runtime rules on config reloads, so the rule is also re-installed
synchronously before every show, before the surface maps. Runtime placement is
kept as a fallback but skips the move when the compositor already reports the
target position; focus retry and fullscreen guards are unchanged. Setting
`JOT_NATIVE_EXPERIMENTAL_PLACEMENT=0` disables both the rule and runtime
placement.

Placement was accepted on the live screen with a disposable database:
top-right logical placement at `(948, 29)` on a 1920x1200 monitor at 1.333
scale, focus on 5/5 and 3/3 production show/hide cycles, and a temporary
fullscreen window kept its fullscreen state. An isolated compositor test could
not be completed: headless Hyprland has no DRM allocator here, and Hyprland
0.56 requests `wl_compositor` v6 while the available Weston advertises v5.
Production enables placement by default; set
`JOT_NATIVE_EXPERIMENTAL_PLACEMENT=0` to opt out. The prototype still requires
`JOT_NATIVE_EXPERIMENTAL_PLACEMENT=1`.

## Packaging and switching

`native/packaging/` contains desktop entries, an autostart entry, an Arch
`PKGBUILD`, and `install-native.sh`. The switch script requires `--confirm`,
smoke-tests the binary, verifies a backup of the live notes, preserves the old
binary, and never edits the Hyprland hotkey configuration. It was first tested
against a disposable fake `HOME`, then used for the real switch. Rollback is
to copy the preserved Tauri binary back over `~/.local/bin/jot` and restore
the saved database backup.

## v2 cloud sync

Cloud sync is implemented on the `v2/cloud` branch. The Supabase migration in
`supabase/migrations/20261125000000_create_pads.sql` creates a per-user `pads`
table with RLS. Configure `~/.config/jot/supabase.env` (0600) with the project
URL and publishable/anon key; never use the service-role key in the client.

The core signs in with email/password, stores the session in the OS keyring
via `secret-tool` with a 0600 file fallback, refreshes tokens automatically,
and uploads/downloads the pad with version-based conflict detection. Local
saves continue to work while signed out and are backed up automatically when
signed in. The settings Account section puts labels beside the email/password
fields, uses a `?` button to open a full-window help page, and shows only Sign
out while signed in (Sign in/Sign up are hidden). It also exposes back up now
and download. The cloud icon reflects sync state: grey with a `×` when signed
out or unsynced, grey with a spinner while syncing, muted red with `!` after a
failed sync, and beige with a tick when the notes match the cloud. The help page
has a back button, and the device icon stays in the accent colour while saving —
the spinner alone shows local activity.

Cloud work runs on a dedicated worker thread with a 10s network timeout.
Syncing is event-driven and deliberately sparse: opening Jot restores the
saved session and then syncs once, so notes written on another device arrive
as soon as the pad appears. Typing only autosaves locally. The cloud is also
contacted when Jot is hidden (Super+W) and when it quits, so a backup can never
race the last word of a sentence. Hiding flushes local notes and hides the
window immediately, then syncs in the background while hidden. Quitting
flushes, hides immediately, and exits when the backup finishes (2.5s hard cap),
so the window never waits on the network; a failure keeps local notes and
retries on the next hide/quit, and the Settings "Back up now" button can sync
on demand.

Sync uses an append-only three-way merge. Each device keeps a 0600 base file
with the last synced content/version. On sync: no base means all local text is
local-only and is appended below the cloud pad unless the cloud already
contains it (a signed-out device cannot duplicate its own notes); local or
cloud unchanged from the base means the other side is pulled or pushed; an
append-only local change is appended to the cloud pad; both sides edited
differently is a conflict and nothing is overwritten. After a merge the
combined pad is applied locally so the user can review it, and only the newly
added prefix is inserted so the caret and undo history survive. If a sync
finishes while the user is still typing, its merged snapshot is not applied:
the newer text is kept and the next hide/quit syncs it.

Live verification on a disposable test user: sign-in, download, conflict-safe
upload, append-only merge, duplicate-free re-sign-in, typing during an upload,
sync-on-hide, round-trip and sign-out all passed, and the keyring entry is
removed on sign-out.

## Remaining work

- Windows and Android builds are planned around the shared core but not built.
- macOS keychain integration is not implemented; Linux uses libsecret.
