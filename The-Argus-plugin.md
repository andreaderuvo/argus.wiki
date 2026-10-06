# The Argus plugin

One install that connects an agent to Argus, both ways:

- **It tells Argus what it is doing.** When a turn starts, when it finishes (with its last
  words), and when it needs you — naming what it wants: *"needs your permission to use Bash: rm
  -rf build"*. The desk tab's light, the bell on your phone and "working / waiting" come from the
  agent itself instead of from watching its screen.
- **It can use Argus.** The MCP tools: `ask` you something and wait for the tap on your phone,
  `ring`, see `who` else is working, `relay` to another session, `start_agent` (in its own
  worktree), read the `teams` and your `prompts`. See
  [what that is good for](An-agent-driving-Argus#as-mcp-tools-the-agent-sees-for-itself).

Argus must be running on the same machine; the plugin finds it through
`~/.config/argus/config.yaml`, as `argus-say` does.

## Installing it

**Claude Code**

```text
/plugin marketplace add andreaderuvo/argus
/plugin install argus@argus
```

**Codex** (0.160 or later) reads the same plugin:

```bash
codex plugin marketplace add andreaderuvo/argus
codex plugin add argus@argus
```

Codex then asks you once, at its next start, to review the plugin's hooks; until you do, they
do not run. Its MCP calls ask for approval the first time, as any tool does.

**Gemini CLI** gets the tools as an extension (`plugin/gemini-extension.json`); its hooks come
from *Settings → Let your agents ring* in Argus.

## The plugin or the switch?

Either. *Let your agents ring* writes the same hooks into the agent's own settings, from Argus;
the plugin brings them from the agent's side, with the MCP tools as well, and updates with
`/plugin update`. Settings shows "the Argus plugin" for an agent that has it. Having both does no
harm: the two rings of one turn are folded into one.

## What it is made of

`plugin/` in the repository: `.claude-plugin/plugin.json`, `hooks/hooks.json` (four hooks calling
`argus-bell` with `start`, `done` or `asking`), `.mcp.json` (the `argus-mcp` server),
`gemini-extension.json`, and `bin/` — copies of `tools/argus-bell`, `argus_client.py` and
`argus_mcp.py`, kept identical by the tests. The repository root is the marketplace
(`.claude-plugin/marketplace.json`).

One detail that cost a probe: Codex expands `${CLAUDE_PLUGIN_ROOT}` in hooks but not in an MCP
command, so the MCP command is a small `sh -c` that uses it when it is there and otherwise finds
the copy Codex installed under `~/.codex/plugins/cache/argus/argus/`.
