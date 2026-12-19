# Global directives

[Global-Directives.md](Global-Directives.md) is the common instruction source for Codex, Claude Code, and Antigravity (Gemini). Maintain shared policy once. Keep tool-specific guidance in the source under **Tool-specific rules**. Every installation receives the same file.

## Installation

| Tool | Destination |
| --- | --- |
| Codex | `AGENTS.md` inside the configured Codex home directory; the default is `~/.codex`, overridden by `CODEX_HOME`. |
| Claude Code | The user-level `CLAUDE.md`; the default location is `~/.claude/CLAUDE.md`. |
| Antigravity (Gemini) | `~/.gemini/config/AGENTS.md` |

The `~` notation means the current account's home directory; resolve paths using the host shell and active tool configuration. Consult the official [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [Claude Code instruction locations](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files) for custom setups.

1. Use the approved commit on `main`. Compare the source file byte for byte with that commit. Keep the file self-contained and within the [Antigravity rules limit](https://antigravity.google/docs/rules/) of 24,000 bytes after include expansion.
2. Before replacing any file, compare all existing destinations with the previous installation. Review unexpected differences and back up the originals. Keep project guidance in project files and host settings in local configuration.
3. With operator approval, copy the same source bytes to every applicable destination. Do not append local policy or import another tool's instructions.
4. Compare each entire installed file with the committed source. Report any missing file or mismatch. Check for competing global rules, including [Codex overrides](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and additional [Antigravity rules](https://antigravity.google/docs/rules/). Confirm active instructions in fresh sessions.

## Optional enforcement

The package contains directives and installation guidance. Safety hooks, deletion helpers, and configuration skills require separate installation and validation for the selected tool and host. Loading instruction files does not install hooks or establish enforcement. [Claude Code guidance and enforcement](https://code.claude.com/docs/en/memory#claude-md-vs-auto-memory)

Recursive deletion requires a configured mechanism verified to send targets to Recycle Bin or Trash. Without that capability, stop recursive deletion and report the missing capability. The deletion restrictions and auto-memory ban still apply without installed hooks.

Keep local helper paths and hook bindings in host configuration, and keep project-specific review workflows in project guidance. The directives cover sending material to the approved model providers as part of the workflow; the directives grant no publication permission.
