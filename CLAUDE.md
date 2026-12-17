# CLAUDE.md

## Talent eligibility (2026-09-06)

The panel roster and assignment policy include only participants whose SDK
`IsSupportTalkback()` capability is true, excluding the station itself.
Unsupported/unknown participants are not disabled talent entries and must
not be manually or automatically assigned. `talkback_eligibility.h` owns
the shared policy; housekeeping refreshes capabilities and clears intent
for known-ineligible users. Channel labels/counts exclude their stale SDK
membership while the healer removes it. Missing room-local participants
remain distinct from known-ineligible ones, preserving breakout membership.
Run CTest plus `node tests/app/test_talent_panel.js` for regression coverage.

Project notes for Claude Code sessions working in this repository: **ZComms**,
a standalone intercom built on the Zoom Meeting SDK. Update this file in the
same change as any substantive work — docs-updated is part of done.

## Where things stand

Two things exist: the **Spike A harness** (`spikes/a-tx-latency/`) and the
**audio engine core** (`src/audio/`, plan §6.1–6.3). There is no app shell, no
UI, no channels, no admin, no packaging, and Phase 1 has not started. Two
spikes still carry kill criteria that can invalidate the architecture.

Before writing code, read `docs/PLAN.md` end to end. It exists specifically to
stop work starting in the wrong place.

### The audio engine (`src/audio/`)

Built and verified on real hardware. The chain, and the order is load-bearing:

```
capture -> input gain -> limiter -> PTT envelope -> sidetone tap
        -> 20 ms frames -> ring -> TX pacer -> FrameSink
```

- The limiter sits **before** the PTT envelope so gain reduction does not pump
  against the ramp depending on whether PTT is held.
- The sidetone tap is **after** the envelope, so it monitors what is actually
  being sent. Silence while not transmitting is correct, not a bug.
- `FrameSink` is the seam. `ZoomMicSource` is one implementation; `WavSink` is
  the other, and it is what lets the whole engine be exercised with no meeting
  and no SDK. Use it — the properties that matter here are properties of a
  waveform.

Verified: 22/22 unit tests; on a real GoXLR, 363 ticks / 363 sends /
0 underruns / 0 ring drops, 20 ms grid held to 0.38 ms worst lateness, and a
scripted PTT cycle produces clean gating in the recorded WAV with no clipping.

`zcomms-engine --help` drives all of it. `--ptt-cycle <on,off>` scripts the
press/release pattern so ramp behaviour is inspectable without a person
holding a key.

### zcomms — the talkback panel (Phase 1 slice), END-TO-END VERIFIED

`zcomms.exe` (src/app) is the product's core loop, live-verified 2026-08-27
in a **fully automated** run: joined the meeting, was made host, created the
channel, **auto-admitted** the listener from the waiting room
(`AdmitAllToMeeting`), auto-invited it, and the 700/1000 Hz test signal was
detected at the listening client's render endpoint at ~10^7:1 dominance
(`zcomms-tap`, Goertzel across every playback endpoint).

Operational truths that run established, beyond Spike A's list:

- **The Zoom web client cannot receive talkback** (`IUserInfo::
  IsSupportTalkback()` = false; inviting it fails INVALID_PARAMETER). The
  roster carries the flag and the app skips and says so. Panelists must be on
  a native client.
- **The web client's host menu has no "Make Co-Host"** — only "Make Host".
  Host works fine for channel creation, and zcomms-as-host is the smoothest
  operational shape: it admits its own listeners.
- Verification without ears: `zcomms --latch --test-signal` transmits a
  700/1000 Hz beep pattern through the same ring/pacer as live audio;
  `zcomms-tap` finds it. This pair is the repeatable e2e test.

### Multi-channel: ROUTING PRIVACY VERIFIED LIVE (2026-08-29)

The intercom's core claim proven against a real meeting with the
matched-filter e2e: with a native listener confirmed on CH 1 —

- **CH 1 keyed** → probe detected at the listener: 7/8 bursts, correlation
  peak **0.978**, PSR 5.8.
- **CH 2 keyed only** (8 s of audio transmitted into it throughout) → the
  CH 1 listener heard **nothing**: 0 bursts, peak 0.270 / PSR 1.2 = floor.

Same transmitter, listener, bus; only the key differed. Channel isolation is
real. Re-run any time: bring up `zcomms --channels 2 --test-signal`, then
`POST /act "talk <slot> on|off"` + `zcomms-tap` per phase — no silence
needed since the chirp/matched-filter rework.

Open defects (2026-08-28), still standing:

- ~~zcomms hang (AppHangB1)~~ -- **ROOT-CAUSED AND FIXED 2026-09-02
  (v0.1.12), with a captured stack.** When stdout is an inherited pipe that
  NOBODY DRAINS, the app's own status output (~2 KB/s) fills the 64 KB pipe
  buffer and the next `printf` blocks FOREVER inside the CRT stdout lock. The
  dump taken from a live reproduction shows thread 0 -- the main thread -- at
  `ntdll!NtWriteFile` <- `KERNELBASE!WriteFile` <-
  `ucrtbase!common_flush_and_write_nolock` <- `common_vfprintf` <- zcomms.
  Any other thread that then printfs blocks on the same FILE lock, the message
  pump stops, and Windows reports AppHangB1. **Explorer / Start-Menu launches
  were never affected** -- only launches from a shell or script whose output
  is not being read, which is exactly how the 2026-09-02 v0.1.10 occurrence
  was started (`Start-Process` from a tool call) and why it left no log.
  Fixed by routing console writes through a BOUNDED, DROPPING queue on its own
  thread (`ConsoleQueue`, cap 256 -- a wedged console costs console output,
  never the app), which is why that property is now pinned by a
  mutation-verified test. Regression-tested: installed v0.1.12 under the
  identical inherited-undrained-pipe conditions stayed responsive for 300 s;
  v0.1.10 wedged at 165 s. The 2026-08-28 occurrence (~40 s after 8 s of audio
  into an empty channel) is CONSISTENT with the same mechanism -- that harness
  also ran under a console -- but was never captured, so it is not proven.
- ~~zcomms-tap Goertzel fragility~~ — fixed 2026-08-28: chirp probe +
  matched-filter/PSR detection; field-proven both directions on a noisy bus.

Also observed: a dead web session can linger as a **ghost participant
holding host** for ~1–2 min; it can even kick joiners. Wait it out — host
auto-reassigns (twice it landed on zcomms itself, which the retry loop turns
into a win).

### Spike A — RESULT: the thesis survives

Measured live 2026-08-26 against a real meeting, over the **talkback
transport** (`IMeetingTalkbackController::SendAudioDataToChannel`, which the
product now prefers — see below):

- **median 165.0 ms, p95 193.6 ms** one-way, harness → channel → a plain
  Zoom client's output. 55 samples, MAD 4.2 ms, jitter (p95−p50) 28.6 ms.
- Both inside plan §9's ~250 ms kill criterion. Bracketed against the 33.2 ms
  local bias: true Zoom-path median in (132, 165] ms.

Established alongside the number, each live-verified:

- **The product's TX path is talkback channels, not the virtual mic.** The
  owner's goal is "talk to the panelists inside the client's meeting";
  `IMeetingTalkbackController` (SDK ≥7.0) does channel routing *inside* one
  meeting — which supersedes plan §1's premise that routing cannot exist
  there. Max 16 channels, 10 listeners each, per-channel meeting ducking.
- **Talkback works under PKCE public-app-key auth.** No JWT, no client
  secret, no raw-data license. The virtual mic's send window never opened
  under this auth (`HasRawdataLicense()` false); if the party-line/virtual-mic
  case ever matters, expect it to need JWT auth.
- **Channel creation needs co-host role** (`SDKERR_NO_PERMISSION`, 12, as a
  guest; works seconds after promotion). No account entitlement beyond that —
  `IsMeetingSupportTalkBack()` was true on an ordinary account.
- **A plain Zoom client hears channel audio with no app installed.**
- **The receiving client renders talkback to the default-communications
  endpoint** (the GoXLR "Music" bus on this machine), *not* its configured
  speaker device. Cost several runs; the harness's `--tap-all` mode (taps
  every playback endpoint at once, each with its own correlator) exists
  because of it and ends that class of failure permanently.

Verified before the live run:

- `spike_a_tests` — 22/22.
- `--self-test` recovers known delays of 45/150/275/600 ms to within 0.1 ms
  through the full signal → correlation → timebase chain.
- `--calibrate` — 13/13 bursts resolved, 0 underruns, 0 gated ticks, 20 ms grid
  held to 0.01 ms mean lateness. Local render+loopback bias **33.2 ms**, which
  is the lower bound of the bracket any Zoom figure gets reported against.
- `--check-auth` — `AUTHRET_SUCCESS`.

**Do not quote a latency number from anywhere until a live run produces one.**
Run `--self-test` before believing any live figure; the live run has no ground
truth by construction, so that is the only place the instrument gets checked.

### The diagnostic stream + the two watchdogs (2026-09-02, from the v0.1.10 hang)

v0.1.10 wedged on the owner's machine ~4 minutes in, settings drawer open.
WER logged **AppHangB1** -- "zcomms.exe stopped interacting with Windows and
was closed" -- which is a HANG, not a fault, so the v0.1.7 crash trap could
not fire. (The hang itself was root-caused later the same day and fixed in
v0.1.12 -- see the open-defects list above; the console sink was the cause,
not merely the blind spot.) The investigation first hit two defects that made
the incident unknowable, and both are now fixed in `src/app/diag_log.{h,cpp}`:

1. **A console-launched run wrote no log at all.** `BindStdio()` returned
   early whenever `STD_OUTPUT_HANDLE` was valid, so a run started from a
   shell never opened anything under `%APPDATA%\ZComms\logs`. The owner's
   failing run left zero trace. Now stdout/stderr go into a pipe and a pump
   thread fans each line out to the log file **always** and to the console
   when one exists.
2. **The log could not be read while the app ran.** `freopen_s(..., "a")`
   opens with no share flags: `Get-Content` and even
   `File.Open(FileShare.ReadWrite)` failed with a sharing violation. During a
   hang the log IS the evidence. The pump now opens it `FILE_APPEND_DATA` +
   `FILE_SHARE_READ|WRITE|DELETE`, and being the ONE writer strengthens the
   v0.1.8 chronology guarantee rather than weakening it.
3. **Logs grew unbounded** -- 43.9 MB from one session, almost all of it the
   `\r` status meter repainted every tick (~2 KB/s, and on disk `\r`
   overwrites nothing, so it was ONE 43 MB line). The splitter
   (`diag_line.h`, unit-tested) routes `\n`-terminated lines to file+console
   and `\r` segments to the console ONLY; the meter is throttled to 4 Hz and
   drawn only when a real console window exists; a `[heartbeat]` line carries
   the same counters into the log once a minute. Parts cap at 8 MB (4 parts,
   cycled and truncated on reuse) and the directory keeps the last 10 runs.

**The drop-not-block property is now a TEST, not a reading of the code
(2026-09-02).** The console hand-off is `src/app/console_queue.h`
(`ConsoleQueue`, cap 256, drops the ARRIVING line and counts it) and the size
policy is `src/app/log_parts.h` (`LogParts`), both pinned in
`tests/app/test_diag.cpp`. The queue owns its own mutex and condition variable,
unlike this repo's other extracted units -- "a push returns while the consumer
never will" is a property OF the synchronisation, so the test has to drive the
same code the app runs. The key case wedges a consumer thread inside one
"write" forever and asserts 100k pushes still return (bounded by a 5 s future
wait, so a reintroduced blocking enqueue FAILS the suite instead of hanging
it -- verified by temporarily making Push wait for space: the run wedged).
Drops now also say so in the FILE (`[diag] console wedged: dropped N ...`,
throttled to 1/s); `console_dropped` was counted into a field nobody read.

Two things that were asserted and are now shown:

- **The rotation WRAP is proven end-to-end.** Driven with `kMaxPartBytes`
  temporarily at 60 bytes: parts 0->1->2->3->0->1, part 3's note reads
  "continuing in part 0", and reopened part 0 held only the LATE lines --
  CREATE_ALWAYS truncates on reuse, as designed. It also exposed a real
  cosmetic bug: the note said "continuing in part 4", a file that never
  exists. Fixed (`LogParts::next_part()`), pinned.
- **The `[heartbeat]` line was meeting-session-only.** It lives in the session
  loop, so an idle app -- the join card, where it sits whenever it is not in a
  meeting and where v0.1.10 hung with the drawer open -- wrote NOTHING after
  startup (the owner's 5-minute idle run: a 510-byte log whose last write never
  moved). "Nothing was written" and "the process wedged at startup" looked
  identical in the file. The join-card loop now beats too
  (`[heartbeat] join card  signed_in N  feeds N`, 1/min, verified over a
  140 s idle run: three lines, 60 s apart).

Instruments, both proven with `--selftest-hang <ui|main> <seconds>` (hidden,
the sibling of `--selftest-crash` -- an instrument nobody has watched work is
a guess, and v0.1.10 shipped a watchdog that had never fired):

- **The main-loop watchdog is now app-lifetime**, not session-scoped. It used
  to be created inside the meeting session, leaving the join-card loop --
  where the app sits whenever it is not in a meeting, drawer fully usable --
  watched by nothing.
- **A UI-thread watchdog** (`shell_window.cpp`). AppHangB1 is about the
  window's thread, which is the WebView2 STA thread, not the main loop. The
  pump beats every iteration and on a 500 ms `WM_TIMER` (an idle
  `GetMessageW` blocks legitimately and would otherwise look wedged); a
  watcher thread reports the thread id, the duration, and what the MAIN loop
  was doing (`SetMainPhase`/`MainPhaseDescription`).
- **Both report through `DiagEmergency`, never printf.** printf can BE the
  hang: a console wedged by a QuickEdit text selection blocks every writer
  inside the CRT's stdout lock, and the old watchdog reported down exactly
  that channel. `DiagEmergency` writes with `WriteFile` to its own appending
  handle plus `OutputDebugStringA`.
- Stalls report at the crossing and again every threshold, so a log tail full
  of stall lines is unmistakably "it died hung" rather than "it blipped".
- **Quit is bounded**: closing the shell window only sets `quit_req`, and if
  the main loop has not finished teardown 20 s later we name the phase and
  exit ourselves instead of waiting for Windows to report the hang.

Two gotchas found building this, both worth not rediscovering:

- **Do not keep the raw inherited `STD_OUTPUT_HANDLE` value.**
  `freopen("NUL", stdout)` closes fd 1, which closes that handle, and Windows
  hands the freed slot to the next `CreatePipe` -- the console sink then
  pointed at our own pipe and the pump read what it had just written (50 MB
  of the same three startup lines in six seconds). `DuplicateHandle` first.
- **`PeekNamedPipe` from another thread deadlocks against the pump's blocking
  `ReadFile`** on the same handle (synchronous file objects serialise). The
  first `DiagFlush` did that and hung every exit path. It now pushes a
  sentinel line down the pipe and waits for the pump to acknowledge it.

**NOT diagnosed: the v0.1.10 hang itself.** The shell thread waits on nothing
the main thread holds -- every control-surface action stores an atomic or
pushes to a mutex-guarded edge list on a ControlServer thread, the panel's
only channels are `fetch` and `EventSource`, and the shell thread's sole
cross-thread traffic is `quit_req`. The invariant in shell_window.cpp's header
holds in code. The strongest untested suspects, in order: console output
wedging the main thread inside the CRT stdout lock (the meter was writing 2
KB/s to conhost, and a QuickEdit selection blocks writers indefinitely --
addressed by moving console writes behind a dropping queue on their own
thread); and the 5-second device enumeration, which builds and destroys a
whole `ma_context` -- `CoInitializeEx(MTA)` + one `IMMDevice::Activate` per
device -- on the main loop, bounded only by the slowest audio driver
installed. Both now name themselves in the log if they are it.

### A real windowed app (2026-08-30)

`zcomms.exe` is a **Windows-subsystem** exe (`WIN32_EXECUTABLE`, entry still
`main()` via `/ENTRY:mainCRTStartup`): double-clicking never creates a
console -- the console window alongside the panel read as not-a-real-app
(owner). The printf diagnostic stream is still load-bearing;
**`StartDiagnostics()` in diag_log.cpp now routes it, superseding
`BindStdio()`'s pick-ONE-destination policy** -- that early return cost the
whole v0.1.10 hang investigation (see the section above). A dated log file
under `%APPDATA%\ZComms\logs\` is written unconditionally, and teed to a
console when one exists: an already-redirected/inherited stdout
(pipes, scripted runs) or the parent terminal via AttachConsole (dev runs --
note the shell prompt returns immediately; GUI exes are not waited on).
Console hotkeys and the status meter run only when a console WINDOW exists
(`g_console_keys`); the old hide-the-console hack is gone -- any console
present now belongs to the operator's own terminal.

App identity/chrome (same day): the icon is `src/app/zcomms.ico`, rendered
by `tools/make-icon.py` (Pillow; dark tile, amber transmit mark) --
re-run the script, never hand-edit the .ico. It is resource `1` in
version.rc (Explorer/taskbar), the shell window class icon, and the
installer's MUI icon. The shell window's native title bar is dark
(`DwmSetWindowAttribute` 20, set before ShowWindow; harmless no-op pre-
20H1). The panel's ops strip shows ONLY the latest event, click toggles
the scroll-back -- the full history rendering as a log wall was
owner-flagged; the information stays because it is the mid-show
"why isn't my key reaching anyone" surface.

### The panel is a native window (2026-08-29)

`src/app/shell_window.cpp` hosts the panel in **WebView2** on a dedicated STA
thread (the main thread pumps the Zoom SDK and must never own a UI message
loop). Client area is exactly the panel's designed 1000x640; closing the
window quits the app (`on_closed` -> `quit_req`). The SDK is fetched at
configure time from NuGet into `build/webview2/` (loader DLL staged beside
the exe); if the download or the runtime is absent the app falls back to the
old Edge/Chrome `--app` window. This is also the Mac-port shape: same panel
HTML, WKWebView shell.

### The crash trap (2026-08-31, from a real field crash)

v0.1.6 died at join on a work-managed machine as WER's anonymous
"ucrtbase.dll 0xc0000409" -- the CRT fail-fast, which is what an uncaught
C++ exception, abort(), or a CRT invalid parameter all become in a
Windows-subsystem exe. That machine's policy allowed photographing the
screen but not copying files off, so `src/app/crash_trap.{h,cpp}` makes
the screen the diagnosis surface: every fatal route (std::terminate,
SIGABRT, CRT invalid parameter, purecall, unhandled SEH, plus a try/catch
around Run() so a main-thread throw keeps its type and what()) logs
`FATAL: <detail>` and holds a system-modal "ZComms crashed" box showing
the same text. `zcomms --selftest-crash throw|abort|av|invalidparam`
(hidden flag) proves the trap on any machine. Gotcha: `src/audio/signal.h`
shadows the CRT's `<signal.h>` on the app's include path, so `<csignal>`
does not compile there -- crash_trap.cpp declares `signal()` itself.

ROOT CAUSE, live-diagnosed 2026-09-01 via the v0.1.7 crash box + a photo
of the log: **a CRT invalid parameter raised on a background thread right
after InitSDK -- the Zoom SDK's own post-init work on that locked-down
machine** (the handler is process-wide; sdk.dll shares our ucrtbase). The
log proved the main thread healthy underneath the box: auth SUCCESS,
join, meeting CONNECTING. v0.1.8 therefore makes the invalid-parameter
route NON-FATAL by policy -- the CRT's defined continue semantics (the
call fails with EINVAL), logged loud/counted/rate-limited
(`InvalidParameterCount()`); every other route stays fatal. Also from
that log: the diagnostic stream opens in APPEND mode -- the original "w"/"a"
split gave stdout and stderr independent file positions and shuffled the
FATAL line into the middle of the first field crash log; chronology in a
crash log is evidence.

### The talkback delivery laws (2026-08-29, a full day of live hunting)

The day's no-audio mystery decomposed into three independent laws, each
found live and each now enforced or surfaced:

1. **Talkback delivers ONLY while this client's meeting audio is OPEN.**
   Muted (e.g. mute-on-entry), `SendAudioDataToChannel` is ACCEPTED --
   sends count, zero failures, members confirmed -- and every member hears
   silence. Unmuting makes the same channel audible (owner-found).
   Enforced: `UnmuteSelf` after JoinVoip + housekeeping re-open every 2s +
   the panel's MTG MIC lamp. The open-mic hazard is closed by
   **auto-suppress** (the ZoomISO pattern, confirmed by Zoom via the
   owner's contact): a never-fed SDK virtual mic (setExternalAudioSource,
   in-process API, NO driver) = open but silent to the room.
   **Live-verified 2026-08-29 16:12: works under the broker-JWT auth** --
   so that tier DOES carry the raw-data entitlement (bare public-app-key
   did not; HasRawdataLicense was false there). Fallback when absent is a
   loud ops line; the operator points Zoom at a dead input.
2. **Talkback does not cross breakout rooms** (CoreVideo found it the same
   morning in the same production meeting, same person: invites refused
   `WRONG_USAGE` cross-room; and a member who IS in the channel but in
   another room hears nothing). ZComms is breakout-aware
   (`src/zoom/breakout.{h,cpp}`): the healer skips cross-room invites,
   cross-room cells go dark with `in <room>` and refuse the press, the
   rail shows the station's room, and settings has a STATION ROOM picker
   (assistant rights = free movement; attendee = assigned room only). BO
   user ids are their own GUIDs -- the NAME is the only join to the
   roster. NOT live-verified yet (needs a breakout production).
3. **A same-account host collision hangs the join unless answered**: the
   operator's own Zoom client hosting a meeting + ZComms ZAK-joining as
   the same account fires `onEndOtherMeetingToJoinMeetingNotification`;
   unanswered it hangs forever ("app isn't responding"). We Cancel(),
   fail the join with a named local code (kFailAccountBusyElsewhere), and
   tell the operator to leave the other meeting or join one they don't
   host. Corollary for tests: for own-PMI sessions, let ZComms host; the
   operator's client must NOT be in the PMI (either order collides).

Two more laws adopted 2026-08-30 from CoreVideo's live measurements (same
production; both cost real debugging there). **Live-verified same day**
(external meeting 96553474365, ~10 participants, operator listening on a
second device auto-assigned to CH 7): silent bring-up -- 7 auto-assigns,
zero chat traffic; keyed CH 7 -> chirps + meeting duck heard, released ->
restored; `notify 6` landed on the target client only; 10k+ sends 0
failures; clean quit. No talent reported a volume drop on assignment
(unity-at-create doing its job).

4. **Zoom DUCKS a channel member's meeting audio BY DEFAULT** -- merely
   being placed in a talkback channel reduces their meeting volume, and
   talent reported the drop on mere assignment. `SetChannelBackgroundVolume`
   is a channel-scoped 0.0-2.0 gain (1.0 = unity; one call covers late
   joiners). Enforced by `src/zoom/duck_plan.{h,cpp}` (pure, unit-tested):
   unity the moment each channel is ready, duck (0.2) only while that
   channel is keyed, one paced SDK call per pass (the per-call rate limit
   applies to volume calls too), refusals retried with backoff. This
   replaced the old permanent `SetBackgroundVolumeAll(0.2f)` at bring-up,
   which had every member's meeting audio at 20% for the whole session.
5. **`SendAudioDataToChannel` is MONO ONLY.** `ZoomSDKAudioChannel_Stereo`
   returns `SDKERR_SUCCESS` and delivers NOTHING audible; the header's
   "mono or stereo" claim lies. Our whole chain is mono by construction --
   if a stereo source ever arrives (extern program feeds are on the
   roadmap), downmix before the SDK boundary, never declare stereo.

Diagnostic instruments built for the hunt (keep them): `chsends` (Zoom-
accepted sends) + `sent_mask` first-audio ops lines; `txpeak` (post-
envelope level -- separates "transmitting" from "shipping silence");
the settings TONE toggle (700 Hz REPLACING the mic inside the live chain);
keyed-but-empty warnings (amber ARMED key = talking to nobody). Log
hygiene: speex warns per-frame if the AEC runs reference-starved
(EchoCanceller bypasses until a reference frame ever arrives);
onUserAudioStatusChange fires per mute by ANYONE (log self only); the
console hides while the shell window is up. The AEC sidetone-reference
self-cancellation theory was BENCHED AND REFUTED (0.4 dB at zero lag,
pinned in test_aec) -- the sidetone reference was wrong anyway and is
decoupled; a real far-end reference (WASAPI loopback) is future work.

### Direct talk + the invite rate limit (2026-08-29, live 12-person meeting)

**Zoom rate-limits back-to-back talkback calls (code 18) on INVITES too**,
not just CreateChannel: the healer's one-batch-exchange-per-person every 2s
drew `SDKERR_TOO_FREQUENT_CALL` on every pass. Rules now enforced in code:
one `InviteMany` batch per channel per pass, per-(channel,person) backoff
(5s doubling to 60s; 10s patience after a successful Execute for the async
confirmation), prune intent/backoff when a person leaves (ids recycle).

**`ALREADY_EXIST` on an invite is confirmed presence (#46, 2026-10-08):** `OnChannelUserJoinResponse` records the member on it exactly as on `Ok`. It used to record only `Ok`, so the healer's `want && !have` stayed true and it re-invited the same person every 5-60 s. Unit-pinned; NOT yet live-verified in a meeting.

**The direct-talk model:** the full 16-channel bank is provisioned up front
in ONE CreateChannel(16) request (keying must only SELECT); each capable
participant auto-lands on their OWN channel so their key wears their name;
spillover past 16 goes to the least-loaded channel; a partial grant proceeds
after three rounds. Panel: ALL CALL + LATCH ALL (verbs `talkall`/`latchall`),
empty spares hidden on the desk grid.

**EDIT TALENT shows the WHOLE bank (2026-09-02).** The chip set was
in-use ∪ theirs ∪ ONE spare, which meant the only empty channel an operator
could reach was the lowest-numbered free one -- "the edit talent doesn't seem
to do anything you can't change channels" (owner). The assign path itself was
never broken: `assign <slot>:<uid> on|off` -> `assign_edges` -> `intent` ->
the healer's `InviteMany`/`Remove`, and `roster[].chans[]` publishes
`members ∪ intent`, so a chip lights on the next 100 ms state frame, ahead of
Zoom's async join confirmation. All 16 chips now render (a channel someone
else is on is marked `busy`, still clickable -- a channel takes ten), and a
`tb:false` row says WHY it has no chips and what fixes it (web client -->
rejoin on the desktop app) instead of a bare NO TALKBACK tag. ZComms never
calls DestroyChannel -- the bank is provisioned once -- so CoreVideo's
destroy-leak-into-the-16-cap defect has no analogue here.

### Chat signaling (2026-08-30, plan docs/plans/2026-08-29-chat-signaling-channel.md)

Zoom chat is the data side-channel. Wire format (`src/zoom/signal_protocol`,
pure): literal prefix `~ZC1~` + one flat JSON line; kinds cue/assign/
fallback/hello; unknown prefix versions and kinds are IGNORED, never errors.
Sends queue through `SignalOutbox` (pure): one send per 300ms, FIFO capped
64 drop-oldest with a counted stat -- the per-call rate limiter (code 18)
applies to chat like everything else. SDK glue `ChatSignals`
(IMeetingChatCtrlEvent; builder chain SetContent/SetReceiver/SetMessageType/
Build -> SendChatMsgTo) decodes inbound, tracks `can_chat` from chat-status
events (host restricting chat = fallback path down, one ops line per
transition), and best-effort deletes its OWN echoed signaling messages --
**the SDK has no invisible/data-only chat; a receiver's stock client may
render inbound protocol lines** (private messages are at least invisible to
third parties). App: verbs `cue <slot> on|off` and `notify <slot>`.
**The bring-up is silent by default (2026-08-30, owner ruling):** the
auto-assignment courtesy chat ("you are on talkback CH n") is OPT-IN via
`--announce` -- fired automatically it messaged an entire production's
meeting, audience included (Office Hours, 2026-08-30). The panel's explicit
`notify <slot>` verb works regardless. The `fallback` signal is likewise no
longer To_All: it goes only to known peer desks (senders whose chat decoded
as ours -- `ChatSignals::peers_`); with no peers it sends nothing, because
a stock client renders inbound `~ZC1~` lines and a non-desk gains nothing
from seeing one. onChatMsgNotification's `content`
param is documented "currently invalid" -- use IChatMsgInfo::GetContent().
Live checklist NOT yet run (needs a meeting + a second desk for the
cue leg): notify renders only in the target client; desk-to-desk cue logs
+ self-deletes; host-only chat draws the ops warning.

### Sub-production rooms (2026-08-30, plan docs/plans/2026-08-29-breakout-subproduction-comms.md)

Programmatic breakout staffing for sub-productions (green room, per-segment
crews). Shape: a PURE planner `PlanRooms` (`src/zoom/room_plan.{h,cpp}` --
also now owns the SDK-free `BreakoutState`/`BreakoutRoomInfo` structs) diffs
a desired layout against the live state into ordered actions; a PURE
`ReachFor` (`src/zoom/reach.{h,cpp}` -- owns `RoomOfName`, the ONE
room-resolution rule; `BreakoutRooms::RoomOf` delegates) splits each
channel's membership into reachable-now vs present-but-elsewhere. SDK glue
is confined to `breakout.cpp`: `CreateRooms` (ONE batch transaction per
pass -- the talkback rate-limit lesson preemptively), `AssignByName`
(pre-start `AssignUserToBO`, running `AssignNewUserToRunningBO` /
`SwitchAssignedUserToRunningBO`; all name-resolved via IBOData),
`StartSession`/`StopSession`, all async-confirmed via
IBOCreatorEvent/IBOAdminEvent; IBODataEvent's change callbacks feed
`ConsumeRoomsDirty`. Panel verbs: `bo layout <room>:<p>,<p>;<room>:<p>` /
`bo apply` / `bo start` / `bo stop`. Re-provisioning is FLUSH-AND-CONVERGE:
any room transition clears `invite_backoff` + forces an immediate healer
pass (cross-room invites already skipped), never a second membership
engine. Channels publish `reach {ok[],dark[[name,room]]}`; a cell whose
whole population is elsewhere goes dark and refuses the press; a partial
group stays keyable with "N elsewhere"; keyed-unreachable logs an ops line.
Rights honesty: creator/admin only via rights callbacks; every verb names
the missing right.

**LIVE-VERIFIED 2026-08-30** (external meeting 96553474365 with 4 running
breakouts, station hopped main <-> Video Test Room): room enumeration,
station-room truth, dark cells + key refusal for cross-room people, reach
restoring on return, session surviving both hops. Four live defects found
and fixed in the process: (1) a breakout move is a full
JOIN_BREAKOUT_ROOM -> RECONNECTING -> CONNECTING rejoin -- session_alive()
tolerates those, and a deliberate move arms a 20s grace window that clears
only after the status has visibly LEFT and RETURNED to INMEETING (clearing
on the first still-INMEETING tick re-armed the meeting-over exit); (2)
GetCurrentBoName() goes STALE after returning to main -- IsInBOMeeting()
is the authority, my_room is forced empty when it is false; (3) the roster
only shows the current room's occupants while breakouts run, so the
uid-prune is DISABLED while started (it turned the healer destructive:
one hop and it began removing every main-floor member); (4) removals are
room-scoped and backoff like invites; the station's own BO-instance ghost
(same display name, fresh id) is never auto-assigned. NOT yet verified:
bo layout/apply/start against our own rooms, cross-room audio realign
delivery, the chat-notify visual on a stock client.

### Extern feeds: latched sources into channels (2026-09-01, v0.1.9)

The ZoomISO capability, built (spec docs/plans/2026-09-01-extern-feeds.md):
route one channel (or pair, downmixed -- law #5) of a multichannel capture
device into one talkback channel, LATCHED, so a larger intercom uses Zoom
as its last mile. Shape: `MultiCaptureDevice` (devices.cpp, native channel
count -- the channels=1 open would downmix the whole device) ->
`FeedChain` (extern_feed: extract/downmix, gain, limiter, latch = Envelope,
own ring; no AEC, no PTT) -> `ChannelBankSink` composes PER-SLOT frames on
the one pacer clock via `ChannelMix` (pure) and sends distinct mixes with
`TalkbackChannels::SendToSlot`. **Both ducks are SIGNAL-GATED
(`SignalGate`, -50 dBFS, 800 ms hang), never state-gated** -- the ZoomISO
refinement: a latched-but-silent feed leaves members' meeting audio at
unity (DuckPlanner now takes an activity mask), and the barge duck (feed
to 30% under the operator, decision B) engages only while the voice
actually carries audio. Feeds are app-lifetime (`FeedBank` in main.cpp),
persisted in `%APPDATA%\ZComms\feeds.env`, restored at launch; panel
settings drawer has the picker/LATCH/gain rows and cells show a FEED tag.
The feeds block spans the whole drawer (`.field.wide`) because it does not
fit a 260 px auto-fit column -- the first cut truncated device names to
"Sur" and clipped the channel placeholder. The add-feed form is a labeled
SOURCE / CHANNEL / HEARD BY stack, and CHANNEL is a real picker built from the
device's native count: `DeviceInfo::channels` (a per-device
`ma_context_get_device_info` in `ListDevices`, widest native format wins)
rides to the panel as `micchans[]`, parallel to `mics[]`. 0 = the backend
would not say, and then the free-text field takes over rather than the UI
inventing a channel map. `--list-devices` prints the count too.
Verbs: `feed set <slot> <device:ch[-ch2]>` / `feed latch <slot> on|off` /
`feed gain <slot> <db>` / `feed off <slot>` (slots 0-based like every
other verb). Unlatch drains the ramp-out tail before the slot stops being
serviced (cutting it would put back the click the envelope removes).

**A destination is a PERSON, not a number (owner, 2026-09-02).** v0.1.10's
`INTO [CH 1..CH 16]` dropdown made the operator translate a slot number back
into a name the panel already knew -- the intercom-grid model's whole point
is that a channel wears the person on it. So the destination picker is
grouped "on a channel now" (the person's label, `· ch N` demoted after it)
over "spare channels" (`ch N -- nobody on it yet`; a feed may legitimately
be latched where nobody is yet), rebuilt off a label signature; feed rows
stack the person over a dim source line, because a name and a device name
cannot share one line at 1000 px without cutting one, and the one that must
never be cut is the person. Slot numbers stay wherever they are the honest
identifier: the ops log, the verbs, and a cell for a channel with no one on
it. The panel is renderable with no meeting -- extract `kPanelHtml` to a
file, append a mock `S`, serve over http (file:// is blocked) and shoot it
at 1000x640, the shell's exact client size.

Verified: 100/100 unit tests (gate, mix truth table + ramp + clamp,
extract/downmix, spec/env round-trip, chain latch semantics); live on this
box: verbs -> GoXLR multichannel device opened, latch/gain applied,
feeds.env written, restored on relaunch. **NOT yet live-verified in a
meeting (M0 gates)**: distinct simultaneous per-slot streams from one
client (ZoomISO proves the SDK side), the hours-long latched send into an
empty channel (the 2026-08-28 AppHangB1 pattern -- soak it), feed audible
to members, latched-silent leaving meeting at unity, barge duck audible.

### Shared intercom roadmap with CoreVideo (owner, 2026-08-30)

Zoom is the LAST MILE of a real intercom. CoreVideo is building the OBS
side; ZComms aligns its channel model where it overlaps rather than
diverging. The target shapes:

- **Party-line (PL) channels with multiple members** -- named group lines,
  not just per-person privates.
- **Extern feeds latched into a channel** -- BUILT 2026-09-01 (v0.1.9, see
  its section above), including decision B's director barge, refined to
  signal-gated ducking.
- **Per-person private channels become OPT-IN, not automatic (decision A)**
  -- frees channel budget (16 hard cap) for PLs. Today's auto-assign-
  everyone-a-channel default will need a policy flag when PLs land; the
  silent bring-up (`--announce` off) is the first step in that direction.

Two SDK unknowns NEITHER project has probed -- resolve before building on
either assumption:

1. **Can one user be a member of two channels simultaneously?** Needed for
   PL + private overlap. Probe: invite the same uid into two channels,
   watch both join callbacks, key each and verify delivery.
2. **What does the invitee's stock Zoom client DISPLAY on channel invite /
   membership?** Audit from the receiving side -- if Zoom itself shows a
   banner or toast, that bounds how quiet bring-up can ever be, no matter
   what we do about chat.

### Signed-in joins: the CoreVideo auth pattern (2026-08-29)

Owner rule: **no anonymous joins** -- ZComms follows CoreVideo's auth shape.
`src/app/zoom_oauth.{h,cpp}` drives the CoreVideo OAuth broker
(`corevideo.iamfatness.us`, the CF Worker in the CoreVideo repo's
`site-worker.js`): browser -> `/oauth/start?state&return_uri` -> Zoom consent
-> broker -> **loopback callback** `http://127.0.0.1:7350/oauth/callback`
(served by ControlServer; RFC 8252 -- no protocol registration, unlike the
OBS plugin's `corevideo://`+helper-exe shape) -> `/oauth/redeem` ->
access/refresh tokens (DPAPI at rest, `%APPDATA%\ZComms\zoom-tokens.bin`).
Joins then use `/oauth/sdk-jwt` for `AuthenticateWithJwt` + the Zoom API ZAK
(`/v2/users/me/token?type=zak`) on `JoinParam.userZAK`. The broker's
return-uri allowlist gained the loopback form in CoreVideo PR #233 (deployed;
additive). Refresh tokens rotate and revoke -- `invalid_grant` clears the
store and re-asks, never retries. Panel: `signin` phase = the join card as a
SIGN IN card; verbs `signin`/`signout`. `--anon` keeps the old public-app-key
guest join for scripted same-account runs (headless without a session errors
loudly -- sign-in needs the panel's callback server).

### The app identity's join boundary (2026-08-29, live-diagnosed)

**SCOPE (owner correction 2026-08-30): this boundary applies ONLY to the
`--anon` public-app-key guest path.** Signed-in ZAK joins have no such
restriction -- cross-account meetings join and operate fine (live-proven
extensively in 96553474365). Do not describe this as a product limitation
anywhere operator-facing.

**Under the PKCE public-app-key identity, ZComms can only guest-join meetings
hosted by the Zoom account that authorized the app.** A cross-account meeting
fails with `MEETING_FAIL_APP_CAN_NOT_ANONYMOUS_JOIN_MEETING` (504) -- decoded
into operator language now. This is an auth-tier property, not a bug; it
gates who can use ZComms against whose meetings until the app has its own
Marketplace identity (§3.7) with guest join approved. Test meetings must be
started from the authorizing account.

Related traps fixed the same session (`zoom_client.cpp`):

- **FAILED's code gets clobbered by the ENDED that follows it** (ENDED
  carries result 0). Latch the FAILED code; report it from the ENDED branch.
- **`IMeetingConfigurationEvent` must be implemented.** A passcode-protected
  meeting joined by bare ID asks for the passcode via
  onInputMeetingPasswordAndScreenNameNotification; with no listener the join
  dies opaquely. The panel's join card doubles as the passcode prompt
  (`/act "passcode <v>"`, wrong-passcode retry included); the name+email
  prompt (onJoinMeetingNeedUserInfo) is answered inline.
- `Join()` takes an `on_tick`: the panel mirrors WAITING_FOR_HOST /
  IN_WAITING_ROOM / passcode states while Join blocks.

### The app outlives its meetings (2026-08-29)

`Run()` is a session cycle: join card → meeting session (a lambda) → back to
the join card on any failure or when the meeting ends; only QUIT / a scripted
`--run-seconds` exits. Failures `log_op` into the panel's ops ticker instead
of exiting — the live bug that forced this: InitSDK error 14 (OBS's
ZoomObsEngine held the SDK) exited the process, which from the operator's
chair looked like "pasted a link and it froze". `SdkConflictHint()` names the
conflicting process by scanning for known SDK hosts. Per-meeting state
(`intent`, `auto_assigned`, `warned_no_talkback`, housekeeping timer) is
session-scoped, never static — user ids are meeting-scoped and recycled.

### Things that cost real time here, worth not rediscovering

- **The SDK refuses to initialise if another process holds one.** `InitSDK`
  returned `SDKERR_OTHER_SDK_INSTANCE_RUNNING` (14) purely because an
  unrelated app's Zoom engine was running. Kill other SDK hosts first. This
  also points at plan §3.2: the singleton may be wider than per-process, which
  would change Phase 2's worker model. **Spike C should test it directly.**
- **`sdk.dll` crashes the process on exit.** Returning from `main` reaches its
  `DLL_PROCESS_DETACH`, which throws under the loader lock and fastfails
  (`0xC0000409`). It fires even if `InitSDK` was never called. See `HardExit()`
  in `spikes/a-tx-latency/src/main.cpp`.
- **Zoom SDK headers require `windows.h` first** — they use `HWND`/`RECT`/
  `UINT64` bare.
- **`setvbuf(_IOLBF)` is a no-op on Win32.** Use `_IONBF`, or a long run's
  progress output stays invisible until it exits.
- **A waiting room blocks a guest SDK client indefinitely.** The harness joins
  as `SDK_UT_WITHOUT_LOGIN` and lands in the waiting room; someone has to
  click admit. Turn the waiting room off before an unattended run, and watch
  the 40-minute limit on basic accounts — it ends the meeting underneath you.
- **A verification grep scoped to `src/` misses real consumers twice now.**
  `spikes/a-tx-latency` builds on the Windows CI job and links `zcomms_zoom`,
  so a consumer of a changed Zoom interface living there breaks the Windows
  build exactly like one in `src/` would. This cost two red Windows runs
  (Task 1 and Task 4 of the P1-A client-seam work) before it was called out.
  Any "does anything else call this" check in this repo must grep `src/`,
  `spikes/` **and** `tests/` — never just `src/`.

## What this project is not

ZComms is a **standalone product with no dependencies on any other codebase**.
It links the Zoom Meeting SDK directly and owns its whole stack: SDK
integration, audio engine, UI, sign-in, packaging.

In particular there is **no helper process and no IPC layer**. The
two-process designs common in this space exist because the media consumer is a
plugin inside somebody else's application; ZComms has no host, so it does not
pay that cost. Do not introduce pipes, shared memory or a wire protocol on the
assumption that this is how Zoom media apps are built — see plan §3.1.

Multi-channel needs no workers either: talkback channels live inside one
meeting, so **one SDK client carries all 16** (plan §3.2, post-Spike-A).
Worker-per-meeting exists only as a deferred idea for an operator running two
clients' meetings at once — and the SDK's machine-wide exclusivity may forbid
even that (Spike C).

## Design constraints that are load-bearing

- **Feeding raw PCM into Zoom bypasses its echo cancellation** (plan §2), so
  ZComms carries its own: speexdsp MDF in `src/audio/aec`, first stage on
  every capture frame, referenced against the engine's own monitor output
  (post-fader). Unit-proven: **40.6 dB ERLE** on a synthetic 40 ms / −6 dB
  acoustic path, 0.4 dB near-end impact, exact bypass. On by default;
  `--no-aec` / panel "ECHO CANCEL" toggle. Live-room verification with real
  speakers still worth one session; headsets remain best practice.
- **`send()` is legal only between `onMicStartSend` and `onMicStopSend`.** Hold
  the sender pointer from `onMicInitialize` until `onMicUninitialized` and gate
  every call on the window. Plan §6.1.
- **The TX thread runs on a fixed 20 ms clock, not on events.** Zoom wants a
  steady stream, and a paced puller needs no wakeup protocol at all — which
  removes a whole class of consumed-wakeup bugs before it can exist. Underrun
  is a countable condition: send silence, increment a counter. Plan §6.1.
- **PTT edges ramp, they do not gate.** Zoom's one-way callback can carry true
  zero-valued PCM for hundreds of ms and jumping back to full amplitude is
  audible as a click; a PTT release is deliberately that same transition. Plan
  §5.
- **Timestamps derive from sample counts, never from callback arrival.** Reset
  only on re-subscribe, new session, or rate change. Plan §5.
- **Never run media callbacks inline on the thread handling control messages.**
  Under load that starves audio behind control traffic. Plan §5.
- **Zoom user ids are meeting-scoped and recycled.** Store participants by a
  stable identity, never by user id. Plan §5.
- **Every OS object carries the `ZComms` prefix**, and no binary here is ever
  named so another product's process cleanup could mistake it for its own.
  Plan §3.3.

## Known gates

- The Meeting SDK is not redistributable in a public repo:
  `third_party/zoom-sdk/` is gitignored and fetched at build time from a
  private release asset on this repository. The first CI run fails without it.
- ZComms needs its own Zoom Marketplace app identity, baked in at build time,
  with a broker endpoint so end users never enter app credentials. That is a
  review cycle with lead time — it gates shipping, not building.
- `third_party/miniaudio/miniaudio.h` (0.11.21) and speexdsp's
  `filterbank.c` carry **local patches** (2026-12-17): operand widening casts
  so 32-bit multiplies feeding 64-bit/size_t/double sinks are done wide,
  closing CodeQL `cpp/integer-multiplication-cast-to-long`. CodeQL default
  setup scans vendored code. Re-apply (or re-check the alerts) when bumping
  either library.

## Style

Comments state the constraint the code cannot show. When a change is motivated
by a real failure, say what happened, with numbers. Tests pin invariants, not
implementations.
