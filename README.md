<h1 align="center">
  <img src="assets/chyron-logo.png" alt="" width="120"><br>
  Claude Chyron
</h1>

> **chy·ron** · US /ˈkaɪrɑn/, UK /ˈkaɪrɒn/ (*KY-ron*) · *noun*, plural *chyrons*
>
> A line of text laid over the lower part of a video picture, such as the headline or the ticker that runs under a news
> broadcast.
>
> *After the Chyron Corporation, whose 1970s character generator drew such captions.*

<br>

A chyron says what is happening without stopping the broadcast. Claude Chyron does the same for Claude Code: a mod
(plugin name `chyron`) that sits between the Focus view and the standard view, showing the latest running tool,
background task or subagent call without opening the full transcript.

<p align="center">
  <img src="assets/chyron-banner.png" alt="" width="1280"><br>
</p>

**Token-free.** It makes no model calls and passes every prompt, tool call and response through unchanged: nothing is
added to the context and none of your usage is spent.

**Status line.** One entry for every running call and background task, latest start first, while something runs or has
just run: `🦉 Bash 12s · <description or command> ⏳ Agent 5m 40s · <description>`. The last finished call stays as `✓ …
done 4s ago` through the turn, so quick calls do not flash and vanish. Background Bash and Agent launches show `⏳` until
their task notification arrives (an agent's notification delivered mid-turn is read from the message queue).

**During a turn.**

- Terminal: the line replaces the engine's spinner message. The engine's own word leads it while the model thinks,
  requests or responds (`Sauteing ⏳ Agent 5m 40s · <description>`); the call's entry leads while a tool runs.
- VS Code: the spinner stays the engine's, and the status line carries the entries all through the turn. Each is a
  coloured state emoji (`🟠` running, `🟢` finished, `⏳` background), the tool name in capitals, the time, the summary and
  last the token count, with `┃` between entries. The summaries share the room the two rows have left, an equal share
  each.

**One frame a second.** The line is redrawn once a second, every entry and time together; nothing changes it between
ticks.

- The first entry after an idle spell draws at once and starts the seconds.
- Each tick shows, at each list position, the entry that held it for most of the second just gone (the newest if tied).
  An entry that held a position for less time than the position stood empty is dropped, so a call that starts and ends
  within the second never flashes.
- Times count to the tick, so they move together. A time rounds up to the whole second and drops its zero parts (`59s`,
  `2m 31s`, `1h`, `1h 2m 46s`); hours of 995 or more round like a count and stand alone (`5.1kh`).
- When the work ends the line clears at the next tick, up to a second later.
- Another change that does not wait for the tick: on the terminal the status line hides when a turn starts and returns
  when it ends, so the list is never drawn twice.

**The owl.** On the terminal a `🦉`, the owl of the logo, starts every entry, as a channel's on-screen logo marks its
broadcast. It replaces the `▶` of a running entry, the `│` between entries and the `▸` before an agent's latest tool, so
several running entries show several owls (`🦉 Bash 12s · build 🦉 Bash 12s · test`). A finished entry keeps its `✓` after
the owl; a background entry starts with its own `⏳` and no owl (`🦉 Bash 12s · build ⏳ Agent 5m 40s · digest`). After the
engine's own word or the compaction text the owl follows that text, and in the compaction text it replaces the dot. The
owl follows the entry's kind, never its text: a summary that ends in an emoji changes nothing. VS Code starts each entry
with its state emoji instead, so it has no owl. The owl is on by default; the *Show the owl* option turns it off and
restores `│`, `▶` and the dot (see [Configure](#configure)).

**Token counts**, in the status line and the spinner, come from usage the engine already reports.

- An Agent shows its subagent's total so far after `Σ`: its latest request's context plus everything it has generated
  (`⏳ Agent 5m 40s · <description> Σ39k`).
- Any other call shows after `↓` the output tokens of the request that issued it, thinking and text included, the same
  on every call that request issued (`🦉 Bash 12s · <command> ↓1.5k`). A call a plugin raised, not the model, shows none.
- Every count, the tool count included, is rounded to the nearest, with `k`, `M`, `B` or `T` from a thousand. Below
  100 in its unit it shows at most two digits (`7`, `1.5k`, `39k`, `1.2M`, `1.5B`); from 100 to 994 it shows three
  (`300`, `151k`, `994k`), so 995,000 reads `1M`.

**Agent progress.** An Agent entry shows how many tools its subagent has called and the last one after `▸` (the owl
replaces it on the terminal; VS Code and the owl off keep it): `⏳ Agent 5m 40s · 50 tools · <description> 🦉
Bash: <description> Σ39k`.

- With more than two entries no entry shows its last tool, to leave room for summaries. On VS Code, entries that still
  do not fit the two rows give way to `+N more`, and the newest are kept; there the summary and the last tool share the
  room the two rows have left.
- Both come from the subagent's own requests, so a tool appears once its request has finished, just before it runs. A
  call made inside a subagent shows only there, not as an entry.
- A tool the API runs inside a request (the advisor) raises no call: once its request has ended it shows as the call
  that just finished (`✓ Advisor done 3s ago · took 47s`; with several, the last). While it runs nothing shows it.
- An agent with no Agent call of its own (one continued with `SendMessage`, or a forked skill's) gets its own entry
  while it works, like a background agent. The end of its turn clears it, as do its notification and three minutes
  without a sign of life.
- A workflow's agents keep showing their calls one by one, each labelled with `(subagent)` (`Bash (subagent)`, `BASH
  (SUBAGENT)` in VS Code).

**Compaction** shows as `Compacting conversation 🦉 12s` at the start of the spinner line (`Compacting conversation ·
12s` with the owl off; `🟠 Compacting conversation · 12s` in VS Code) and in the status line when no turn is running
(`/compact`). Chyron reads it from the `compact` command and from the spinner text the engine draws during a compaction.

**Checked** in the VS Code extension panel. Other surfaces are untested.

## Requirements

- Claude Code with mods (plugin modules), an early-access feature whose interface can change between releases. CI
  tests Chyron on 2.1.325.
- Linux or Windows; CI runs on both. Nothing else to install: Chyron runs inside Claude Code.

## Install

At the prompt of a terminal session:

```
/plugin install chyron --marketplace carlocontaldi/claude-chyron
```

From a shell:

```
claude plugin install chyron --marketplace carlocontaldi/claude-chyron
```

## Configure

One option, *Show the owl* (`show_owl`), on by default. Change it from a shell; it applies after a restart:

```
claude plugin configure chyron@claude-chyron          # shows which are set
echo '{"show_owl": "false"}' | claude plugin configure chyron@claude-chyron --values-stdin
```

## Develop

Clone, then run Claude Code with the clone as a plugin folder; the mod hot-reloads on save:

```
claude --plugin-dir /path/to/claude-chyron
```

or set `CLAUDE_CODE_PLUGIN_DIRS=/path/to/claude-chyron` in the `env` block of `~/.claude/settings.json` to load it in
every session.

```
claude plugin validate .
claude plugin test .
tsc -p .
```

`tsc` needs the types the engine writes to `.claude-plugin/types/` the first time it loads the mod (git-ignored).

## Limits

- `Stop` and `SubagentStop` are not delivered to mods in the VS Code panel, so the mod tracks background work from tool
  calls, task notifications and a subagent's turn end instead.
- Chyron does not hook `session.compact`: on a machine with managed settings, or a Team or Enterprise plan, Claude
  Code's built-in `cc-plugin-sec-default` runs before every mod and keeps that event from reaching it. A compaction no
  `/compact` started shows only while the spinner is drawn, because its text is the only sign of it.
- Scheduled routines (`/loop`, cron) and the live output of a running call are not shown.
- The one-frame-a-second rule covers what Chyron draws. On the terminal the engine's own word (`Sauteing`) and spinner
  glyph are the engine's and still change when it says so.
- A call that ends while other calls run is drawn as running for the one tick that still shows it, because only the
  entry at the front of an idle list is kept as finished.

## License

[MIT](LICENSE)
