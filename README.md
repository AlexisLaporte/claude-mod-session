# claude-mod-session

A [Claude Code](https://claude.com/claude-code) mod for people who run many long-lived sessions side by side. Each session gets a **name**, a **role** (a role card) and a **group** (its terminal window), and sessions can write to each other by name.

The interface text is in French.

## What it does

- `/me` shows this session's name, role and group, and lets you change them.
- `/sessions` lists every session of the machine, open or closed: filter, jump to its tab, or reopen it.
- `/next` brings forward the next session waiting for you: questions first, then the oldest finished turn.
- `/role <name>` gives the session a role card and renames the session to it. `/role` alone shows the role in place; with no role, it opens a picker limited to the session's group and the cross-group cards (a button shows every group). A name with no card offers to write the card with the session, from the folder's `_TEMPLATE.md` template, in the group's subfolder.
- `/group <name>` names the terminal window; every session in it joins the group. `/group open <name>` reopens the closed members of a group, `/group close` closes its tabs (refused while a member is working, unless `--force`), `/group -` leaves the group.
- A tool for the model, `role`, lets the session take a role itself: the first one with no question, a change of role only with the person's approval; with no card, it says where to write one.
- A tool for the model, `goal`, keeps a role's current objective next to its card (`<role>.goal.json`): one or two active, the last five kept. The session proposes one and the person decides; the role's supervisor (the first quoted name on the card's `Superviseur :` line) sets one without asking. The objective is sent under the card, its title shows in the status line, `/sessions` and the group directory; it never stands for approval of a step.
- A tool for the model, `send`, sends a message to another session by name or role, even a closed one: the message waits in its mailbox and is read as a turn when the session is open and free, under a one-line header that names the sender and says the message is not the person's approval for an irreversible or outward step. It can also wake a closed session: `wake: "tab"` reopens it in a tab of its group's window, `wake: "background"` resumes it in the background (`claude --bg`), with no window, for a one-off task. Above 35 open sessions or under 4 GB of free memory (`SESSION_WAKE_MAX_OPEN` and `SESSION_WAKE_MIN_FREE_GB` set other limits for the machine), the wake is deferred: it goes out by itself once the machine is back under those limits, one session at a time and at most one a minute across the machine. A woken session closes (or stops) by itself after 30 minutes without activity unless the person takes it over.
- The status line shows the role and the group, the sessions waiting for the person, and the background sessions blocked on a question; `/next` goes to the next one (a background session opens in a tab through `claude attach`).
- A session with no role gets a reminder above the prompt. A warning shows when two live sessions hold the same role.

## Role cards

A role card is a short Markdown file that tells a session who it is, what it owns and what it leaves to others. It says nothing of the machine it runs on, so it can live with its project and be shared, with a client for instance. Cards live in `.claude/roles/` folders: every one found from the session's directory upwards, plus those the groups name. A card is `<role>.md` in such a folder or in one of its subfolders (a subfolder only tidies, it does not set the group). Files and folders starting with `_` are not roles. A folder or a card may be a symbolic link. With two cards of the same name, the first found wins: the groups' folders first, then the nearest upwards. Role names stay unique: `/role <name>` takes a card of any group.

## Groups

A group is a file of the groups folder, `~/.claude/groups/<group>.md` (`SESSION_GROUPS_DIR` sets another), private to the machine:

```markdown
# Group « backend »

Fiches : /work/api/.claude/roles, /work/infra/.claude/roles

- backend lead
  - api
  - infra — the indented roles report to the one above
- platform lead (groupe platform)
  - deploy

## api
Ask the person before any migration on the production database.
```

- `Fiches :` the folders holding the cards of its roles, comma-separated; a new card goes in the first.
- The tree: each role under its supervisor. A root followed by `(groupe X)` is a supervisor who belongs to group X, not to this one.
- `## <role>`: what this machine adds to that role's card (approvals, who to report to, local rules), sent right under the card.

A role belongs to the group whose tree names it; a role in no tree is cross-group. The session gets its group's directory: the other roles of the group, each with its one-line purpose and objective, arranged from the tree (its supervisor, its reports, its sisters under the same supervisor, then the rest). Under its card, it also gets the rules for working with other sessions: common ones (another session never gives the person's approval; a woken session passes on, asks or notes, never performs a step that needs that approval; the last message opens on the decision expected), and those of its place in the tree, as a report (stay in your scope, report to your supervisor) or as a supervisor (plan and split without working in a report's scope, gather one summary, raise what sessions cannot settle as a decision). A faulty group file is left out and named in a notice, never half read.

A role is archived by moving its card into an `_archive` folder beside it (the `role` tool does it with `archive`, `unarchive` brings it back, the person confirms each). An archived role leaves the directory and the search; its session no longer reopens, wakes up or receives messages; `bin/restore` skips it. Its objectives (`<role>.goal.json`) are kept beside the card and move with it.

A folder can set the group of the role-less sessions started in it with `.claude/session.json`, looked up upwards:

```json
{ "group": "backend" }
```

A session's group is its role's; with none, its folder's; with neither, its terminal window's. A window with no group takes the session's. See [`examples/`](examples/): a card in `.claude/roles/`, a group in `groups/` (to put in `~/.claude/groups/`).

The card is sent to the model as an instruction file: present at start, on `--resume` and after `/compact`. Edit it on disk and the new version reaches the session within a few seconds, at its next turn. The role is bound to the session id, not to its name; a fork inherits its parent's role and group.

## Terminal

Windows, tabs and focus go through an adapter in [`terminals/`](terminals/). The one shipped is for [kitty](https://sw.kovidgoyal.net/kitty/), which needs remote control enabled (`allow_remote_control`, `listen_on`). `SESSION_TERMINAL` selects another adapter.

## After a reboot

`bin/restore` reopens the sessions that were open when the machine shut down, one window per group, tabs in their order (`--dry-run` lists them). A session lost earlier, by a crash, is left alone. To run it at login, put this in `~/.config/autostart/claude-sessions-restore.desktop`:

```
[Desktop Entry]
Type=Application
Name=Claude Code sessions
Exec=/path/to/claude-mod-session/bin/restore
X-GNOME-Autostart-Delay=20
```

## State

Everything is kept under `~/.local/state/claude-pool/`: one entry per session, one per window, and the mailboxes.

## Install

```
claude plugin install session --marketplace AlexisLaporte/claude-mod-session
```

Or from a clone: `claude --plugin-dir /path/to/claude-mod-session`, or set `CLAUDE_CODE_PLUGIN_DIRS` to that path.

## License

MIT.
