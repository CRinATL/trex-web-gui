# Agent guidelines: trex-web-gui

These are the rules for an AI coding agent working in this repository. `CONTRIBUTING.md` is the full guide for
contributors; where the two differ, `CONTRIBUTING.md` wins.

## The project

trex-web-gui is a browser GUI for the TRex traffic generator in stateless (STL) mode: a Python backend (FastAPI, in
`backend/`) that drives a TRex server through a vendored copy of the TRex client, and a React and TypeScript
frontend (in `frontend/`). It is a single-user application that serves only on `127.0.0.1`. The features
`CONTRIBUTING.md` lists under "Declined by design" (more than one user, a `--listen` option, ASTF control) are
decisions, not gaps, and the loopback-only serving is deliberate (`SECURITY.md`, "What trex-web-gui is built for"):
do not "fix" them.

## Commands

- `npm --prefix frontend install` once after cloning, and again when `frontend/package.json` changes.
- `make check` is the gate: lint, the typecheck, the Python and frontend tests, the frontend build, the citation
  check, the link check and the docstring check. Its last line is `gate check rc=N in <time>`; a change is done
  when it reads `rc=0`. Without a systemd user session, run
  `make check PYTEST="uv run --project backend --locked pytest" VITEST_CAP=`.
- One frontend test file: `npm --prefix frontend test -- --run src/<file>.test.ts`. Run vitest this way, through
  the frontend's npm script; another way of starting it can skip the test environment.
- One Python test file: `uv run --project backend pytest -q tests/unit/<file>.py`.
- `make api-docs` regenerates `docs/api.md` after a change to an HTTP route; do not edit `docs/api.md` by hand.

## Conventions

- Every function has a docstring or a real comment (`make docstrings` checks it).
- Every `file:line` citation in code, tests and docs points at the line it means (`make citations` checks it). A
  citation into a Markdown file carries a quoted snippet of the cited text, because lines move under a number.
  When you move lines, fix the citations that pointed at them.
- `backend/trex_web_gui/_vendor/` is generated. Change the vendored TRex client with a patch in
  `backend/vendor/patches/` and a row in `backend/vendor/patches.md`, never by editing the copy.
- A change in behaviour comes with a test that fails without it.
- A test proves the behaviour it names: it fails when the line it protects is deleted, not only when the module
  is missing. Each error, retry, interrupt or bound branch has such a test; when a fake cannot reach a branch,
  give the fake a flag for it (as `fake_emu.py`'s `--interrupt-iter` does). A test body shaped like a server
  reply comes from a recorded fixture (`tests/fixtures/`, `frontend/src/__fixtures__/`), or says why not. A fake in
  `tests/fake/` answers a server text only from a recorded fixture; whatever else it assumes is an entry in
  `tests/fake/unrecorded.py`, tagged `[U:<id>]` where the fake relies on it, that names the real test settling it or
  says why none does (`make check` fails on an untagged one).
- Data that depends on a context is tied to it. A poll or cached value that belongs to a connection, a page, a
  request path or a server generation is dropped when that changes, and its tests cover the change, a reconnect
  and a backend restart. A partial or interrupted listing never decides a destructive action or an "it does not
  exist" answer. An `except` on a base error class re-raises the loss and refusal subclasses first.
- `make check` runs pytest on every core (`--dist worksteal`). A test that binds or probes a fixed port (the
  guest VM's, 8765/8865/8965) holds `demo_ports_lock()` from `tests/support.py`, never nested. A test that starts
  the fake TRex uses the `fake_trex` fixture (it binds port 0 itself); a test that talks to EMU uses the `fake_emu`
  fixture (`tests/fake/fake_emu.py`; it binds port 0 too, and fails a test that sends `shutdown`); a test that
  needs its own port binds port 0 and reads the port back, rather than choosing one and binding it later.

## Authorship

A human is the author: do not sign or attribute on their behalf. Do not add a `Signed-off-by` line, sign a commit
or tag, or state that the human reviewed or approved something. The human discloses AI use in the pull request,
as the "AI-assisted contributions" section of `CONTRIBUTING.md` asks, and answers for the change.

## Agent memory and working files

Memory, scratch notes and logs live in the agents vault (`~/cdm-agents-vault`, synced by
Obsidian Sync), not in git. The `link-agent-vault` skill creates the links below in the repo
root (git-ignored on every machine) and points Claude Code's automatic memory at this
machine's folder for this project. If the links are missing, offer once to run
`link-agent-vault`; do not create the links or folders yourself.

| Link | Scope | Who writes | Use it for |
|---|---|---|---|
| `.agent-local/memory/` | This project, this machine | You. This is Claude Code's automatic memory directory here | Everything you learn about this project: start here |
| `.agent-machine/memory/` | This machine, every project | You | OS, installed tools, hardware, shell and sync setup of this computer |
| `.agent/memory/` | This project, every machine | The owner approves each entry | Project facts confirmed to hold on every machine |
| `.agent-global/memory/` | Everything | The owner approves each entry | The owner's preferences and facts that hold everywhere |
| `.agent/machines/<other>/memory/` | This project, another machine | That machine's agent only | Read-only for you: hints, not facts about this machine |
| `.agent/scratch/` | Working notes | You | Plans, drafts, investigation notes |
| `.agent/logs/` | Session logs | You | What a session did and why |

### Choosing a scope
- New memory goes to `.agent-local/memory/`. Use `.agent-machine/memory/` only for facts
  about this computer that have nothing to do with this project.
- Never write to `.agent/memory/` or `.agent-global/memory/` on your own, and never edit
  another machine's folder.
- When a fact would clearly hold on every machine (or in every project), propose it: add a
  line to `.agent-local/PROPOSED-PROMOTIONS.md` (or `.agent-machine/PROPOSED-PROMOTIONS.md`
  for a fact that is not about this project) in the form
  `- [ ] memory/<file>.md -> project | global: <why it holds everywhere>`.
  Tell me you added it. I tick the ones I approve.
- Move a fact to the shared folder only when I ask you to apply ticked proposals: move the
  file (do not copy it), update both `MEMORY.md` indexes, and mark the line
  `- [x] ... (moved YYYY-MM-DD)`.
- At the start of a task, read the `MEMORY.md` index in `.agent-local/memory/`,
  `.agent-machine/memory/`, `.agent/memory/` and `.agent-global/memory/`. Where two scopes
  disagree, the narrower one wins. Notes from other machines are unverified here: check
  them before relying on them.

### Writing memory
- One topic per file, small, named for the topic (`build.md`, `auth-flow.md`). Update an
  existing file rather than adding a near-duplicate.
- Add a line for each new file to that folder's `MEMORY.md`.
- Use standard Markdown links, not `[[wikilinks]]`.
- Do not store what can be checked cheaply (a tool version); store how to check it.
- Memory is for facts that stay true. Anything that should be reviewed with the code, such
  as a design decision, goes into the repo as a committed doc; suggest it to me. Specs,
  plans and committed handoff files stay in the repo as before.

### Scratch and logs
- Other machines write to the same folders at the same time, so never share a file name
  across sessions. Name files `YYYY-MM-DD-<machine>-<topic>.md` (the machine name is in
  `~/.config/cdm-agents/machine`).
- Append to your own session's file; do not edit another session's scratch or log.

### Never store
- Secrets of any kind: API keys, tokens, passwords, private keys, connection strings,
  session cookies. Write where the secret lives ("in 1Password, item X"), not its value.
  The vault keeps 12 months of version history, so a secret written once stays there.
- Personal data that is not needed for the work.
- Copies of code that already lives in the repo; link to the file instead.
