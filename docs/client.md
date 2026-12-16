# Haiku Remote cross-platform client

This is a new C++20 client for Haiku's `RP_*` remote drawing protocol. It is
kept separate from the working native macOS client so the latter can remain a
pixel-accurate behavioral oracle while this implementation grows.

The core has no window-system or Apple-framework dependency:

- `protocol` safely frames and decodes the packed little-endian wire format.
- `input_encoder` creates platform-neutral mouse, key, wheel, and modifier messages.
- `session` owns handshake and sticky per-token drawing state.
- `surface` is an opaque BGRA software framebuffer with Haiku drawing modes.
- `text_engine` resolves the face the server names (`RP_CAP_FONT_IDENTITY`),
  lays UTF-8 out the way `app_server`'s `GlyphLayoutEngine` does, and
  rasterizes it with FreeType using the server's load flags.
- `font_fetch` copies the font files the server names and the host lacks over
  the route's own SSH, verified by their `head` checksum (PROTOCOL.md §7.5).
- `tcp_socket` has POSIX and Winsock implementations.
- `sdl_main` is the shared Windows, macOS, and Linux interactive presenter.
- `x11_main` is the interactive Linux presenter with keyboard and pointer input.
- `png_writer` provides deterministic headless captures and test automation.

Per-host prerequisites, expected output and troubleshooting are in
[`build-runbook.md`](build-runbook.md). In short, build and test with the
lightweight local Makefile:

```sh
make test
make
```

There are three front ends and they are built conditionally on what the host
provides: `haiku-remote` (headless PNG capture) always builds; `haiku-remote-x11`
builds when X11 development files are present; `haiku-remote-gui` (the SDL front
end) builds only when SDL2 development files are present. A build on a host
without one of these does **not** fail — but it is no longer silent about it.
`make all` ends by reporting exactly which front ends were built
and which were skipped, e.g.:

```
=== client frontends ===
haiku-remote:     built (headless / PNG capture)
haiku-remote-gui: SKIPPED (SDL2 development files not found; install SDL2 to build the SDL frontend)
haiku-remote-x11: built (X11 frontend)
built 2 of 3 frontends (SKIPPED:haiku-remote-gui)
```

This exists because a silently-skipped target reads exactly like a passing one:
`src/sdl_main.cpp` was shipped but compiled by nothing, so an edit to it could go
unverified. On a host that lacks the SDL2 *link* libraries but has the SDL2
*headers*, `make syntax-check` (or `./build.sh syntax-check`)
runs `g++ -fsyntax-only` over `src/sdl_main.cpp` so a typo there is still caught;
when even the headers are absent it says so plainly rather than passing silently.

From the repository root, `./build.sh`, `./build.sh test`, and
`./build.sh run --host ...` automatically select this client on non-macOS
hosts. When X11 is available, `run` opens the interactive window frontend;
otherwise it uses the PNG capture frontend. On macOS, the script continues to
build the native Swift client.

Use `--stats` with the X11 frontend to show rolling performance measurements in
the window title and stderr:

```sh
build/haiku-remote-x11 --host 127.0.0.1 --port 10900 --stats
```

The report separates protocol decode time, framebuffer copy time, X11
submission, redraw batching, server response latency, and input-to-present
latency. Latency samples are approximate because the drawing protocol does not
tag updates with the input event that caused them.

The same targets are available through CMake for Windows, Linux, and macOS:

```sh
cmake -S . -B out \
  -DHAIKU_REMOTE_FETCH_SDL2=ON
cmake --build out
ctest --test-dir out
```

`HAIKU_REMOTE_FETCH_SDL2=ON` downloads the pinned SDL 2.30.9 source release and
builds `haiku-remote-gui`, so a system SDL package is not required. Leave it off
to use an installed SDL2 package, or to build only the headless and optional X11
frontends.

Run the portable interactive client with:

```sh
out/haiku-remote-gui --host 127.0.0.1 --port 10900
```

## Connection library

Launched **with** a connection on the command line (`--host`, `--url`, or a
credential flag), the SDL and X11 frontends connect straight away — the
automation and debugging path is unchanged. Launched with **no** connection
target, they open the *connection library* instead: a list of saved connection
profiles with a prominent **New connection** button, a search box, and
per-profile **Connect / Edit / Duplicate / Delete** actions (Delete asks for
confirmation on the card itself). Favorites sort first, then the most recently
connected; each card shows the mode, the resolution, the last successful
connection time, and the last failure. Choosing **Connect** opens the session;
closing the library window exits.

- **Quick connect** connects to `host` or `user@host` with the profile defaults
  and the chosen mode, without saving anything; **More options…** opens the full
  editor in quick mode (Connect, or Save & connect).
- **The editor** lists *every* validation error under its own field and names
  them all in the status line; it never coerces input (an empty or non-numeric
  number is an error, not `0`). **Local port** empty means "pick a free port".
- **Import… / Export…** move bookmarks between machines. An export is an
  ordinary schema-v1 file holding only the bookmarks: no secrets (a profile
  cannot hold one), no history, and no unknown fields. An import adds and never
  replaces (a colliding id is re-issued) and skips, by name, any invalid entry.
- **Unknown JSON members** written by a newer client — in a profile or in the
  envelope — are preserved verbatim across load and save.
- **Keyboard and display.** Every button, toggle and field is reachable with
  Tab / Shift-Tab, activated with Enter or Space, and shows a 2px focus ring
  once the keyboard is in use. The window opens at 1024×700, is resizable down
  to 800×480, and renders at the renderer's output size so high-DPI displays
  are sharp. The editor's form scrolls between a fixed header and a fixed
  Save / Cancel bar (mouse wheel, Page Up / Page Down), and Tab scrolls the
  focused control into view; the list scrolls its cards with the wheel. The
  palette (`include/haiku_remote/ui_theme.hpp`) is pinned by pixel tests.
- **Text fields** are real single-line editors: a blinking caret (Left / Right,
  Home / End, word steps with Ctrl — Option on macOS — and Cmd-Left / Right on
  macOS), Delete and Backspace on either side, selection with Shift plus any
  movement, mouse drag, Shift-click, double-click (a word) and triple-click
  (all), Select All, and Cut / Copy / Paste through the system clipboard
  (Ctrl or Cmd + X / C / V; Shift-Delete, Ctrl-Insert, Shift-Insert). Typed
  text arrives as SDL text input, so any script works, and an input method's
  composition is shown underlined at the caret until it commits. The caret
  blink costs one wake-up per 530 ms phase, and none while no field is focused
  or the window is in the background.
- **Headless checks.** `HAIKU_REMOTE_LIBRARY_SNAPSHOT=<file.png>` makes the
  SDL library window write its first presented frame, read back from the
  renderer, under `SDL_VIDEODRIVER=offscreen`. `HAIKU_REMOTE_LIBRARY_EVENTS`
  drives the window with a `;`-separated script of synthetic SDL events and
  snapshots (the grammar is above `split_script()` in `src/sdl_main.cpp`);
  `make gui-check` (also run by `make test` when the SDL front end is built)
  uses it to check the caret, selection, clipboard, minimum size and editor
  scrolling as exact pixels.
- **X11 front end** (`haiku-remote-x11`) runs the same `LibraryScreen`, so it
  gets the same editing and scrolling, with UTF-8 text through XIM. Copy, cut
  and paste use the real X `CLIPBOARD` selection (`UTF8_STRING`, with `STRING`
  as the fallback, and `TARGETS` and `TIMESTAMP` answered), owned from a
  connection and thread of its own so a copy outlives the window it was made
  in. A selection larger than one X request crosses as an ICCCM INCR transfer
  in both directions, in chunks no larger than the server's maximum request; an
  owner that goes away mid-transfer makes the paste read as empty (never a
  truncated text), and a requestor that goes away is forgotten without the X
  error taking the client down. The window is resizable down to the library's
  minimum and re-lays out at every size.

`haiku-remote`, `haiku-remote-gui` and `haiku-remote-x11` share one set of launch arguments
(`launch_arguments.hpp`); each of these bypasses the library and connects at once:

| Arguments | Route |
|---|---|
| `--host H --port P` (or `--direct`, `--url`, `--cookie-file`, ...) | the raw connection, unchanged — no SSH |
| `--ssh-host H [--ssh-user U] [--ssh-port N] [--identity KEY] [--remote-port N] [--local-port N] [--cookie-file F]` | an unsaved ssh-mode profile: an owned `ssh -L` tunnel, the cookie fetched over SSH unless `--cookie-file` names it |
| `--profile NAME\|ID [--profiles connections.json]` | a saved profile, through the same managed connect as a library pick |

Mixing them (`--ssh-host` with `--host`, `--profile` with `--port`, ...) is a usage
error rather than a silent precedence rule. The headless client's `--profile`
honours the profile's *Auto reconnect* (each retry rebuilds the tunnel);
`--reconnect-max-attempts` bounds it. `haiku-remote-gui --profiles FILE` alone
opens the library from that file.

Every ssh the client runs gets `-T -o BatchMode=yes -o
StrictHostKeyChecking=accept-new -o ConnectTimeout=15 -o ServerAliveInterval=15
-o ServerAliveCountMax=3 -o ControlMaster=no -o ControlPath=none -p <port>`
(plus `-i <key> -o IdentitiesOnly=yes` with a key); the tunnel adds
`-o ExitOnForwardFailure=yes -N -L`.

`tests/e2e/profile_e2e.py` (run by `make test` and `ctest`) drives a saved
profile end to end against `tools/rp_mock_server.py`, with `tests/e2e/fake-ssh`
standing in for ssh: progress, handshake, exact desktop pixels, teardown, and —
when the GUI is built — back to the library, steered by the test-only
`HAIKU_REMOTE_TEST_SCRIPT` variable. The same harness runs on Windows under
`ctest`: there the client runs only an `.exe` for `ssh`, so CMake builds
`tests/e2e/fake-ssh/ssh_win.cpp` as an `ssh.exe` that hands its arguments to the
same Python fake, and the harness's per-OS helpers watch the `TerminateProcess`
teardown, count leftover `ssh.exe` with Toolhelp, and send the console
controls (Ctrl+C, Ctrl+Break, console close) where POSIX sends SIGINT/SIGTERM.

Profiles persist as JSON in a per-user config directory:

| OS      | Location                                                     |
|---------|--------------------------------------------------------------|
| Linux   | `$XDG_CONFIG_HOME/haiku-remote/connections.json` (else `~/.config/haiku-remote/…`) |
| macOS   | `~/Library/Application Support/Haiku Remote/connections.json` |
| Windows | `%APPDATA%\Haiku Remote\connections.json`                    |

### Cross-platform format and path parity (Part 4)

The three operating systems share **one** profile format and **one** workflow;
only the directory above differs. Two things make that a tested guarantee rather
than a hope:

- **The on-disk schema (version 1) is portable by construction.** `serialize()`
  and `parse()` in `profile_store.cpp` have no platform conditionals, so the
  `connections.json` a client writes for a given set of profiles is **byte-
  identical** on Linux, macOS, and Windows, and loads unchanged on any of them.
  Paths are stored *verbatim* and JSON-escaped — a Windows profile keeps its
  `C:\Users\…\id_ed25519` backslashes, a POSIX profile keeps its leading `~` —
  because a path is only resolved (tilde-expanded) at the moment it is used, not
  when it is stored. Part 4 **confirmed** this parity rather than changing the
  format, so there is **no schema version bump**: a v1 file written by any
  earlier part still loads. `tests/xplatform_tests.cpp` pins the exact serialized
  bytes to a golden string and round-trips a Windows-path profile byte-for-byte.
- **The per-OS directory rule is resolved by data, not by `#ifdef`.** The rule
  lives in one pure function, `ProfileStore::config_dir_for(platform, env)`,
  which takes the target OS as a parameter and reads the environment through a
  supplied lookup. `config_dir()` is a thin wrapper that passes the host's own
  platform and `std::getenv`. Because the OS and the environment are both
  parameters, each platform's rule is unit-tested from a single Linux host with
  a fake environment: `$XDG_CONFIG_HOME` honoured (and an empty value treated as
  unset), the `~/.config` fallback, macOS's `Application Support` folder, and
  `%APPDATA%\Haiku Remote` — plus the real `config_dir()` exercised against a
  live `XDG_CONFIG_HOME` override. The file name is `connections.json` on every
  platform.

The library is layered so none of it touches the protocol core:

- `connection_profile` — the profile schema and its pure validator (no UI, no
  filesystem). A profile stores a connection mode but never a secret: only a
  path to an identity file and a *source* for the session cookie, never the
  bytes. The modes (`connection_modes`, which is also the editor chip's cycle):

  | Mode (stored) | Label | Route |
  |---|---|---|
  | `ssh` (default) | SSH tunnel | `client -> 127.0.0.1:<local> -> ssh -> <host>:22 -> 127.0.0.1:10900` |
  | `auto` | Auto | the broker (`wss`, `:10902`) first, else the SSH tunnel; the tunnel alone in a build without wss |
  | `direct` | Direct TCP | `client -> <host>:10900`: plain TCP, no SSH, the cookie from *Cookie source* — for a port already exposed to the client (an SSM port-forward, a forward you run, a client on the guest) |
  | `wss` | Broker (WSS) | the broker only; refused by validation in a build without wss |
  | `quic` | Broker (QUIC) | the broker over QUIC (UDP `:10902`, ALPN `debeos-urp/1`) only; refused by validation in a build without OpenSSL >= 3.5 |

  Auto tries the broker over QUIC first where the build has QUIC and the
  broker advertises it (`broker.quic`, read in the same SSH round trip as the
  token and certificate), giving the QUIC handshake 3 s before it falls back
  to wss over TCP, then the tunnel.

  The broker's port is `10902` unless the profile sets `brokerPort` (an
  optional member, written only when it is not 10902, so older files read and
  write back unchanged; it is not in the editor). The e2e harness uses it to
  point the client at a QUIC bridge on an ephemeral port.

  Every text field has a byte limit, its natural maximum: Host 253 (a DNS
  name), the ports and Width/Height 5 digits, Name and SSH user 255, the path
  fields and the import/export file 4095 (`PATH_MAX` less its NUL), quick
  connect's `user@host` 509, search 255. Typing or a paste past it inserts
  nothing and says so against the field (its error line, or the status line
  and a danger border for quick connect and search). Layout is linear within
  the limits too: a field is laid out once per change (`TextEngine::stops`),
  only the glyphs in view are drawn, and elision lays out only what it shows
  (`TextEngine::fit`).

  Schema v1 stored the broker-then-tunnel route as `direct`. Schema v2 (this
  client) gives `direct` issue #1's meaning and migrates every v1 `direct`
  profile to `auto` when it loads the file, so no saved profile changes the
  route it takes; the file is rewritten as v2 on the next save, and a v1-only
  client then leaves it alone as "newer" instead of misreading it.
- `profile_store` — the JSON envelope, atomic/durable save, corrupt-file
  recovery, the per-OS location, and the favorite-first ordering.
- `profile_library` — the in-memory model and its add / edit / duplicate /
  delete / mark-connected / search operations.
- `profile_launch` — the one *pure* bridge from a saved profile to a launch
  plan: `[direct]`, `[tunnel]`, `[broker wss]`, `[broker quic]`, or auto's
  `[broker quic, broker wss, tunnel]` fallback. A broker step is never planned
  where the build has no wss, nor a QUIC one where it has no QUIC.
- `managed_transport` — the side-effecting half: it spawns and **owns** the SSH
  child that forwards `app_server`'s loopback port (or fetches the broker's
  token and certificate over SSH), and tears all of it down when the owning
  handle drops. Process spawn/kill is abstracted behind `ManagedProcess`, a
  move-only RAII handle whose destructor terminates and reaps its child so an
  `ssh` child is never orphaned. The POSIX implementation (fork/exec + waitpid)
  is the default everywhere but Windows; the Windows implementation
  (`CreateProcess` + a kill-on-close Job Object) is built and unit-tested on
  Windows — see *Windows and SDL verification gaps* below.
  Every ssh's stderr is captured, never inherited: a reader thread drains it
  into a bounded buffer (32 KiB, `ManagedProcess::stderr_text()`), and the
  lines ssh prints at its default log level go to the connect flow's
  classifier and diagnostic log. The tunnel runs ssh at `LogLevel=DEBUG1` and
  is ready when ssh itself reports the forward bound — "Local forwarding
  listening on 127.0.0.1 port P." followed by "Entering interactive session."
  — so nothing ever connects through the forward to probe it. The forward is
  `-L 127.0.0.1:P:...`: without the bind address, OpenSSH stays up on `[::1]`
  alone when another program holds `127.0.0.1:P`, and the client would hand
  that program its session cookie. A crashed run's ssh (its owner and guard
  SIGKILLed together, e.g. by `killall -9`) is found again from a record of
  pid, start time and argv, and stopped only when all three still match and its
  owner is gone (`sweep_orphaned_processes()`; Linux and macOS).
- `library_screen` — the immediate-mode UI, drawn with the same `Surface` +
  `text_engine` software renderer the session uses and no windowing library, so
  the SDL and X11 frontends share it verbatim and only translate their events.

### The connected desktop (SDL and X11)

Both window front ends run the same desktop: `DesktopController`
(`src/desktop_session.cpp`) owns the session, the toolbar, the reconnect
schedule and live resolution changes, and the front ends only paint and
translate events. The library -> progress -> desktop flow (`run_profile_flow`)
and the end-to-end test script hooks (`src/test_script.cpp`) are shared the same
way, so `tests/e2e/profile_e2e.py` holds the X11 front end to every expectation
it has of the SDL one. Both show a desktop of another size than the window the
same way: scaled uniformly to fit and centred, with black bars on the spare
sides -- `SDL_RenderSetLogicalSize`'s letterbox, which the X11 front end
reproduces in `src/viewport.cpp` down to SDL 2.30's truncations -- and pointer
positions mapped back through it (over a bar they fall outside the desktop,
unclamped, as SDL's do). The filter is SDL's: nearest-neighbour unless
`SDL_RENDER_SCALE_QUALITY` says `linear` (or `best`). Neither front end treats
high DPI as a reason to scale: the desktop is sized in drawable device pixels,
which on X11 are the window's own pixels, so **Window** and **Fit** ask the
remote for exactly what the window shows 1:1. **Full screen** on X11 asks the
window manager to add or remove `_NET_WM_STATE_FULLSCREEN` (an explicit add or
remove from the window's recorded state, as SDL does); without an EWMH window
manager nothing happens, and the log says so.

A connected desktop has a toolbar (`desktop_shell`) that is hidden until the
pointer touches the top edge over its span, or **Ctrl+Alt+Home** pins it open;
it hides itself 1.2 s after the pointer leaves, and it is drawn as its own
texture over the remote frame, never into the session's surface. It shows the
connection name and status and offers **Disconnect** (back to the library),
**Reconnect**, **Repaint** (`RP_RESYNC` when `RP_CAP_RESYNC` was negotiated,
otherwise a same-size `RP_UPDATE_DISPLAY_MODE`), **Full screen**, **Size**,
**Keys** (Command+F1..F4 and Command+`, the workspace chords app_server's
`KeyboardFilter` acts on and a host window manager tends to take) and **Stats**.
**Ctrl+Alt+Del** joins the Keys row when the server acknowledged
`RP_CAP_SECURE_ATTENTION`: it sends `RP_SECURE_ATTENTION`, which raises Team
Monitor (PROTOCOL.md §8.1). It is a message, not the chord, because Team Monitor
is raised by the local keyboard driver, which remote input never passes through;
against a server without the capability the button is not shown at all.

**Paste into the session.** The remote has no access to the local clipboard, so
the paste chord (Cmd-V on macOS, Ctrl+V elsewhere, and Shift-Insert everywhere)
is handled on the client: it reads this host's clipboard and types it into the
session, one Unicode scalar per key down/up, exactly as typed text is sent. A
newline carries through as its own scalar, so a pasted multi-line command runs.
Copy out of the session is not offered -- it needs the server to hand back the
remote selection, which the protocol does not carry.

**Size** changes the remote resolution on the live connection. Its row offers
**Fit** (follow the window: each resize is requested once the window has held
still for 250 ms, because every mode change makes app_server repaint the whole
desktop), **Window** (the window's current drawable size, once), and
1024x768, 1280x800, 1366x768, 1600x900 and 1920x1080 (the window is brought to
that size too when it fits on the display). Each side must be 1..16384
(`Surface::max_dimension`; app_server would silently wrap anything past 65535
into its `uint16` mode fields). The change is one `RP_UPDATE_DISPLAY_MODE`:
app_server switches mode and repaints the entire new frame
(`Desktop::_ScreenChanged`), with **no state replay** -- every engine keeps its
shadow state and only re-sends what changed (the clipping regions). So the
client reallocates its canvas, keeps the overlap at the same coordinates as a
placeholder until the repaint lands, and keeps every token's drawing state.
Without a connection the size is adopted locally and the next handshake asks
for it.

With the profile's `autoReconnect` on, a dropped connection is rebuilt with a
bounded backoff sized to outlast a guest reboot: 10 attempts, 500 ms doubling
to a 4 s cap, 31.5 s of waiting in all. That is twice the slowest boot measured
on the canonical AMI (c7g.large, 2026-10-17): a guest-initiated reboot had
app_server listening again in 6-7 s and SSM back in 8-9 s; a cold boot from
launch took 12 s and 15 s. (The command line's `--reconnect` keeps its own
5-attempt, 6.2 s default.) The bar counts down to the next attempt
("attempt 3 of 10 in 2 s"). The
old SSH tunnel is torn down before a new one is opened, and `lastConnectedAt`
is stamped as soon as the server answers the handshake, so a session that later
drops still records its success.

A reconnect runs on a worker thread (the same `AsyncConnect` the progress
screen uses, re-handshaking the desktop's own session), so the window keeps
its last frame, the toolbar stays live -- Reconnect cancels the running
attempt and starts again, Disconnect or closing the window cancels it -- and
the bar shows the stage the attempt is in ("attempt 2 of 10: Waiting for the
SSH forward"). A reconnect counts as made only once app_server has answered
the handshake. The toolbar names the route the connection took: "QUIC via
broker H:10902", "WSS via broker H:10902", "SSH tunnel via U@H:22" or
"Direct TCP to H:P". The headless client drives the same reconnect schedule,
but its `--reconnect-max-attempts` bounds the whole capture rather than each
outage.

## Transports

Every frontend speaks the `RP_*` protocol over a pluggable transport:

- **Raw TCP** (default): `--host HOST --port PORT`, or `--url tcp://HOST:PORT`.
  This is the direct connection to `app_server`'s remote interface, for
  loopback or an SSH tunnel. **It is authenticated**: `app_server` requires its
  per-boot *session cookie* as the very first frame of every connection and
  drops any connection that opens with anything else, so a direct client must
  present the cookie itself (see PROTOCOL.md §1.4). The tunnel provides
  confidentiality; the cookie provides authentication.
- **WebSocket / WebSocket-over-TLS**: `--url ws://…` or `--url wss://…`
  connects to the DeBeOS remote-desktop broker (`remote_broker`, default port
  10902). The `RP_*` byte stream rides in binary frames (subprotocol
  `binary`): each client message is sent as one frame, and received frame
  payloads are concatenated back into the stream, so the server may batch or
  split messages across frames freely.
- **QUIC**: `--url quic://HOST[:PORT]` (default port 10902) reaches the same
  broker over UDP, when it runs with `-q` (DeBeOS #766,
  `graviton/docs/remote-desktop-broker.md`, "QUIC front door"). ALPN
  `debeos-urp/1`; one stream carrying exactly what the WebSocket carries, minus
  the WebSocket framing. Same token, same certificate trust (pin, `--ca-file`,
  or known_brokers below), same refusal of a cookie, and no 0-RTT. Needs
  OpenSSL 3.5 or newer development files. A profile's **auto** mode
  tries it first -- QUIC, then `wss`, then the SSH tunnel -- but only when this
  build has QUIC and the broker advertises it: the credential fetch over SSH
  also reads the broker's `broker.quic`, and without `debeos-urp/1` in it the
  QUIC stage fails at once on the progress screen and `wss` goes ahead on the
  same credentials. A blocked UDP path is silent rather than refused, so auto
  gives the QUIC handshake 3 s before it falls back to `wss`; a forced `quic`
  profile or `--url quic://` waits 10 s. A failed QUIC handshake is reported
  as what it was: **No answer over QUIC** when nothing came back over UDP at
  all (blocked, or no `-q` broker), **QUIC handshake timed out** when the
  broker answered but the handshake did not finish, and **Broker speaks
  another QUIC protocol** when it refuses ALPN `debeos-urp/1` with
  `no_application_protocol` (OpenSSL 3.5's own server drops a refused ALPN
  without that alert, so against it this shows as the timeout, which names the
  ALPN as a possible cause). Cancel ends a QUIC handshake at once. Measured
  against `wss://`, QUIC
  matches latency on a clean path, has a somewhat better tail under 1% loss,
  and moves bulk data 2-4x slower under loss (DeBeOS #766).

  On Haiku it needs DeBeOS's openssl3 3.5.9-2 or later (Haiku-Graviton #790:
  earlier builds drop the sign of Haiku's negative `errno`, so QUIC takes
  `EAGAIN` for a dead network); against an older one `connect()` says so.

**On the port in the examples above.** They use `10900` because that is what
the DeBeOS images configure (`TARGET_SCREEN=10900`, set for the whole user
session by `graviton/ssh/files/remote-desktop.sh:46-47`), and it matches this
client's own default (`include/haiku_remote/transport.hpp:53`).
It is *not* `app_server`'s built-in fallback, which is `10901`
(`RemoteHWInterface.cpp:113`) and applies only when nothing sets the target
port. The cookie file name is derived from whichever port the listener actually
bound, so check the port before reaching for the file.

Direct-connection options (raw TCP only; a `ws://`/`wss://` connection must
send **no** cookie, because the broker reads the file itself and presents the
cookie after its own token authentication has succeeded):

- `--cookie HEX` supplies the session cookie inline.
- `--cookie-file PATH` reads it from a file, trimming trailing whitespace —
  the published file ends in a newline that is *not* part of the secret.

`app_server` publishes the cookie, owner-readable only, at
`<system settings>/remote_desktop/session_cookie.<listen port>`, i.e.
`/boot/system/settings/remote_desktop/session_cookie.10900` for a Desktop
listening on 10900. The number in that name is **`app_server`'s own listener
port**, which through a tunnel is not the port this client connects to:
`ssh -L 19900:127.0.0.1:10900` leaves the file called `session_cookie.10900`
while the client dials 19900, and looking for `session_cookie.19900` on the
server finds nothing. In the DeBeOS repo,
`graviton/scripts/haiku-remote-desktop` reads the cookie off the server for
you. It is minted fresh each time the interface is created, so
it changes across a reboot or a restart of the remote Desktop; copy it out over
the same SSH session that carries the tunnel. These two options are part of the
change that added cookie support to this client — a build predating it cannot
open a direct connection to a current `app_server` at all.

Broker options (ignored by raw TCP):

- `--token TOKEN` authenticates the connection. The broker requires
  `RP_AUTHENTICATE` as the very first message on the WebSocket and proxies
  nothing to the session until it has answered `RP_AUTH_RESULT` with success;
  the transport speaks that preamble during connect, so the session layer
  never sees it. The token is the content of the broker's
  `/boot/system/settings/remote_desktop/token` file.
- `--pin-sha256 DIGEST` pins the broker's TLS identity to its certificate's
  SHA-256 fingerprint — exactly what the broker writes to
  `broker.fingerprint` beside its key on first run (hex; an optional
  `sha256:` prefix, colon separators, or base64 are also accepted;
  `openssl x509 -in cert.pem -noout -fingerprint -sha256` prints the same
  value). With a pin, the fingerprint alone authenticates the server, and the
  known_brokers store below is neither read nor written.
- `--ca-file FILE.pem` verifies the certificate chain *and the host name*
  against the given anchor (when no pin is set). The broker's self-signed
  certificate names only the host's internal DNS name and 127.0.0.1, so this
  fails ("certificate verify failed") whenever the host is dialed by any other
  name, e.g. by IP over a VPN.
- `--insecure` disables server authentication entirely; testing only. It is
  the only blanket bypass.

### Broker trust on first use (known_brokers)

With none of the three options above, a `wss://` or `quic://` broker is verified the way
`ssh` verifies a host: against a **known_brokers** file, in the same per-OS
directory as `connections.json`:

| OS | known_brokers |
| -- | -- |
| Linux / Haiku | `$XDG_CONFIG_HOME/haiku-remote/known_brokers`, else `~/.config/haiku-remote/known_brokers` |
| macOS | `~/Library/Application Support/Haiku Remote/known_brokers` |
| Windows | `%APPDATA%\Haiku Remote\known_brokers` |

One entry per line, `#` comments and blank lines allowed (and preserved on
rewrite); writes are atomic (temp file + rename). The value is the SHA-256 of
the certificate's DER encoding — the same value as `broker.fingerprint` and
`--pin-sha256`. A fingerprint is public, not a secret:

    # host:port  fingerprint
    10.0.0.9:10902 sha256:e3a7d1bccfb415c685bc2be42f523c758008c6fad327e154139f16194f536ac0
    [fd00::9]:10902 sha256:...

The TLS handshake completes without chain verification, the presented
certificate is fingerprinted, and nothing is sent over the connection until
the store has been consulted:

- **known** (an entry for host:port matches) — connect.
- **unknown** (no entry) — ask. The terminal frontends print
  `The authenticity of broker '<host:port>' can't be established.` with the
  `SHA256:<hex>` fingerprint and ask
  `Are you sure you want to continue connecting (yes/no)?`; only the full word
  `yes` trusts. The GUI connect screen shows the same with **Don't trust** and
  **Trust and connect** buttons. Trusting appends the entry and reconnects,
  and the reconnect is verified against the entry just written.
- **changed** (an entry exists and differs) — the loud
  `WARNING: BROKER IDENTIFICATION HAS CHANGED!` with both fingerprints, refused
  by default. Replacing takes typing `replace` at the terminal, or clicking
  **Replace the stored fingerprint and connect** in the GUI. Enter and Escape
  always refuse.

Non-interactive runs (stdin not a terminal) never prompt: unknown and changed
are refused with exit status 4 and a message naming the remedy.

- `--trust-new-broker` accepts and records an **unknown** certificate without
  asking (ssh's `StrictHostKeyChecking=accept-new`). It never accepts a
  changed one.
- `--known-broker-fingerprint SHA256` pre-seeds: the fingerprint is recorded
  for the URL's host:port if the store has no entry for it yet. An existing
  entry is never overwritten, so a seed cannot hide a changed certificate.
  `tools/haiku-remote-connect.sh` passes the `broker.fingerprint` it reads over
  SSH this way, and the GUI's managed broker route does the same with the
  certificate it fetches over SSH.
- `--known-brokers FILE` uses another store.

To accept a legitimately regenerated broker certificate non-interactively,
delete its line from known_brokers (or seed the new one after deleting it).

Builds without OpenSSL development files keep the raw TCP transport and
reject `ws://`/`wss://`/`quic://` URLs with a clear error; builds with an
OpenSSL older than 3.5 reject `quic://` only.

## Exit status

Every frontend uses one scheme, also printed by `--help`:

| Code | Meaning |
| ---- | ------- |
| 0 | the session ran |
| 1 | the session failed, or the server refused it — a **wrong or stale cookie** lands here: the socket opens, the gate drops it on the wire, and nothing is drawn |
| 2 | bad arguments |
| 3 | **no credential supplied** — the connection needs a session cookie (direct) or a token (broker) and none was given, so no socket was opened |
| 4 | **broker certificate not trusted** — unknown and not accepted, or changed since it was recorded in known_brokers; nothing was sent over the connection |

1 and 3 are the two refusals a harness has to tell apart, and the split is
local-versus-remote: 3 is a misinvocation here, fixed by passing
`--cookie-file`/`--token-file`; 1 happened out on the wire and the remedy is
somewhere else. `tools/rp_probe.py` uses 3 for the same case.

On connect the client also performs the URP/1 `RP_HELLO`/`RP_HELLO_ACK`
capability handshake, advertising `RP_CAP_STRING_WIDTH_REPLY` (it measures
text itself), so a capability-aware server routes `RP_STRING_WIDTH` to it and
never stalls on a client that cannot answer. Pre-handshake servers ignore the
message.

Run against the protocol mock:

```sh
python3 -u tools/rp_mock_server.py --port 10900 --cookie-file /tmp/mock-cookie &
sleep 1   # let the mock publish its cookie
build/haiku-remote --host 127.0.0.1 --port 10900 --cookie-file /tmp/mock-cookie \
  --width 1024 --height 700 --seconds 2 --output /tmp/haiku-remote.png
```

The mock gates on the session cookie the way `app_server` does: it mints one per
run, publishes it with `--cookie-file` (mode 0600), and expects it as the first
frame. Leave the cookie off and the client refuses locally with exit status 3
before any socket is opened; `--no-cookie` makes the mock model the broker path
instead.

The X11 frontend has been live-validated against Haiku on Linux, including
keyboard and pointer input, incremental redraws, text rendering, and performance
instrumentation. The SDL frontend has been integration-tested on ARM64 Linux
against the fragmented protocol mock; the same source uses SDL's Win32 and Cocoa
backends on Windows and macOS. Native builds on those two operating systems are
still required before publishing platform-specific binaries.

The renderer handles every server-to-client drawing opcode currently defined by
the protocol, including Beziers, all gradient shape variants, offset text,
affine-transformed geometry and bitmaps, and variable-width patterned strokes.
The client still logs the first occurrence of unknown future opcodes.

`RP_SET_CURSOR`, `RP_SET_CURSOR_VISIBLE` and `RP_MOVE_CURSOR_TO` are decoded and
kept as session state, reachable through `Session::cursor()`. The X11 frontend
turns the server's cursor into a native `XCreatePixmapCursor` -- exact shape and
hotspot, colour reduced to two tones because core Xlib has no ARGB cursor -- and
replaces it with an empty cursor while the server says the pointer is hidden.
`haiku-remote --draw-cursor` composites the cursor into the captured PNG, at full
colour and with alpha, so a headless capture can show it too. The SDL frontend
does not apply the cursor yet.

## Windows and SDL verification gaps

Part 4 brought the profile format, the config-path rules, and the managed-
transport interface to parity across the three operating systems, and everything
that can be verified on a Linux host **is** verified: the whole core compiles,
all seven test suites pass (`core / render / profile / library / tunnel /
connect / xplatform`), and the cross-platform format and per-OS path rules are
driven by data so they are exercised here without being on macOS or Windows.

Where the two platform-specific pieces stand:

- **The Windows `ManagedProcess` is built and tested on Windows** (Windows
  Server 2022, MSYS2 UCRT64, g++ 16.2, the built-in `ssh.exe`,
  OpenSSH_for_Windows 9.5p2; 0 warnings with `-Wall -Wextra -Wpedantic`). The
  `#ifdef _WIN32` path -- `CreateProcess` into a
  `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` Job Object, the stderr pipe and its
  reader thread, `SystemCommandRunner`, the Winsock `pick_free_local_port` --
  is covered by the Windows checks in `tests/tunnel_tests.cpp`, which use the
  test binary itself as their fixture (and, copied to `ssh.exe` first on
  `PATH`, as a fake ssh): exact stderr capture, its bound and a 1 MiB flood;
  the runner's stdout, stderr lines, exit status, timeout and Cancel; a tunnel
  that comes up, is refused, stalls or is cancelled; and no `ssh.exe` left after
  a disconnect, an `ExitProcess` or a `TerminateProcess` of its client. A child
  inherits only its own three standard handles (`PROC_THREAD_ATTRIBUTE_HANDLE_
  LIST`), not another child's pipe. With `HAIKU_REMOTE_TEST_SSH_AUTHFAIL=
  user@host[:port]` they also run a real `ssh.exe` that fails to authenticate,
  and with `HAIKU_REMOTE_TEST_SSH_TUNNEL=user@host[:port]` (plus
  `HAIKU_REMOTE_TEST_SSH_IDENTITY`) a real `ssh.exe -L` through the same three
  endings. The orphan sweep is POSIX-only by design: on Windows the job object
  already took the program down.
- **The SDL frontend is now built and smoke-run on Haiku and Linux, but not on
  Windows or macOS.** It was built on Ubuntu 24.04 and, with a live window
  drawing the mock's scene, on Haiku x86_64 and the 32-bit hybrid
  ([`build-runbook.md`](build-runbook.md)). The rest of this paragraph is about
  the Linux builder this was written on: **the SDL frontend still cannot be built
  here.** `src/sdl_main.cpp` needs
  SDL2, which is absent on this host, so `make` reports `haiku-remote-gui:
  SKIPPED` loudly rather than silently. Where the SDL2 *headers* are present a
  maintainer can `make syntax-check` to parse it; a real build and a live
  session against `app_server` on Windows (Win32 backend) and macOS (Cocoa
  backend) are still required before publishing platform-specific binaries. The
  SDL frontend also does not yet apply the server cursor.
