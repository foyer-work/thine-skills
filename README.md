# Thine for AI agents

Turn a conversation into a product brief, find the exact words behind a decision, or review what you promised this week. These skills read your [Thine](https://www.thine.com/) notes and transcripts through the official Thine MCP server.

## Get started

1. Record an in-person conversation in Thine on your iPhone. Use the same Thine account to connect. Any Thine plan works for your last 7 days. [Thine Intelligence](https://www.thine.com/mcp) adds full history, speaker names and to-dos.
2. On the web, [add Thine to Claude](https://claude.ai/plugins/id/plugin_01HSb3JR8VT2B6KEayomqFJA) or [connect Thine in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0ead85a15481919122778e6bbbdff7). For a custom connection, add `https://mcp.thine.com/mcp` as a remote Streamable HTTP server named `thine` in your agent. Sign in to Thine and approve read access. [See setup for your agent](https://www.thine.com/mcp).
3. Install all four skills or pick one, following the steps on [skills.sh](https://skills.sh/foyer-work/thine-skills).

The installer adds instructions. You connect your own Thine account separately. If your agent already discovers Thine's built-in skills, you can use those directly.

## Try it

| Skill | Example |
| --- | --- |
| [Meeting follow-ups](skills/thine-meeting-follow-ups/SKILL.md) | What did I promise at yesterday's planning meeting? Include the owner and deadline for each item. |
| [Find a quote](skills/thine-find-what-was-said/SKILL.md) | Find the exact words the customer used about the trial. When did they say it? |
| [Weekly review](skills/thine-weekly-review/SKILL.md) | Which decisions changed this week, and what is still open? |
| [Use my context](skills/thine-use-my-context/SKILL.md) | Prepare me for tomorrow's review using my last two conversations with the team. |

## Claude Code

This repository is also a Claude plugin with the four skills, two commands and the Thine server. To try it from a local copy, follow [Claude's steps for testing a plugin locally](https://code.claude.com/docs/en/plugins/create#develop-without-a-marketplace).

Run `/mcp`, choose Thine, then sign in and approve read access. The plugin runs no code on your computer. It connects only to `https://mcp.thine.com/mcp`.

## Kiro

[Add Thine to Kiro](https://kiro.dev/launch/mcp/add?name=thine&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.thine.com%2Fmcp%22%7D)

Review the server URL, accept the installation, then sign in to Thine and approve read access. If the link does not open Kiro, add this to Kiro's MCP settings.

```json
{
  "mcpServers": {
    "thine": {
      "url": "https://mcp.thine.com/mcp"
    }
  }
}
```

## Cline

In Cline, open MCP Servers and add a remote Streamable HTTP server named `thine` at `https://mcp.thine.com/mcp`. With the Cline CLI, run the following command and confirm the server details.

```sh
cline mcp install thine --transport http https://mcp.thine.com/mcp
```

Sign in with your Thine account when prompted. The server runs on Thine's infrastructure. You don't need a local server or API key. Try asking Cline to find an agreed requirement in a recent customer conversation and quote the source before changing code.

## Hermes Agent

With Hermes 1.0 or later, install the four skills and the server together, then sign in to Thine and approve read access.

```sh
hermes plugins install foyer-work/thine-skills --enable
hermes mcp login thine
```

## Cursor

This repository is a single Cursor plugin. It includes the remote server configuration, four skills and two commands. For manual setup, add the `thine` entry shown under [Kiro](#kiro) to your Cursor MCP settings, then install the skills for Cursor from [skills.sh](https://skills.sh/foyer-work/thine-skills). For manual command installation, copy the two Markdown files from [commands](commands) to your project's `.cursor/commands/` folder.

- `/thine-spec` drafts requirements and separates decisions from suggestions.
- `/thine-check` reviews an implementation against what people agreed.

## Privacy and troubleshooting

The server reads data from the account you authorize. It cannot record audio, edit notes or send messages. Your agent may receive other people's words. Connect only to agents you trust, and review excerpts before sharing them. Never put tokens, transcripts or private meeting notes in this repository or an issue.

If your agent cannot find a meeting, confirm that you connected the same account you used to record it. Try the date and a short search term. Without Thine Intelligence, only your last 7 days are available. Some older Lifetime plans include full history. If sign-in fails, reconnect through your agent's settings.

[Privacy policy](https://www.thine.com/privacy-policy) · [Support](mailto:support@thine.com)

## License

The skills, commands, configuration and documentation in this repository are available under the [MIT License](LICENSE). Thine retains all rights to its name, logo and brand assets, including all logos in `assets/`. This license excludes Thine’s backend and user data.
