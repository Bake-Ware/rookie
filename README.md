# Rookie

The house agent and everything around it, as plugins that install onto a Rook hub like any other plugin.
Rook core is the hub, its workers, caps, streams, jobs and the plugin format (PLAN.md: "Core only. Agents
and Workbench are separate plans built on top"); it has no chat pane and no Rookie (PLAN.md P5, P11). 
Rookie is one assistant built on top of it, in its own repository; Rook core is https://github.com/Bake-Ware/rook.

> "I think we still want to do an assistant, project that ties into Rook tightly, but it shouldn't be core
> functionality." (Bake, 18 December 2026)

## What is in it

| Plugin | What it is |
|---|---|
| `agents` | The house agent, "house" (named Rookie until you name it: setting `house_name`). `agent.chat.send`, `agent.chat.read`, `agent.chat.tail`, `agent.list`, `agent.site`; its persona (`personas/house.md`). Its memory (`hub_memory.py`: `agent.memory.search`, `.pin`, `.unpin`, `.show`, `.misses`, `agent.dream`). The agent-led first-run setup (`hub_setup.py`: `agent.setup`, `agent.look`, the `first-run` skill). Its 0.5 importer (`import05.py`). Its site part: the chat dock beside every page, Rookie (`rookie.js`, `rookie-map.js`), the chat markup (`chat-widgets.js`), the setup views (`setup.js`) and Settings > Your account (`settings-account.js`). How each works is at the top of its file. |
| `attention` | What wants a person's attention, curated by the house agent: `attention.*` caps, its skill and the job it asks the house agent to make. |
| `speech` | Voice for the house agent: `voice.stt`, `voice.tts`, `speech.voices`, `speech.status` through a voice server, and the dock's mic. Settings > Voice. |
| `remote-voice` | A remote's utterance heard on the hub and answered by the house agent, shown on the remote's screen (`remote-voice.hear`). |

Each plugin kept the name it had in core, so a hub that had it installed keeps its records, settings and data
folder (`<data>/plugin-data/agents/memory.db` among them) when the assistant's copy replaces it.

The mote's firmware still shows Rookie (`firmware/mote`, built from this repository's `plugins/agents/shell/rookie.js` by
`firmware/mote/scripts/gen_rookie.js`) until it is reflashed without it.

## What it needs from core

Only core's public surface: caps at the hub, and the plugin library (`hub/rook_hub/library.py`, docs/plugins.md).

- **Caps**: `agent.skill` (agent-runs: a skill a plugin declares, else a knowledge page of kind skill), the
  engine `agents-claude-code.turn` and its progress stream `agents-claude-code.progress` on a worker with
  Claude Code, `token.create` and `token.revoke` (each turn's door token), `setting.set`, `job.create`,
  `knowledge.get`, and whatever a turn's agent calls through the door.
- **Plugin library**: settings (`plugin.setting`, `where="person"` for each person's own), skills
  (`plugin.skill`) and skills carried on a turn (`plugin.carry`), `plugin.on_load`, records of its own types,
  `call.later` (one turn at a time), streams it opens at the hub, `call.has_users` and `call.install_facts`
  (first-run setup).
- **Site**: the shell part of a plugin's site section (`site.shell` in plugin.json): its files are loaded on every
  page for a signed-in person, at versioned addresses, with two places to draw in, `#work` and `#shell-dock`, and
  `rookShell.held()` for reads that wait. A settings section (`site.settings`).
- **Bots**: Discord and Telegram answer a linked person's direct message through `agent.chat.send` when their
  setting `chat_agent` names an agent; it is blank by default. Set it to `house` for the house agent to answer.
- **Huddles**: a role mention goes to `agent.chat.send`; with the assistant installed, `@house` reaches the house
  agent.

Core does not import from Rookie, does not ship it in `hub/rook_hub/defaults/`, and its tests do not need it.

## Installing it

From the folders in a checkout of this repository on the hub's machine, as any plugin is installed (PL4): by an agent through
MCP, or on Settings > Plugins. In this order:

```
call worker=hub cap=plugin.install args={path: "<rookie checkout>/plugins/agents"}
call worker=hub cap=plugin.install args={path: "<rookie checkout>/plugins/attention"}
call worker=hub cap=plugin.install args={path: "<rookie checkout>/plugins/speech"}
call worker=hub cap=plugin.install args={path: "<rookie checkout>/plugins/remote-voice"}
```

Then:

- **Its engine**: the house agent thinks with Claude Code on a worker (`agents-claude-code.turn`), so one
  worker's machine needs Claude Code installed and signed in (`claude` on its PATH, or its path in that worker's
  config as `agents-claude-code.claude`). With several such workers, name one:
  `setting.set {plugin: agents, key: worker, value: <moniker>}`. A model served elsewhere is set in the same
  worker config section (`endpoint`, `endpoint_key`, `model`), as README.md's agent runs use it.
- **Talk to it**: `call worker=hub cap=agent.chat.send args={agent: house, text: "..."}` answers with its reply;
  `agent.chat.read` reads your conversation with it, kept for good. The site has the dock beside every page. A
  job whose call is `agent.chat.send` wakes it on a schedule or an event.
- **First-run setup**: the agents plugin's first load decides whether the hub is in setup: on a hub with no
  person yet it is, and the site opens on the house agent's walk-through; on a hub that has people (a core
  install's setup page made the first one) setup counts as done. `agent.setup {done: false}` starts the
  walk-through on such a hub.
- **Voice**: `setting.set {plugin: speech, key: engine, value: <voice server address>}` (or Settings > Voice).
  The dock then has a mic. Browsers allow it only on https or localhost.
- **The bots**: `setting.set {plugin: telegram, key: chat_agent, value: house}`, and the same for `discord`.

A hub that should have no assistant: leave these out. Core has no uninstall, so on a hub that already has them
they stay until someone removes them by hand.

## Upgrading a hub that has the house agent

A hub made before this split (the live hub) has `agents` 0.7.1, `attention`, `speech` and `remote-voice`
installed as core's defaults, and `agent-runs` 0.1.0. Core's start (`install_defaults`) only adds and updates
core's own plugins, so updating the hub's code leaves the assistant's four installed and loaded, as they were.

`agent.skill` moved from the old `agents` plugin into core's `agent-runs` (0.2.0), and two plugins declaring one
cap is refused. So while the old `agents` 0.7.1 is installed, the hub's start refuses `agent-runs` 0.2.0 and logs
`Plugin agent-runs 0.2.0 was not installed: Cap agent.skill is already served by plugin agents.`; `agent-runs`
0.1.0 stays and loads, the old `agents` keeps serving `agent.skill`, and every other plugin loads. Nothing
breaks. Once `agents` 0.8.0 (this folder's, which does not declare `agent.skill`) replaces it, the next start
installs `agent-runs` 0.2.0, which serves it. `tests/test_assistant_plugins.py` walks this.

The steps, in order, for a hub that has the old built-in copies (nothing here has been run on a live hub):

1. Back up the hub: `python -m rook_hub backup --data <data> --vault-key <key> --to <file>` (README.md).
2. Update the hub's code to this commit and restart the hub. Check: `plugin.list` shows every plugin as before,
   `agent-runs` 0.1.0 and `agents` 0.7.1; the hub's log has the line above.
3. Discord and Telegram: `chat_agent` now defaults to blank. If this hub never set it, set it, or linked people's
   direct messages stop reaching the house agent:
   `setting.set {plugin: discord, key: chat_agent, value: house}` and the same for `telegram`.
4. Install Rookie from a checkout of this repository, as above: `agents`, `attention`, `speech`, `remote-voice`.
   Each replaces the installed copy of the same name in place; its records, settings and data folder stay.
   `attention`, `speech` and `remote-voice` are the same versions and files as before. From here until step 5,
   `agent.skill` is not served.
5. Restart the hub once more (or `plugin.install {path: "<checkout>/hub/rook_hub/defaults/agent-runs"}`): it
   installs `agent-runs` 0.2.0. Check: `plugin.list` shows `agent-runs` 0.2.0 and `agents` 0.8.0;
   `agent.skill {name: first-run}` answers; `agent.chat.send {agent: house, text: "hello"}` answers.

## Tests

The tests start real Rook hubs and use Rook's own test helpers, so they need a Rook checkout at a version without
the house agent in core (Rook's split/assistant-out branch or later):

```
ROOK_CHECKOUT=/path/to/rook pytest
```

Without ROOK_CHECKOUT they look for a `rook` folder beside this one.

## History

These plugins were built inside Rook (hub/rook_hub/defaults/agents and the others) until 18 December 2026. This
repository's history starts where they moved out; their earlier history is in Bake-Ware/rook.
