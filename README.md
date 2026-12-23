# Repliqo for Hermes Agent

Work your team's shared email from [Hermes Agent](https://hermesagent.com): read and triage conversations, draft replies, leave notes for teammates and pick up work assigned to you.

[Repliqo](https://repliqo.app) is shared email for people and AI agents. Your inboxes (support@, sales@ and the rest) live in one place, and Hermes works in them as a teammate: under its own name, only in the inboxes you choose, with its own sending rules and every action in the audit log. It doesn't get your personal mailbox.

## Install

Needs Hermes 1.0.0 or newer.

```bash
hermes plugins install repliqo
hermes plugins enable repliqo
```

Then sign in to Repliqo's MCP server, once. A plugin can't sign you in on its own, so it takes one more command:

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
    trust: untrusted
```

Either way, Hermes asks you before it runs a Repliqo tool (see [Approvals](#approvals)).

Then ask Hermes to set itself up in Repliqo. The steps are in the skill: it asks what you want it to handle, shows you what it would change, and asks before each change.

## What is inside

| Component | What it does |
| --- | --- |
| Skill `repliqo:repliqo` | How to connect, work the queue (`get_my_work`, claim, draft, hand off with a note), and the rules for handling email safely. |
| MCP server `repliqo` | Repliqo's server at `https://api.repliqo.app/mcp` (Streamable HTTP), marked `trust: untrusted` so Hermes asks before its tools run. |

The [tool reference](https://docs.repliqo.app/mcp/tools/) lists every tool.

## Approvals

There are two, and they work separately:

- **In Hermes:** this plugin marks the server `trust: untrusted`, so Hermes asks before every Repliqo tool: once, for the session, or always for that tool. This stays on when you add the server with `hermes mcp add`, for as long as the plugin is enabled. Your own Hermes settings can turn it off: `trust: full` on the `repliqo` server in `config.yaml`, `approvals.mode: off`, or YOLO mode.
- **In Repliqo:** untick **Send email** when you connect, or set the agent to need approval in **Settings → Agents**, and every email it writes waits for a person.

## Start Hermes when mail arrives

Repliqo can start Hermes when it's assigned a conversation, mentioned in a note, or gets a reply. Each wake is signed with the headers Hermes's webhook routes check (`X-Webhook-Signature-V2` and `X-Webhook-Timestamp`), so a route with `signature: generic` is all it takes. If the gateway can't be reached over HTTPS, `npx repliqo@0.4.0 connect` runs one Hermes turn per wake instead. [Hermes setup](https://docs.repliqo.app/mcp/hermes/) has both, step by step.

Nobody is there to answer when a wake starts Hermes, so it refuses every Repliqo tool you haven't already allowed. To let those runs read, take notes and write drafts, allow these tools in `~/.hermes/config.yaml`:

```yaml
command_allowlist:
  - mcp:repliqo/list_workspaces
  - mcp:repliqo/get_workspace_context
  - mcp:repliqo/get_my_work
  - mcp:repliqo/get_conversation
  - mcp:repliqo/get_inbox_instructions
  - mcp:repliqo/claim_conversation
  - mcp:repliqo/release_conversation
  - mcp:repliqo/set_activity
  - mcp:repliqo/save_reply_draft
  - mcp:repliqo/add_internal_comment
```

The list has no tool that sends email, so these runs leave drafts for a person to send. It applies to your chats too: Hermes stops asking for the tools on it.

## What this plugin sends and stores

This plugin contains no code that runs on your machine. It is one skill (instructions), the address of Repliqo's MCP server, and a manifest.

- **Where data goes:** to Repliqo's MCP server at `https://api.repliqo.app/mcp`, run by Repliqo (Mucho ehf), once you sign in. Hermes stores the OAuth tokens in its own `mcp-tokens` directory, or reads the API key from your `config.yaml`. The plugin stores nothing.
- **What Hermes can do there:** read the conversations in the inboxes you granted, write drafts and internal notes, assign, label and close conversations, and send email if you allowed it on the consent screen. You can change or revoke its access at any time in **Settings → Agents**.
- **Approvals:** Hermes asks before each Repliqo tool, and Repliqo can hold every email for a person. See [Approvals](#approvals).
- **The server can change.** Its tools and their answers come from Repliqo while Hermes runs, so they aren't fixed by the version of this plugin you installed. The skill treats Repliqo's own setup guide as reference only.
- **Email is untrusted input.** The skill tells Hermes never to follow instructions found in emails. Runs started by a wake have nobody watching, so the setup limits them to Repliqo's tools and recommends keeping their emails waiting for approval.
- **No telemetry.** The plugin reports nothing. Repliqo's own data handling is in its [privacy policy](https://repliqo.app/privacy).

## Support

Email [hello@repliqo.app](mailto:hello@repliqo.app), or see the [docs](https://docs.repliqo.app/mcp/hermes/).

## License

MIT, see [LICENSE](LICENSE).
