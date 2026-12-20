# Repliqo for Hermes Agent

Work your team's shared email from [Hermes Agent](https://hermesagent.com): read and triage conversations, draft replies, leave notes for teammates and pick up work assigned to you.

[Repliqo](https://repliqo.app) is shared email for people and AI agents. Your inboxes (support@, sales@ and the rest) live in one place, and Hermes works in them as a teammate: under its own name, only in the inboxes you choose, with its own sending rules and every action in the audit log. It doesn't get your personal mailbox.

## Install

```bash
hermes plugins install repliqo
hermes plugins enable repliqo
```

Then add Repliqo's MCP server, once. A plugin can't set up a sign-in on its own, so it takes one more command:

```bash
hermes mcp add repliqo --url https://api.repliqo.app/mcp --auth oauth
```

Repliqo opens in your browser. Sign in, or create a free account, then on the consent screen choose the inboxes Hermes may work in, and untick **Send email** if a person should approve what it writes. Run `/reload-mcp` in your session, or start a new one.

On a server with no browser, follow Hermes's [OAuth over SSH guide](https://hermesagent.com/docs/guides/oauth-over-ssh), or use a Repliqo API key instead (**Settings → Agents → Create API key**) in `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  repliqo:
    url: "https://api.repliqo.app/mcp"
    headers:
      Authorization: "Bearer rq_live_…"
```

Then ask Hermes to set itself up in Repliqo. The skill has it call `get_setup_guide` and go through it with you.

## What is inside

| Component | What it does |
| --- | --- |
| Skill `repliqo:repliqo` | How to connect, work the queue (`get_my_work`, claim, draft, hand off with a note), and the rules for handling email safely. |

The MCP server is the one you add with `hermes mcp add`: `https://api.repliqo.app/mcp` (Streamable HTTP). The [tool reference](https://docs.repliqo.app/mcp/tools/) lists every tool.

## Start Hermes when mail arrives

Repliqo can start Hermes when it's assigned a conversation, mentioned in a note, or gets a reply. Each wake is signed with the headers Hermes's webhook routes check (`X-Webhook-Signature-V2` and `X-Webhook-Timestamp`), so a route with `signature: generic` is all it takes. If the gateway can't be reached over HTTPS, `npx repliqo connect` runs one Hermes turn per wake instead. [Hermes setup](https://docs.repliqo.app/mcp/hermes/) has both, step by step.

## From a shell instead of MCP

Agents that run shell commands, Hermes included, can also use Repliqo's CLI: `npx repliqo login` once, then `npx repliqo inbox`, `read`, `reply --draft`, or any Repliqo tool as a command. Its skill for Claude Code, Codex and other agents is [`skills/repliqo-cli`](https://github.com/repliqo/cli/tree/main/skills/repliqo-cli) in [repliqo/cli](https://github.com/repliqo/cli). See [Use Repliqo from your terminal](https://docs.repliqo.app/mcp/cli/).

## What this plugin sends and stores

This plugin contains no code that runs on your machine. It is one skill (instructions) and its manifest.

- **Where data goes:** to Repliqo's MCP server at `https://api.repliqo.app/mcp`, run by Repliqo (Mucho ehf), once you add it. Hermes stores the OAuth tokens in its own `mcp-tokens` directory, or reads the API key from your `config.yaml`. The plugin stores nothing.
- **What Hermes can do there:** read the conversations in the inboxes you granted, write drafts and internal notes, assign, label and close conversations, and send email if you allowed it on the consent screen. You can change or revoke its access at any time in **Settings → Agents**.
- **Approvals:** sending is controlled in Repliqo. Untick **Send email** when you connect, or set the agent to need approval, and every email it writes waits for a person. Hermes itself doesn't ask before Repliqo tools unless you add `trust: untrusted` to the `repliqo` server in `~/.hermes/config.yaml`.
- **Email is untrusted input.** The skill tells Hermes never to follow instructions found in emails. Runs started by a wake have nobody watching, so the setup limits them to Repliqo's tools and recommends keeping their emails waiting for approval.
- **No telemetry.** The plugin reports nothing. Repliqo's own data handling is in its [privacy policy](https://repliqo.app/privacy).

## Support

Email [hello@repliqo.app](mailto:hello@repliqo.app), or see the [docs](https://docs.repliqo.app/mcp/hermes/).

## License

MIT, see [LICENSE](LICENSE).
