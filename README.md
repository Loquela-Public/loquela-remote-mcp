# Loquela Remote MCP server

Private speech-to-text for AI assistants and agents: English plus 24 European languages, with speaker labels and word timings.

[![Loquela Remote MCP connector](https://glama.ai/mcp/connectors/io.github.koaque/loquela-remote/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.koaque/loquela-remote)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/koaque/loquela-remote-mcp)

This repository holds the connection details for [Loquela Remote](https://api.getloquela.com), a hosted MCP server made by Praxis Dynamics LLC. There is nothing to install or build here: the server runs at the address below, and its code is not public. Loquela Remote is a paid service (monthly plans or prepaid minutes) in open beta for customers in the United States.

## Server

| | |
|---|---|
| URL | `https://api.getloquela.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth in clients with a Connect button (Claude, ChatGPT), or an API key sent as `Authorization: Bearer lqr_...` in clients that take headers. Create keys on your [account page](https://api.getloquela.com/account). |
| Official MCP Registry | `io.github.koaque/loquela-remote` |

## Set it up

### Claude and ChatGPT

Add a custom connector with the URL above and press Connect. You sign in to Loquela Remote and approve access; no key is copied. In ChatGPT this needs developer mode for connectors.

### Claude Code

```bash
claude mcp add --transport http loquela https://api.getloquela.com/mcp \
  --header "Authorization: Bearer lqr_..."
```

Leave out `--header` to sign in to Loquela Remote when Claude Code connects.

### Cursor

`.cursor/mcp.json` in your project, or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "loquela": {
      "url": "https://api.getloquela.com/mcp",
      "headers": { "Authorization": "Bearer lqr_..." }
    }
  }
}
```

### VS Code

`.vscode/mcp.json`. VS Code asks for the key once and stores it, so it stays out of the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "loquela-api-key",
      "description": "Loquela Remote API key",
      "password": true
    }
  ],
  "servers": {
    "loquela": {
      "type": "http",
      "url": "https://api.getloquela.com/mcp",
      "headers": { "Authorization": "Bearer ${input:loquela-api-key}" }
    }
  }
}
```

### Codex

```bash
export LOQUELA_API_KEY=lqr_...
codex mcp add loquela --url https://api.getloquela.com/mcp --bearer-token-env-var LOQUELA_API_KEY
```

### Gemini CLI

```bash
gemini extensions install https://github.com/loquela-public/loquela-remote-mcp
```

Gemini CLI signs you in through your browser the first time it connects. The extension is [`gemini-extension.json`](gemini-extension.json).

### Hermes Agent

Add to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  loquela-remote:
    url: https://api.getloquela.com/mcp
    auth: oauth
```

Then run `hermes mcp login loquela-remote` and start a new session.

### OpenClaw

Add the server to your OpenClaw config:

```json
{
  "mcp": {
    "servers": {
      "loquela-remote": {
        "url": "https://api.getloquela.com/mcp",
        "transport": "streamable-http",
        "auth": "oauth"
      }
    }
  }
}
```

Then run `openclaw mcp login loquela-remote` while the Gateway runs.

### Antigravity

Install this repository as a plugin:

```bash
agy plugin install https://github.com/Loquela-Public/loquela-remote-mcp
```

Or add the server to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "loquela": {
      "serverUrl": "https://api.getloquela.com/mcp"
    }
  }
}
```

Antigravity signs you in to Loquela Remote through your browser the first time it connects. In the Antigravity App, use **Authenticate** next to the server under Customizations, Installed, MCP Servers.

### Other clients

Any client that speaks Streamable HTTP and can send an `Authorization` header works. [`.mcp.json`](.mcp.json) in this repository has the server entry. The repository is also a Claude Code plugin ([`.claude-plugin/plugin.json`](.claude-plugin/plugin.json)), an Antigravity plugin ([`.antigravity-plugin/plugin.json`](.antigravity-plugin/plugin.json), [`mcp_config.json`](mcp_config.json)) and an [Agent Plugins](https://agent-plugins.org) package ([`plugin.json`](plugin.json), [`mcp.json`](mcp.json)).

## Tools

A hosted MCP server cannot read files on your computer, so audio reaches it in one of three ways.

| Tool | Use it for |
|---|---|
| `transcribe_url` | Audio or video at a public https link. It is fetched once, transcribed in memory and discarded. |
| `create_upload_link` | A one-time upload link, valid for 15 minutes. An agent with a shell uploads with `curl -T file.m4a "<link>"`; a person can open the link and choose a file. |
| `transcribe_upload` | Transcribes what was sent to an upload link. The upload is erased afterwards, or after 15 minutes if unused. |
| `transcribe_audio` | Short clips sent inline as base64 (up to 8 MB). |
| `get_usage` | Minutes left on your plan and prepaid balance. |

The transcribe tools take `word_timestamps` (per-word times), `speakers` (speaker labels, `Speaker A: ...`) and `written_numbers` (numbers as digits unless set to `false`). Files up to 100 MB and 3 hours.

Full reference: [MCP docs](https://docs.getloquela.com/remote/mcp).

## Tool reference

How each tool reads or changes your account, for clients and directories that ask apps to classify their tools.

| Tool | Class | Inputs | Returns | Side effects |
|---|---|---|---|---|
| `transcribe_url` | Write | `url` (public https link), `word_timestamps`, `speakers`, `written_numbers` | Transcript text (one line per speaker turn with `speakers`), or JSON with `text`, `duration_seconds`, `partial`, `speaker_labels` and `words` when `word_timestamps` is true | Downloads the file once and uses the account's minutes for the audio transcribed |
| `transcribe_audio` | Write | `audio_base64` (up to 8 MB; a `data:` URL also works), same options | Same as `transcribe_url` | Uses the account's minutes |
| `create_upload_link` | Write | none | `upload_id`, `upload_url`, `expires_at`, `how_to_upload` | Creates a one-time upload link valid for 15 minutes; up to 5 open at once; uses no minutes |
| `transcribe_upload` | Write | `upload_id`, same options | Same as `transcribe_url` | Uses the account's minutes and erases the upload |
| `get_usage` | Read | none | JSON with the plan, plan minutes used this period, prepaid minutes left and when they expire | None |

- **Money:** no tool buys a plan or minutes, sends anything to anyone, or shares data. Transcription spends minutes the account already has. If the account owner has turned on automatic top-up, a transcription that takes the balance below their chosen threshold leads to a top-up charge to their saved card, for the amount they set, through Stripe.
- **Charging:** only audio that was transcribed is charged. A request that fails, times out or is cancelled uses no minutes, and its error says so.
- **Status:** each transcription is one call that returns the transcript or an error; nothing is queued for later. A partial result says `[Part of the audio could not be transcribed.]` (or `partial: true` in JSON).
- **Limits:** up to 100 MB and 3 hours per file. MCP messages per minute and transcriptions at a time depend on the plan: pay as you go and Starter 30 and 2, Pro 60 and 4, Business 120 and 8.
- **Errors:** every error message ends with `Help:` and a link to its entry in the [error reference](https://docs.getloquela.com/remote/errors). The common ones: `invalid_api_key` (not signed in), `insufficient_quota` (no minutes left), `concurrency_limit` and `rate_limit_exceeded` (too many at once or in a minute; the message says when to retry), `server_busy` (retry shortly), `download_failed`, `file_too_large`, `audio_too_long`, `unsupported_format`, `invalid_audio`, `upload_pending`, `upload_link_expired`, `too_many_upload_links`.

## Languages

English, plus Bulgarian, Croatian, Czech, Danish, Dutch, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish and Ukrainian. One language per recording. English works from the start; turn the others on under **Languages** on your account page, and the MCP tools then use your account's default language.

## Your audio

Audio is processed in memory on hardware we own in North Carolina and erased when the text is back. It is not stored and not used for training, and no other AI company is in the path. Details: [How your audio is handled](https://api.getloquela.com/privacy-design).

## Pricing and availability

Monthly plans or pay-as-you-go minutes, counted by the second; speaker labels cost nothing extra. Current prices: [api.getloquela.com/pricing](https://api.getloquela.com/pricing). Open beta, for customers in the United States.

## Staying safe

The only Loquela Remote MCP server is `https://api.getloquela.com/mcp`. There is no package to install. Anything that calls itself Loquela and asks you to install something is not us.

## Links

- Website: https://api.getloquela.com
- Docs: https://docs.getloquela.com/remote
- Status: https://www.getloquela.com/status
- Privacy: https://api.getloquela.com/legal/privacy
- Terms: https://api.getloquela.com/legal/terms
- Support: https://www.getloquela.com/support

Also listed on the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.koaque/loquela-remote), [Glama](https://glama.ai/mcp/connectors/io.github.koaque/loquela-remote), [MCPize](https://mcpize.com/mcp/loquela-remote) and [mcpservers.org](https://mcpservers.org/servers/koaque/loquela-remote-mcp). The same transcription is on [Apify](https://apify.com/loquela/speech-to-text) and [RapidAPI](https://rapidapi.com/JackKochen/api/loquela-remote1), billed there.

## About this repository

Connection details only. The configuration snippets and JSON files here may be copied and used freely. Loquela Remote itself is a paid, closed-source service by Praxis Dynamics LLC.
