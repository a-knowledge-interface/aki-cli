<!--
  SOURCE OF TRUTH: this file lives at public/CHANGELOG.md in the aki-cli source
  repo and is pushed here by the release workflow. Edit it there, never here: an
  edit made here is overwritten by the next release.

  This is the USER-FACING changelog, describing the released binary. The source
  repo keeps its own CHANGELOG.md with the engineering detail behind each change.
-->

# Changelog

All notable changes to the released `aki` binary are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions
before 0.8.22 were internal; the history starts where the public releases do.

## [Unreleased]

## [0.9.24] — 2026-12-03

### Added

- **`aki` on its own opens your terminal session.** Run `aki` from a plain shell and it attaches
  to the running `aki` zellij session, or starts one with a single `SHELL` tab in your project
  and attaches. Inside the session it switches you to `SHELL`. It never reopens a session that
  zellij saved after it ended, and it does not attach to a session an earlier aki opened: it
  prints the command for that instead.

### Changed

- **Quitting zellij leaves nothing behind.** aki's session no longer keeps a saved copy or
  session metadata, so a quit or crashed session cannot be revived later with old agent
  commands in it, and it no longer blocks `aki go` or switching agents. This applies to
  sessions started after the upgrade.
- **New sessions put the `SHELL` tab first.** `aki go` still lands on its task's tab.
- **A clearer message when a terminal tab blocks a switch.** It names the tab and the machine,
  and says how to clear it: close the tab, or delete zellij's saved copy. It no longer
  suggests `aki stop`, which did not help.
- **aki's self-update waits for a message still being delivered** (for up to ten minutes), so
  an update no longer leaves that message's turn unresolved.

### Fixed

- **The web stops showing "working" after an agent dies mid-turn.**

### Upgrading

A session an earlier aki opened keeps saving itself until it ends. Until then, `aki` prints
the command to enter it instead of attaching. If a switch in the web is blocked by a saved
copy of an ended session, run `~/.aki/bin/zellij delete-session aki` (or
`zellij delete-session aki`) once on that machine.

## [0.9.23] — 2026-11-26

### Added

- **macOS: continue a task with another agent.** `aki switch <task> --to <agent>`,
  `aki switch -a <agent> --to <agent>` and the agent picker in the web now work on a Mac, for
  a task or standing agent that is at rest. Off by default on every system: set
  `[switch] enabled = true` in `~/.aki/config.toml`.
- **`aki doctor --preflight` on macOS** checks the background service instead of skipping it.
- **`aki status` says what the background service is waiting for.** After an upgrade the
  service keeps running the old version until nothing is running on it. `aki status` and
  `aki doctor <task>` now show that, and what it waits for. They also show when the service
  holds new starts back because sessions from before a restart are still ending.
- **`aki doctor --preflight` checks the folders aki keeps its state under.** A new check,
  `publication_context`, fails and names the folder when the path from `/` to
  `~/.local/state` is unsafe (see "Upgrading on macOS").

### Changed

- **aki runs its terminal session under its own zellij 0.42.2.** If the zellij you have is
  another version (Homebrew ships a newer one), the first `aki go` downloads 0.42.2 to
  `~/.aki/bin/zellij`, checked against a pinned checksum, and leaves yours alone. Your own
  zellij does not list aki's session; return to it with `~/.aki/bin/zellij attach aki`. On
  Linux this fixes `aki go` being refused when the installed zellij was not 0.42.2.
- **macOS: `aki` and `aki go` from outside the session.** A bare `aki` outside the `aki`
  session, and `aki go <task>` outside it while it is running, now refuse and print the command
  that returns to the session, as on Linux. Run `aki go <task>` inside the session to open or
  focus a tab.
- **macOS: timers in agent sessions are exact.** The background service now runs as an
  interactive process. It takes effect the next time the service is loaded (log out and in, or
  restart the Mac).

### Fixed

- **macOS: `aki go` starts the agent again.** Since 0.9.16 the task's tab opened with no agent
  on a Mac.
- **macOS: sessions no longer outlive the background service.** After the service crashed,
  restarted or was unloaded, web sessions kept running with nothing driving them. Every
  session (Claude, Codex, Pi) now ends by itself within seconds, together with the tools it
  had started, and the service ends anything left over when it starts again, before it starts
  anything new.
- **A Codex session ends when the background service stops.** Since 0.9.16 a Codex session
  did not notice that the service had closed its connection, and kept running. On Linux
  this showed only for a service run outside systemd.
- **The installer checks the zellij it downloads.** `install.sh` installs zellij 0.42.2 only
  when it matches aki's pinned checksum. Otherwise it installs none, and the first `aki go`
  downloads a checked copy.
- **macOS: `aki login` no longer restarts the background service while web sessions run.**
- **Apple Silicon under Rosetta:** the installer takes the arm64 build.

### Upgrading on macOS

Before the first `aki go` after upgrading, close the `aki` zellij session an earlier aki
opened: `zellij kill-session aki`. aki refuses to open a terminal while that session runs, and
a task that had a tab in it cannot be switched until it is gone.

aki now keeps coordination state under `~/.local/state/aki` on a Mac, as on Linux, and
checks that nobody else can write on the way there. The background service does not start
if a folder from `/` to your home folder, `~/.local` or `~/.local/state` is owned by another
user, is writable by group or others, has an access-control entry that lets someone else
write, or is a symbolic link. A stock Mac passes. If the web shows your Mac offline after
the upgrade, run `aki doctor --preflight incident`: the line `publication_context` names the
folder. `aki status` says the same.

## [0.9.22] — 2026-11-23

### Added

- **Take back one queued message.** A message sent from the web while the agent is working
  waits for the turn to end. It can now be removed on its own, from the chat or from the
  task's queue; before, the only choice was to discard everything that was waiting.
- **Each agent program's own models, when creating an agent or a task in the web.** The
  model list now comes from the program chosen (Claude, Pi or Codex) on the machine that
  will run it. It used to show a fixed Claude list whichever one you picked.
- **A task created in the web starts with the model and level chosen there.** New task now
  has the same model and autonomy choices as New agent. A level above Manual applies only
  when the task starts on a machine of your own.

## [0.9.21] — 2026-11-22

### Added

- **`aki switch -a <agent> --to <harness>`** switches a standing agent's harness from the
  terminal, on the machine it runs on. The web has offered it on the agent's page; the
  command could only name tasks.

### Changed

- **`aki agent cancel <name> <seq>` cancels a job that has already started**, not only a
  waiting one. Its machine is told to stop the turn.
- **`aki stop -a` ends the job the agent was working on.** It used to stop the session and
  leave the job marked running. Jobs still queued start the agent again: an agent is
  self-starting, and `aki close -a` is what holds a queue.

### Fixed

- **A stopped agent could keep showing as running, and run an old job again.** A job whose
  result was never recorded stayed "running" for good, blocked the queue behind it, and was
  started again at the next daemon restart. A started job can now be cancelled, a cancelled
  job is never brought back, and the daemon lets go of one cancelled while it held it.
- **No two-minute hold after a restart.** After every restart or upgrade the daemon reported
  every run it had ever recorded to aki's backend again, and until that finished each task
  on the machine read as busy and refused a message. It now reports only the runs the
  backend has not answered for. The first restart after upgrading still does it once.
- **A message sent while aki is restarting is kept, not refused.** It is queued like one sent
  during a turn and delivered when the restart has settled.

## [0.9.20] — 2026-11-22

There are no 0.9.16 to 0.9.19 releases. Their tags failed the release checks: tests that
depended on the build machine, and then the first runs of this code on macOS. 0.9.20 is
the same feature set with those repaired and the fixes listed below.

Feature release. The headline, switching a task's agent in place, ships **off by default**
and Linux-only; everything else in it applies to every machine that runs `aki serve`.

### Added

- **Switch a task's agent in place.** `aki switch <task> --to claude|codex|pi [--model M]
  [--yes]`, or the agent picker in the web: the same task and chat continue with another
  agent, in a fresh conversation that starts from a brief of the earlier one. `--continue`
  hands your latest request to the new agent; the web offers the same as **Continue**.
  A standing agent switches the same way. Only a resting conversation switches; the history
  of every earlier segment is kept and shown with markers in the terminal, the web and
  snapshots. Turn it on with `[switch] enabled = true` in `~/.aki/config.toml` (read at
  the point of use, no restart). On anything but Linux the gate stays off. Two further
  modes, `pane_supervisor` and `terminal_in_place`, stay off until qualified.
- **Usage limits are reported.** When an agent runs out of quota the daemon says so, per
  profile and per provider for Pi, and says why the turn failed instead of going quiet.
- **`aki doctor --switches`** lists retained switch state on this machine, read-only.
  **`aki doctor --preflight strict|incident`** runs the release or incident checks.
  For a switched conversation whose files went missing or diverged: `aki doctor <task>
  --reap | --accept-link | --keep link|native | --confirm-empty`, each explained before it
  acts, each confirmable with `-y`.

### Changed

- **Every input is accounted for exactly.** The daemon registers each agent process before
  it starts (the writer registry), admits every write and spawn through one gate, and a
  run advances only on a status that names it. A message is delivered once or reported as
  not sent; it is never guessed. `stop`, `close`, `done` and the other lifecycle commands
  wait out an open switch.
- **Old queued web messages are set aside, not delivered blind.** Messages queued before
  0.9.15 carry no conversation identity. A new daemon keeps them, byte for byte, as **Not
  sent** instead of delivering them to a conversation that may have changed; `aki doctor`
  explains them.
- Switch refusals and retry outcomes are shown as actionable status in the terminal and the
  web, and recovery reports an uncertain exit truthfully instead of claiming success.
- `aki _stream`, a developer harness, is refused for every task aki manages.

### Fixed

- **A lock nobody held could briefly read as busy.** aki released its terminal-publication
  and capture file locks by closing the file. While another thread of the daemon was
  starting a process, the closed lock could still look held for a moment, and an
  immediate retry was refused as busy. The locks are now released explicitly.
- macOS: clearing an agent's context files no longer plans the same file twice on a disk
  that ignores letter case.
- Pi: the gate extension no longer treats a hook as passed when its helper exits before
  reading the request.
- **An agent's job could stay "running" forever after a daemon restart.** A job phase
  recovered from its journal after a restart or a respawned sidecar was reported complete
  but refused when recorded, so the job never finished, the agent read as working, and the
  daemon's idle self-upgrade never fired. A recorded phase is now closed by its terminal
  receipt, whichever attachment delivered it.
- Pi: an asynchronous hook failure no longer crashes the session.
- Claude: a retried turn stays busy until its result arrives, so a queued message cannot
  slip in between.
- A resumed transcript that was truncated or rewritten is detected rather than trusted.
- The daemon sweeps orphan sidecars before falling back to a plain start.

### Upgrade notes

- The daemon switches to the new binary by itself once idle, as since 0.9.2.
- Switching needs the 2026-11-22 backend (migrations 0067–0071). Older daemons keep working
  against it.

## [0.9.15] — 2026-11-09

Security release. Upgrade every machine that runs `aki serve`.

### Security

- **The local daemon checks every request.** Every request to `127.0.0.1:8899` now
  needs the local control token and a `127.0.0.1` or `localhost` host name, reads
  included. Other local programs and web pages can no longer read transcripts or
  task state from it. A bare `GET /health` still answers with the version only.
- **Only the machine's owner runs tools unattended.** Work started from the web by
  someone else runs at no more than `defaults.others_max_autonomy` in
  `~/.aki/config.toml` (default `manual`), so every tool call waits for approval.
  Approvals, answers and task starts are always attributed to the person who sent them.
- **A local switch for remote control.** Set `[remote] control` in
  `~/.aki/config.toml` to `full` (the default), `read-only` (the web can watch but
  not act) or `off` (nothing is served over the tunnel). If the config file can't be
  read, remote control turns off.
- **The tunnel reaches only the routes the web needs.** Requests outside a fixed route
  list are refused, and nothing is served before the backend confirms who owns the machine.
- **The prompt hook adds only reviewed knowledge** to an agent's context.

### Removed

- The daemon's `POST /gendoc` endpoint, which could run an agent over any project.

### Fixed

- **Capture stops retrying sessions the backend refuses for good.** They are kept in
  `~/.aki/spool/quarantine/` instead of being retried forever.

## [0.9.14] — 2026-11-07

Includes the changes prepared for 0.9.13, whose public packages were unavailable
when this release was prepared. 0.9.14 includes the release infrastructure repair.

### Added

- **Task model and reasoning preferences.** Set `--model` and `--reasoning-effort`
  when creating a task, or override them for a launch with `aki start` or `aki web`.
  The first launch validates the selection, and later launches preserve it.

### Fixed

- **Task startup survives refresh and repeated clicks.** The browser keeps showing
  Starting while repositories and the agent are prepared. A second click or another
  tab joins the same start, preventing duplicate setup and worktree collisions.
- **Failed setup can resume without discarding your work.** Retry preserves existing
  worktrees and edited files. A lost connection keeps the current start reserved;
  confirmed failures offer Retry start. Interrupted custom setup commands require
  inspection instead of being run again automatically.
- **Chat waits for the agent to accept input.** A session appearing early no longer
  makes setup look finished. Startup errors also fit within phone screens.
- **Saving task settings and starting cannot prepare the same task on two machines.**
  A settings Save assigns the task's machine before setup. Retries after a lost reply
  stay on that machine, and an accepted start keeps its original result after registration.
- **Chat history survives changes in native transcript formats.** Internal prompt
  copies no longer appear as duplicate messages. Repairs preserve saved messages
  and their placement; an incomplete or malformed transcript cannot silently
  replace acknowledged history with a shorter conversation.
- **Text can still be delivered when history sync is degraded.** Eligible messages
  keep a durable delivery record, and retries retain their identity. Uncertain
  delivery stays visible for inspection instead of being sent twice.
- **Interrupted agent jobs retain their results and delivery state.** A restart or
  lost server reply cannot turn an unverified handoff into successful completion.
  Working and review phases are not automatically replayed when their outcome is
  uncertain.
- **A completed result and its delivery are shown separately.** A requester notice
  that is still queued remains awaiting delivery. A lost acknowledgement is retried
  without sending the same notice again.
- **Provider-assigned session IDs no longer prevent delivery acknowledgements or
  job recovery.** Replies keep their original delivery proof across recovery.

### Upgrading

- A running daemon switches to the installed version once idle. Confirm the running
  version on the Machines page after updating.
- Operators running their own server must deploy the matching backend and database
  migrations before updating clients. Job claims require the new outcome protocol;
  durable browser startup also needs the startup migration and a compatible running
  daemon. An unsupported or disconnected machine shows an update/reconnect instruction.
- Existing uncertain jobs or old pending receipts may need explicit inspection.
  Keep those records; do not clear them to force a retry.

## [0.9.12] — 2026-10-29

### Added

- **Knowledge maps.** A new `aki-map` skill draws a mind map of what the project knows
  about a topic, a task or the whole project, with every node linking to the doc or task it
  came from. Ask an agent for "a map of X" or "what do we know about X". `aki show -t` now
  prints the task's id, which those links use.
- **Diagrams in chat and docs.** Agents are told that ```mindmap and ```mermaid blocks
  render as diagrams in the web app (the web app side shipped before this release).

### Fixed

- **Reasoning levels stay available when you pick the model that is already running.**
  Choosing `opus` while `default` resolved to the same model was treated as a pending
  switch, and the web app showed "No reasoning choices are currently advertised for this
  model" for the whole turn. The pick applies at once and the levels stay.
- **Messages held for a withdrawn model switch are released** when the turn ends, instead
  of waiting for the next switch.
- **Live status signals show in a live chat.** "Claude needs your permission", compaction
  and "subagent finished" now appear while the stream is live; before, they appeared only
  while the web app was polling.
- **A web start that cannot launch says so.** "Starting…" used to spin forever when the
  machine could not launch `aki web`, or when it crashed before reporting. Both now end
  with the reason shown on the task.
- **Retries and stops are explained.** While a turn is being retried the chat says
  "retrying (2/3) in 4s…"; after a Stop that discarded queued messages, it says so and
  removes them.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.12 by itself once it is idle. A
  session already running picks the model fixes up the next time it starts.

## [0.9.11] — 2026-10-20

### Fixed

- **A task working on its own no longer shows as idle.** When Claude picks a conversation
  back up by itself, because a background job it started has finished, the task list now
  shows it as working instead of idle.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.11 by itself once it is idle. A
  session already running picks the fix up the next time it starts.

## [0.9.10] — 2026-10-17

### Fixed

- **A message that cannot be delivered now says why.** Instead of "the session did not
  accept it", the web app shows the reason: the session is still starting, the task is
  open in a terminal, and so on. A message sent while a task is being opened waits a few
  seconds for its session rather than failing.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.10 by itself once it is idle.

## [0.9.9] — 2026-10-16

### Fixed

- **Messages sent while the agent is working are no longer refused.** Since 0.9.6, a
  message sent from the web app during a running turn could fail ("the session did not
  accept it") or wait behind a "Check saved message delivery" button. It now waits for
  the turn to finish and goes out by itself, in order. Nothing to press.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.9 by itself once it is idle.

## [0.9.8] — 2026-10-16

### Changed

- **Chat history syncs only what is new.** The machine used to send the whole
  conversation to the server after every message, which got slow for long
  conversations and stopped working past about 10 MB. Now it sends just the new
  messages, so long conversations keep their images and synced history.
  - After the upgrade, each long conversation is synced once from the start.
    For a few seconds its chat shows the plain history.
  - A single message over 1 MB, such as a huge tool output, is shortened in the
    synced history instead of blocking it.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.8 by itself once it is idle.

## [0.9.7] — 2026-10-16

### Fixed

- **Long conversations accept messages again.** With 0.9.6, a conversation with a
  long history could stop accepting messages from the web app with "conversation
  exceeds one native sync batch". Text messages and agent jobs now always go
  through.
  - Images and AI doc edits stay unavailable in such a conversation, and the web
    app says why.
  - Its chat shows the full history instead of a copy that stopped updating.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.7 by itself once it is idle.

## [0.9.6] — 2026-10-16

### Added

- **Images in chat.** Attach PNG, JPEG or WebP images in the web chat: pick, paste or drop
  them, up to four per message. They reach the agent when its model accepts images (Claude,
  Codex and Pi).
  - Images the agent produces show in the same conversation, with a viewer and download.
  - The conversation and its images stay readable after a reload, even while the machine is
    offline.
  - Images are private: only people who can see the task can open them.
- **`aki upload`** publishes a file an agent generated or edited:
  - `-t <task>` into a task's chat, or `-a <agent>` into an agent's;
  - `-d <doc>` for a doc, which prints the Markdown to insert;
  - `-d <doc> --chat` into the doc's AI conversation.
- **Images in docs.** Insert images into a doc from its editor. They stay with the doc across
  its versions.

### Changed

- **AI doc edits are durable.** An edit's result is saved once, survives a daemon restart,
  and a lost save is retried rather than re-running the edit.
  - This needs 0.9.6 on the machine that holds the doc's AI session.
  - The web app says so, instead of waiting, when that machine runs an older aki. Editing a
    doc by hand works either way.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.6 by itself once it is idle.
- **Each machine that holds doc AI sessions needs 0.9.6** before AI edits of those docs work
  again.

## [0.9.5] — 2026-10-06

0.9.4 was tagged but never published: a check failed on macOS before release. 0.9.5 is the
first release with everything below.

### Changed

- **Work reaches your machine as it happens.** The aki service now tells a connected machine
  when there is something for it, so the machine no longer has to keep asking:
  - a new job for an agent on it starts within about a second;
  - a result an agent finished for one of its sessions arrives within about a second;
  - a task removed on the web is removed from the machine within about a second, where it
    used to take up to a minute.

  While connected, the machine's background checks run much less often: about 14 requests
  a minute when idle, against 32 before. Against an older aki service, everything runs at
  the old pace.
- **Codex agents in Auto mode can do what Claude agents do inside the project:**
  - use the network;
  - read and write the whole project folder;
  - commit in their task's worktrees;
  - run any `aki` command, `aki create -t` included.

  Outside the project and aki's own folder (`~/.aki`), files stay read-only. Zevs is
  unchanged and still runs Codex with no limits.

### Fixed

- **Codex agents in Auto mode could not use aki.** Every `aki` command they ran failed with
  "Dns Failed … Temporary failure in name resolution", and a commit in a task's worktree
  failed with "Read-only file system".
- **A machine whose connection to the service died silently** looked connected to itself
  while the web could not reach it. It now notices within 45 s and reconnects. After a
  connection that was healthy, it reconnects within seconds rather than after its longest
  wait.
- **The web chat finds the right way to send a message** to a Claude or Codex session
  without asking first, so each message makes one request fewer.

### Upgrading

- **Nothing to do.** A running daemon switches to 0.9.4 by itself once it is idle (from
  0.9.2 on).
- **A Codex session that is already running keeps its old limits** until it is started
  again.
- **Tools that keep caches in your home folder may fail inside a Codex agent in Auto
  mode**, for example npm in `~/.npm` or cargo in `~/.cargo`, because the home folder outside
  the project stays read-only. Run such an agent in Zevs.

## [0.9.3] — 2026-10-05

0.9.2 was tagged but never published: the release could not be pushed to this repository.
0.9.3 is the first release with everything below.

### Security

These are fixed in the aki service, so they apply whichever aki version you run.

- **A session could be addressed through someone else's copy of its id.** Anyone who knew a
  session id and a machine's id could plant a task of their own carrying that session id.
  They could then send messages into that session on its owner's machine, or read its live
  events and history. Sessions are now resolved on the machine they are addressed to, for
  the caller, and capturing a session id that belongs to a project you are not a member of
  is refused. A copy captured while you were still a member stops working once you are
  not.
- **Any member's machine could report on another machine's agent job.** That covered a
  viewer's machine too: it could finish a running job with text of its choosing, which was
  then delivered to whoever asked, or put the job back in the queue. Only the agent's own
  machine can now.
- **Viewers can no longer create agents.** A viewer of the asking project can no longer
  read the job, and turning on reply-back needs current access to the asking session.

### Added

- **Upgrades take effect by themselves.** The background daemon notices when its binary
  has been replaced, checks the new one runs, and switches to it in place as soon as
  nothing is running on it: no turn in flight, no question or approval waiting on you, no
  agent job, nothing said for a minute. Nothing is cut off. A web session that was resting
  restarts on your next message. `AKI_NO_SELF_UPGRADE=1` turns this off.
- **The installer moves the daemon to the new version.** If no daemon is running, it starts
  one. A 0.9.3 or later daemon is left to switch by itself. An older one is restarted right
  away when no web session is running; otherwise the installer prints the one command to
  run later. A machine that is not signed in is left alone. `AKI_NO_DAEMON=1` skips this
  step.
- **Install from aki.am.** `curl -fsSL https://aki.am/install.sh | bash` runs the same
  installer as before, served from aki.am. The GitHub URL keeps working.

### Fixed

- Typing into a stopped Claude Code or Codex task from the web reopens it again. Since 0.9.1
  the message was kept as "not sent". A stopped Pi task still has to be started first.
- The first web message to a new agent starts it. It used to be kept as "not sent".
- A personal agent's status (working, waiting on you) now reaches the web.
- While the daemon waits to switch to a new version behind a long request, other messages
  are no longer turned away for minutes.
- A chat open on the web no longer stops updating when its machine reconnects, which a
  self-upgrade does.
- Every task's instructions told the agent to "pass `-p <project>`". On its own,
  `aki -p` creates a task, so the instructions now say `AKI_PROJECT=<project>`.
- The empty task list hinted at `aki ls --all`, which fails. It now says `aki ls -t --all`.
- Replies from an agent are described as they work. They reach a session while aki is
  driving it, or the next time it does within seven days. A session open only in a terminal
  does not get them in the meantime.

## [0.9.1] — 2026-10-04

0.9.0 was tagged but never published: its macOS build failed its own tests. 0.9.1 is the
first release with everything below.

aki now drives three coding agents (Claude Code, Pi and Codex) and lets agents work for you
across projects: personal agents that you can use from any project you own, a choice of the
machine each agent runs on, and answers that come back to whoever asked.

### Upgrading

- **Restart the daemon once after installing.** The installer replaces the binary, but a
  running daemon keeps its old code until it restarts:
  `systemctl --user restart aki-daemon.service` on Linux,
  `launchctl kickstart -k gui/$(id -u)/com.aki.daemon` on macOS. Personal agents in
  particular only become available on a machine after its daemon has restarted on 0.9.1.
- **Tasks made before this version ask once before their first start.** aki now owns the
  instructions file it writes into a task (`CLAUDE.md`, or `AGENTS.md` for Codex) and never
  overwrites one it cannot prove it wrote, because you may have edited it. Files from 0.8.x
  have no such record, so `aki start`, `aki go` and the web refuse with "refusing to replace
  foreign or edited instructions". Look at the file, then run
  `aki doctor <task> --repair-context`: it keeps a backup next to it and writes a fresh one.
- **A `[[agent_profiles]]` entry for Codex or Pi needs a `kind`.** An entry without one is a
  Claude profile, so `name = "codex"` with no `kind` ran the `codex` binary with Claude's
  arguments. Add `kind = "codex"` (or `"pi"`), or delete the entry: `--profile codex` and
  `--profile pi` work without any configuration now.
- **New terminal tasks are named without their number.** Their branch and folder are
  `aki/<task>` and `.aki/worktrees/<task>`, not `aki/<n>-<task>`. Existing tasks keep their
  paths. Scripts that built a branch name from the number need updating.
- **A 0.8.31 CLI keeps working** against the service. Personal agents need 0.9.1 on the
  machine that runs them and on any machine that gives them work.

### Added

- **Pi and Codex, next to Claude Code.** Choose the agent a project uses with
  `aki init --agent <claude|pi|codex>`, or per task and per agent with `--profile`, or in the
  web's harness picker. Without a choice a new task or agent uses the project's default, then
  the machine's. The choice is fixed when the task or agent is created.
  - **Pi** runs in the terminal and from the web. aki's gate extension gives it Manual
    approvals, question cards and a write boundary for its file-writing tools. A prompt sent
    from the web is tracked by id, so a retry or reload never sends it twice.
  - **Codex** runs from the web (`aki web`, `aki start --headless`) through
    `codex app-server`, with streamed answers and reasoning, interrupt and questions. It
    cannot hold a tool for approval, so it runs at Auto (sandboxed to the task's worktrees) or
    Full, never Manual, and new Codex tasks and agents start at Auto.
  - **`aki init` lists the agents installed on the machine** with their versions and whether
    they are signed in, uses the only ready one as the project default, and asks when there
    are several.
  - **The web shows each machine's agents** and whether each is installed and signed in, and
    a task whose agent is not installed is refused at launch with the reason.
- **Models and reasoning effort from the machine.** The web's model picker lists what the
  machine's Claude Code, Pi or Codex actually offers, including 1M-context Claude models, and
  a reasoning-effort control offers the levels that model supports. Opus 5 and Opus 4.8 appear
  under previous models when your Claude account accepts them. `aki go` carries the model and
  effort chosen on the web into the terminal.
- **Personal agents.** `aki create -a <name> --mine` makes an agent that lives in your own
  `me` space instead of a project. You can give it work from any project you own, and nobody
  else can use it. `aki ls -a --mine` lists them, `me/<name>` addresses one, and the web lists
  them under **My agents**. Each machine sets up its `me` space (`~/.aki/me`) when its daemon
  starts. `me` is reserved as a project name.
- **Choose the machine an agent runs on.** `aki create -a <name> --machine <name|id>`, or
  **Runs on** in the web. From the terminal the default is the machine you are on. An agent is
  only ever placed on one of your own machines, and it stays there: `aki start -a` on any
  other machine refuses and says where it runs. `aki ls -a` and `aki show -a` name the
  machine.
- **Answers come back to whoever asked.** `aki send <agent> "..."` from inside an aki task or
  agent session writes the agent's answer back into that session when the job finishes,
  including when the agent runs on another of your machines. `--wait` still prints it instead.
  `aki send` finds the agent itself: the current project's first, then your personal agents;
  `project/name` and `me/name` say exactly which. A project agent takes work only from its own
  project's sessions; a personal agent only from its owner's.
- **`aki doctor <task>`** explains what aki believes about a task's session: which agent runs
  it, whether that agent is installed and signed in, where its transcript is, what is driving
  it, and whether its instructions file is aki's. It exits with code 2 when it finds a problem.
  `--repair-context` backs up and regenerates the instructions file.
- **`aki adopt <session-id> -t <task>`** attaches a Claude Code, Pi or Codex session you ran
  outside aki to a task and captures its transcript, so it becomes searchable project
  knowledge.
- **`aki link-chatgpt`** gives Pi the ChatGPT sign-in that Codex already has on this machine,
  so Pi can use a ChatGPT Plus or Pro subscription without its own login. It never replaces a
  login Pi already has unless you pass `--force`.
- **Projects and tasks without repos.** `aki init --no-repos` makes a project from a folder
  with no git repos, and `aki create -t --no-repos` a task that works directly in the project
  folder, with no worktrees and nothing to merge. Without the flag an empty folder is still
  refused, and a terminal now asks instead.
- **Unstick a session from the web.** Stop ends the current turn and Skip drops a question or
  approval that is stuck, without killing the session. A permission reply that never reached
  Claude Code is reported instead of hanging.
- **aki's skills reach every session.** The skills that teach an agent to search project
  knowledge and save what it learns are built into the binary and given to every session aki
  starts, on any of the three agents. The installer's copy in `~/.claude/skills` is now only
  for Claude Code sessions you start yourself.
- **Summaries, distilled learnings and web doc generation follow the project's agent**, on
  Claude Code or Pi.

### Changed

- **Task numbers come from your account.** One sequence per project, shared by the terminal
  and the web, handed out in creation order. A task created offline shows `unnumbered` until
  aki next syncs. A number is never read as a position in the list any more: when any task in
  a project was unnumbered, `aki rm -t 3` could pick the third row rather than task 3.
- **`aki go` and a terminal `aki start` make sure the web has let go first.** They open the
  terminal only once the daemon confirms the web-driven session has stopped, so two writers
  never share one conversation. If that cannot be confirmed, they refuse and say why.
- **`aki ls -a`** shows AGENT, MACHINE and DESCRIPTION, names the machine (with
  `(offline)`), and mentions your personal agents. **`aki show -a`** adds kind, machine and
  harness. **`aki agent jobs`** shows which session asked.
- **An agent keeps its agent program across machines**, and `aki start -a` runs the agent's
  own choice rather than the machine's default.
- **An unknown profile name is refused.** `--profile` or `defaults.agent` naming something
  that is neither a configured profile nor `claude`, `pi` or `codex` used to run Claude
  silently.
- **Daemon refusals say why.** A drive the daemon refused used to be reported as "couldn't
  reach the aki daemon"; the daemon's own reason is now shown.
- `aki close` on a done task leaves it done, and closing again re-sends the close.

### Fixed

- `aki serve --port <anything but 8899>` stopped every running agent session on the machine.
- A web Deny with no message permanently broke a Claude session, and an approval or answer
  aimed at the wrong prompt could leave a turn blocked forever.
- The web model picker could not select a 1M-context Claude model or match the running one,
  and `aki go` dropped the model chosen on the web.
- The web cleared an approval card before the answer had been delivered.
- Clearing an agent's instructions in the web did not reach the running agent.
- An agent job that could not be set up on its machine was retried forever instead of being
  reported as failed.
- The installer deleted skills you had edited in `~/.claude/skills`. It now keeps any skill
  folder it did not install, or that you changed.
- The installer reported a missing prerequisite on a machine with Pi or Codex but no Claude
  Code. Any one of the three is enough.
- `aki init` in a folder named `me` wrote its files before refusing the name.

### Known limitations

- **Codex** cannot be opened in a terminal (`aki go` refuses), and summaries, distilled
  learnings and web doc generation do not run on it yet. `aki analyze` runs on Claude Code
  only.
- **Pi** asks for approvals only when driven from the web. In a terminal its write boundary
  still applies to file-writing tools, but shell commands are not path-limited.
- **`aki link-chatgpt`** is terminal-only.
- **An agent cannot be moved** to another machine, or between a project and `me`.

## [0.8.31] — 2026-09-18

### Added

- **Make a project from the web.** A project is a folder on your machine, so until now one
  could only be born at a terminal with `aki init` in the folder you were standing in — and
  the web's empty Projects page could only tell you to go and do that. The daemon now answers
  two calls the browser makes over the tunnel: one lists the folders on this machine, the
  other runs the real `aki init` on the one you picked. The browser half is the **+** in the
  Projects header. Both are owner-only: nobody you share a task or a project with can read
  your filesystem through them.
- **`aki init --dir <folder>`** initializes a folder you are not standing in.
- **Closing a task, separately from finishing it.** `aki t close <task>` stops the task's
  processes and marks it closed, leaving the worktrees and every change in them exactly as
  they are. It is the honest end for work you are setting down rather than landing: no
  commit, no merge, no judgement about whether the work was any good. A closed task starts
  again like a done one does.
- **Removing a task, and the confirmation it deserves.** `aki rm -t <task>` destroys a task
  outright: worktrees, branches, the local record and the row the web reads. It asks first,
  in as many words: this cannot be undone and uncommitted changes are lost. It refuses on a task that is still open — close it
  first, so that "remove" is never the command you reach for to stop something. The task then
  disappears from `aki ls` and from the web UI on every machine, not just the one you ran it
  on.
- **Stopping a task without ending it.** `aki t stop <task>` shuts down the task's session
  and sidecar processes and leaves everything else alone. It is safe to run on a task that is
  already stopped.
- **`aki start -a <name>` opens an agent's conversation in a terminal.** An agent is a
  session like a task is, so it opens the same way. `aki agent ask` still queues a job and
  the agent works its queue in order; `start -a` drops you into that same continuous
  conversation to type in directly, which is what you want when an agent has been getting
  something wrong and showing it beats describing it.
- **One command to create things:** `aki create -t <name>` for a task, `-a` for an agent,
  `-d` for a doc, each with its own options. The older spellings (`aki t new`, `aki agent
  new`, `aki doc create`) still work exactly as before — they are in scripts and in muscle
  memory — they are just no longer the ones the help teaches.

- **`aki repo add|ls|rm`** replaces `aki add` and `aki remove`. Repos are *registered*, not
  created — `aki repo add` points aki at a git repo that already exists, and `aki repo rm`
  stops pointing at it without touching a single file on disk. `aki repo ls` is new; that
  table was previously only reachable inside `aki info`.
- **Another project's agents are reachable.** Every agent command now takes
  `project/agent` as well as a bare name — `aki agent show acme/watchtower`,
  `aki start -a acme/watchtower` — the same shape tasks have always accepted. `aki agent
  list` takes `-p`, having no name to qualify. Previously, with `AKI_PROJECT` set (as it is
  inside every task worktree) another project's agents could not be reached at all except
  by changing the current project for every shell on the machine.

### Changed

- **`aki task` is gone.** Its last two commands moved: `aki task history` is `aki history`
  (`hist` still works), and `aki task new` was the hidden legacy spelling of `aki create -t`.
  Every task verb now lives at the top level with a kind flag.
- ⚠️ **`aki show` now requires a kind.** `aki show <id>` meant a knowledge chunk; it is
  `aki show -k <id>`. The command now also shows a task (`-t`), an agent (`-a`) or a doc
  (`-d`), so it needed to say which.
- ⚠️ **`aki ls` now requires `-t`, `-a` or `-d`.** A bare `aki ls` errors, naming both. The kind
  is inferred from the name everywhere else — `aki rm auth-fix`, `aki stop watchtower` —
  but a listing has no name to infer from, so it asks rather than defaulting.
- ⚠️ **`aki ls -a` lists AGENTS, not every project's tasks.** `-a` means "an agent"
  across the CLI — `create`, `rm`, `start`, `stop`, `close`, `send` — so `aki ls` follows.
  `--all` keeps its long form and its old meaning; only the short form moved. This is the
  one change here that silently does something different rather than erroring, because both
  spellings still produce a list.

- **"Active tasks" counts were counting things that are not active tasks.** They included
  the agent and doc sessions that live beside real tasks, so `aki status` listed rows like
  `doc-7999cc11…` as active work and `aki pls` counted them — on one machine, 59 active
  tasks for a project that had 44. They also counted *closed* tasks forever, since closing
  moves the intent and deliberately leaves the machine status alone. Both are fixed, and
  the counts now agree with what `aki ls` shows instead of contradicting it.
- **A task that says "running" on a machine that has gone away now says so.** Previously a
  task whose machine went offline mid-run stayed "running" forever, and there was no way to
  tell that apart from work actually in progress. It now reads "was running" once the
  machine has been silent for thirty seconds.
- `aki ls` hides closed, done and removed tasks by default, so the list is what you still
  have open. `--closed` brings the finished ones back, and so does asking for them by name
  with `-s done`. (`--all` is unrelated and unchanged: it widens the list to every project.)

### Fixed

- **`aki init --name` no longer renames the repo under it.** In a single-repo folder the
  name was applied before the repo was detected, so `aki init --name payments` in `~/code/api`
  registered the *repo* as `payments` — and a repo's name is a path component of every
  worktree cut from it. The repo keeps its own folder's name.
- **A project name that isn't a slug is folded instead of quietly breaking the web.** A
  project name is half of every task's address, so a folder like `My Workspace` produced a
  project the web could never reach. It becomes `my-workspace`, and `aki init` says so.
- **`aki init` no longer takes a name another folder already holds.** It used to replace the
  older project in local state, leaving that checkout orphaned — its tasks still resolving by
  name to a project that had moved. It now refuses and names both folders.
- A task removed on one machine no longer reappears the next time an older copy of `aki` on
  another machine syncs.

## [0.8.30] — 2026-09-11

### Changed

- This repo's README, changelog and installer are now published from the source repo on
  every release, so they can no longer drift from the binary they describe.

## [0.8.29] — 2026-09-11

### Changed

- This repo's README is now published from the source repo on every release. It had gone
  two releases without mentioning agents, describing a product that no longer matched the
  binary beside it.
- Internal dependency upgrade that drops a crate a future Rust release will reject.
  `aki ls`, `aki pls` and `aki info` render exactly as before.

## [0.8.28] — 2026-09-11

### Added

- **Agents: named teammates that outlive a task.** A task's AI session ends with the task;
  an agent is the persistent kind, with a name, standing instructions, a model, an autonomy
  level, and one continuous conversation that carries from one assignment to the next.
  - `aki agent new` / `list` / `show` / `edit` / `rm` create and shape one. An edit reaches
    a *working* agent at its next pause rather than only at the next spawn, so a corrected
    brief lands without a restart. Retiring keeps the history, and re-creating the name
    restores it.
  - `aki agent ask` queues work and `--wait` blocks for the result, which makes an agent
    scriptable. `jobs` shows the queue and `cancel` drops one that has not started. Work is
    a queue, not a chat: an agent runs one job at a time, in order.
  - `aki agent schedule` gives an agent standing work. Alongside `--every 1h` and
    `--daily 09:00`, `--when` takes plain language ("every weekday at 09:00", "every monday
    at 10:00 yerevan time") and answers with a schedule aki can actually execute or refuses
    with a reason, never a near-miss. It echoes the canonical sentence and the exact cron
    line so you can see what it understood before trusting it.
  - An agent can drive a whole task: it briefs the task's session, lets the work happen in
    the task's own worktrees, then reviews the outcome before reporting back.

### Fixed

- A task job interrupted by a restart is reclaimed when the daemon comes back and resumes at
  review, instead of dispatching a second time. A deploy mid-task no longer wedges that
  agent's queue or briefs the work twice.
- A scheduled weekly job reported its missed runs against the wrong interval, so a
  Mondays-only schedule that missed three weeks claimed to have missed twenty-one.

## [0.8.26] — 2026-09-05

### Changed

- Release-pipeline housekeeping only; the binary is behaviorally identical to 0.8.24.

## [0.8.25] — 2026-09-05

### Changed

- The installer now warns when another `aki` earlier on your `PATH` shadows the one it
  just installed (a stale from-source build in `~/.cargo/bin` is the classic case), and
  prints the fix.
- Release-pipeline housekeeping; the binary is behaviorally identical to 0.8.24.

## [0.8.24] — 2026-09-05

### Added

- **macOS is a released platform**: `macos-arm64` and `macos-x64` assets ship with every
  release, built for macOS 11 (Big Sur) and newer. The installer already knew how to pick
  them; now they exist.

### Notes

- The curl installer is unaffected by Gatekeeper. A tarball downloaded in a browser is
  quarantined — `xattr -d com.apple.quarantine <file>` before extracting. Binaries are
  ad-hoc signed, not notarized.
- macOS binaries use the system Security framework for TLS — no extra packages, unlike
  the Linux OpenSSL note below.

## [0.8.23] — 2026-09-04

### Changed

- Releases are now cut by CI: a version tag on the source repo builds, packages, tests
  and publishes here automatically, with the `/releases/latest/download/` contract
  verified from the outside on every cut.
- No changes to the binary's behavior since 0.8.22.

## [0.8.22] — 2026-09-04

First public release. Everything below is what ships in this binary.

### What aki is

`aki` hands a coding task to an AI agent that works across every repository in your
workspace at once. Each task gets its own git worktree and branch in every repo, so the
agent's work never touches your checkout and several tasks run in parallel. A task is one
session whether you drive it from the terminal or the browser — and you can hand it back
and forth mid-conversation.

### Tasks & isolation

- Multi-repo tasks: one branch name (`aki/<task>`) cut across every repo in the project,
  each checked out into its own worktree under `<project>/.aki/worktrees/`.
- `aki -p "<prompt>"` creates a task from a prompt and starts the agent on it;
  `aki t new` scaffolds one first (`--repos`, `--base`, `--agent`, `--notes`,
  `--template`).
- `aki t add-repo <task> <repo>` gives a running task one more of the project's repos,
  mid-flight — the worktree appears on the task's existing branch. Idempotent; re-adding
  repairs a lost checkout.
- `aki stop` checkpoints: uncommitted work is committed onto the task's own branch before
  the agent pauses, so nothing is stranded (`checkpoint_on_stop`, on by default).

### Lifecycle

- `aki diff` reviews the change across all of a task's repos at once (`--stat` for the
  short form).
- `aki merge` lands the task's branches and leaves the task open; `aki done` lands them
  and closes it; `aki clean` tears down worktrees and branches.
- The teardown protects you: `clean` refuses to delete an unmerged branch or a dirty
  worktree unless forced.
- `aki summary` writes a task's summary document; `aki t hist` shows completed history.

### Terminal & web, one session

- `aki start` / `aki go` drive a task in the terminal (via zellij); `aki web` hands the
  same session to the browser at visor.aki.am; `aki go` takes it back — full history
  intact.
- Nothing listens on a public port: a local daemon holds the session and dials out over a
  single WebSocket.
- In the browser: chat with the agent, approve or deny each tool call, watch its
  thinking, review the diff, commit and merge.
- Per-task **autonomy**: `manual` approves everything, `auto` approves tools but still
  asks real questions, `zevs` never pauses.

### Orchestration — tasks that run tasks

- `aki t wait <task> --until awaiting-input|idle|waiting|done|stopped [--timeout N]`
  blocks until a task reaches a state and answers with an exit code a script can act on
  (`0` reached, `2` timed out, `3` unreachable).
- `aki t send <task> "<text>"` hands a task's agent its next prompt — the supported way
  one agent drives another.
- The `on_agent_idle` hook fires once per transition when a browser-driven agent finishes
  a turn or blocks on a question, with `$AKI_AGENT_STATE` saying which.

### Project knowledge

- Every session is captured and indexed per project; `aki search` answers from past
  sessions and curated docs together.
- `aki doc create | list | show | edit | attach` manages project documents;
  `aki analyze` writes an AI architecture analysis of the workspace to `.aki/docs/`.
- `aki distill` turns a finished session into reviewable learnings
  (`aki learn list | promote | reject`); `aki index` rebuilds the search index.

### Install & distribution

- One self-contained binary — no Rust toolchain, no Node runtime. `install.sh` downloads
  the release for your platform, verifies its checksum, installs to `~/.local/bin`, and
  copies aki's Claude Code skills into `~/.claude/skills`.
- Installs are pinnable (`AKI_VERSION`) and relocatable (`AKI_INSTALL_DIR`,
  `AKI_SKILLS_DIR`, `AKI_NO_SKILLS=1`).
- Upgrades are atomic: the binary is replaced by rename, so a running daemon keeps its
  old build until it restarts.
- Release binaries carry no build-machine paths, and every asset ships with a `.sha256`
  published next to it.
- Platforms: `linux-x64`. (`linux-arm64`, `macos-arm64`, `macos-x64` are recognized by
  the installer but not yet built.) Linux binaries link system OpenSSL.

[0.8.26]: https://github.com/a-knowledge-interface/aki-cli/releases/tag/v0.8.26
[0.8.25]: https://github.com/a-knowledge-interface/aki-cli/releases/tag/v0.8.25
[0.8.24]: https://github.com/a-knowledge-interface/aki-cli/releases/tag/v0.8.24
[0.8.23]: https://github.com/a-knowledge-interface/aki-cli/releases/tag/v0.8.23
[0.8.22]: https://github.com/a-knowledge-interface/aki-cli/releases/tag/v0.8.22
