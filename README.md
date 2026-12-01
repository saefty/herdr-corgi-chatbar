# Corgi · Chat bar for Herdr

<p align="center"><img src="docs/screenshots/hero.webp" width="100%" alt="Corgi Chat bar: a Herdr window with a question bubble, and a close view of a plan card, a permission card and an owed line" /></p>

<p align="center"><sub>✓&nbsp;Free,&nbsp;MIT &nbsp;·&nbsp; ✓&nbsp;Runs&nbsp;locally &nbsp;·&nbsp; ✓&nbsp;herdr-app&nbsp;0.1.16+</sub></p>

Part of [Corgi](https://github.com/saefty/herdr-corgi), a set of Herdr mods that plug into each other.

A chat bar in the bottom-right corner of every layout, one bubble per agent that is waiting on you. Read the
agent's question, press one of its options or type a reply, and keep working where you are. Replies go to that
agent's terminal, never to the one you have focused.

Every picture on this page is the real app in a test window with invented projects and stand-in agents.

## What it does

### Answer an agent's question

**What does the agent want from me?** Its bubble starts with the question as readable text, with the
options as buttons under it.

![A Herdr window with a dev server in the shown tab and, in the corner, a bubble from another space: the question "Which cache should the import use?" with four options, the first marked Recommended](docs/screenshots/question.webp)

- The question's header ("Import cache") sits above it; terminal-wrapped prose is joined into paragraphs, code and
  paths stay in the terminal font.
- The option Claude Code marks "(Recommended)" gets an accent frame and the word "Recommended". Options that only
  open Claude Code's own input ("Type something.", "Chat about this") are left out: the reply field does that.
- An agent that finished waits as a round head next to the bubbles. Click it, type its next task, press Enter.

### Permission and plan prompts as cards

**Can it run this command?** Permission prompts and plan approval become answer cards: what is asked, the
command, file or plan heading in a box, and the choices as buttons.

![Three bubbles side by side: "Approve the plan?" with the plan and its three choices, "Run this command?" with npm test, and the import cache question](docs/screenshots/cards.webp)

- "Run this command?", "Edit this file?", "Fetch this page?", "Use this tool?" and "Approve the plan?", with the
  agent's note under the box. One click lets the agent continue, and you stay in your tab.
- Up to three bubbles are open side by side, oldest first. The rest wait as round heads next to them.
- Agents in the tab on screen get no bubble: you can answer them right there.

### Answer later

**Read it, but can't answer yet?** Press "Later" and the bubble folds into a small owed line, so it doesn't get
lost among the others.

![Before and after: three bubbles, then the import question folded into "Plan the import… owed" at the left while the other two stay open](docs/screenshots/later.webp)

- The line ("Plan the import… · owed 12m") stays there after a restart. Click it to open the bubble again; ✕ forgets
  the mark.
- It goes away when you reply, type in its terminal, or the agent starts working again.
- The command `chatbar.later` does the same for the front bubble (`chatbar.later:<address>` for that agent).

### Type or dictate a reply

Each bubble has a reply field. With the
[Dictate](https://github.com/saefty/herdr-corgi-dictate) mod installed, a mic sits next to it.

![The permission bubble with "Run the whole suite once the import tests pass" in its reply field and the mic next to it](docs/screenshots/reply.webp)

- Click the mic, speak, click again: the text is transcribed on your Mac and appears in the field. Nothing is sent
  until you press Enter.
- `chatbar.mic` (a key in `keys.json`, or `herdr-app do chatbar.mic`) dictates into the front bubble.
- "Open terminal" shows the agent's live terminal in a window over your layout; "Go to" takes you to its pane.

### Hide names for a screen share

**Sharing your screen?** With names hidden, bubble headers and heads show made-up titles, spaces and tags. The
question itself stays as it is.

![Before and after: the same two bubbles and owed line, first with their real titles and spaces, then with made-up ones such as "Rename the build cache · nimbus-web"](docs/screenshots/names.webp)

- It follows the shared `names.hidden` flag, the same switch Power Tools' Hide Names and Go to use.
- The same real name always gets the same made-up one, so the bubble, its head and other mods agree.
- Only what is drawn changes; replies still go to the right agent.

## Details

**Progress.** Working agents with a task list wait as small heads with a progress ring; hover for "3/7 · Editing
src/cart/total.ts · ~6 min left". Bubbles show the same in their header. It works for Claude Code agents, without
a model: the latest task list (TodoWrite or the task tools) as "3/7" and a ring, what the agent is doing now (the
task in progress, else its last tool call: "Running tests", "Editing src/app.ts"), and "~N min left" only once two
tasks are done and it keeps that pace. A small python3 helper reads this from the session transcript, incrementally,
at most every 5 s and only for agents the bar shows.

**How the bubbles behave.** A bubble per agent that needs you, a round head per agent that finished. The newest
status wins; a bubble you close stays closed until its agent's status changes. Minimize a bubble to its header,
close it, open the terminal, go to the pane, or answer later. The bar floats over any layout and hides when no agent
is waiting. Drag it to another corner if you like.

**Reading the screen.** The bar reads the agent's screen (`hc read`) and turns Claude Code's prompts into a
question and buttons: permission prompts and plan approval as answer cards (what is asked, the command or file,
the agent's note), multiple-choice questions with descriptions, older boxed prompts. Other agents show the last
lines of their screen. Replies go to that agent's terminal by address (`hc send`, `hc keys`), never to the focused
one.

**Headers.** They show the title, space, how long it has waited and, with a small mod of your own, a tag and color
for each of your setups (work, personal).

**Owed answers.** The owed lines stay after a restart; a new agent in the same pane starts without the mark.

**Other mods.** They can open a bubble with a reply already drafted, add titles, setup labels and progress, and
switch to the right setup before "Go to".

## Requirements

| What | Needed for | |
|---|---|---|
| Herdr 0.1.16 or newer, with herdr-core (`hc`) | everything | required |
| `python3` (standard library only) and `ps` | progress and "now doing" | optional: without them the bar works, without progress |
| Claude Code | answer cards, progress | other agents get their screen's last lines |
| [dictate](https://github.com/saefty/herdr-corgi-dictate) mod, with ffmpeg and parakeet-mlx | the mic | optional, macOS only (`brew install ffmpeg`, `uv tool install parakeet-mlx`) |

## Works with

The chat bar, [Go to](https://github.com/saefty/herdr-corgi-goto), [PR review](https://github.com/saefty/herdr-corgi-pr-review)
and [Dictate](https://github.com/saefty/herdr-corgi-dictate) each work alone. Installed together, they plug into each other:

- With **Go to** (⌘⇧P), agents waiting on you show up as "Reply to …" and open their bubble here.
- **Separate setups**, like work and personal: a small mod of your own that tells Go to which space belongs where
  also tags the bubbles, and "Go to" switches to the right setup first.
- With **PR review**, the Discuss button on a finding opens the agent's bubble here with the finding drafted in the reply
  field.
- With **Dictate**, each reply field gets a mic; the transcript is appended to the field, never sent.
- Your own mod can open a bubble the same way, or add titles, setup labels and progress per agent.
- The chat bar publishes the agents you owe an answer as `chatbar.owed`, for Go to or your own mod to list.

## Install in three steps

<table>
<tr>
<td align="center" valign="top" width="33%"><h3>1</h3><b>Add the mod</b><br /><sub>With <a href="https://github.com/saefty/herdr-corgi">Corgi</a>: <code>corgi enable chatbar</code>. By hand: copy <code>mods/chatbar</code> to <code>~/.config/herdr-app/mods/</code>. There are no keys to merge.</sub></td>
<td align="center" valign="top" width="33%"><h3>2</h3><b>Put it in your layouts</b><br /><sub>Add the floating block below to each layout you want it in.</sub></td>
<td align="center" valign="top" width="33%"><h3>3</h3><b>Check it</b><br /><sub>Corgi does this for you. By hand: <code>herdr-app check ~/.config/herdr-app/mods/chatbar</code>.</sub></td>
</tr>
</table>

Or tell your agent: `Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/saefty/herdr-corgi-chatbar/tree/main`

By hand, step by step:

1. Copy `mods/chatbar` to `~/.config/herdr-app/mods/`.
2. Add the floating block to each layout you want it in (`~/.config/herdr-app/layouts/<name>.json`), on the
   root node or the node that holds your terminals:

   ```json
   "floating": [
     { "id": "chatbar", "content": { "mod": "chatbar" }, "edge": "bottom", "align": "end" }
   ]
   ```

   If the node already has a `floating` list, add the entry to it.
3. Run `herdr-app check ~/.config/herdr-app/mods/chatbar`. The check reads no screen and starts no process.

It runs `hc read`, `hc send` and `hc keys` on your agents' terminals, and `python3 progress.py`, which runs `ps`
to find each agent's Claude Code process, reads Claude Code's session transcripts (`~/.claude/projects/…`, and
`~/.claude/sessions/<pid>.json` to find them; never the `*.key` files) and keeps a small cache next to itself. It
makes no network calls.

## Customize

Without touching code:

- **Where it sits:** `edge` and `align` in the floating block pick the corner, or drag the bar to another corner.
- **Which layouts have it:** only the layouts you add the block to.
- **A mic in every reply field:** install [Dictate](https://github.com/saefty/herdr-corgi-dictate).
- **Tags and colors per setup** (work, personal) and extra titles or progress: from a small mod of your own.

Changed the code itself? Your edits survive `corgi update`: Corgi merges your version, the old release and the new
one. `corgi diff chatbar` shows what you changed, and `corgi resolve chatbar` helps when an update and your edit
touch the same lines.

## Tests

`node --test mods/chatbar/test_screen.mjs mods/chatbar/test_plugins.mjs mods/chatbar/test_progress.mjs mods/chatbar/test_owed.mjs`
(the progress test runs `python3`).

## For mod authors

How to open a bubble, add titles, labels and progress, or switch a setup from your own mod:
[PROVIDERS.md](mods/chatbar/PROVIDERS.md).

## License

MIT
