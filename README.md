# Neattrim MCP

<img src="logo/neattrim-128.png" alt="Neattrim logo" width="64" align="right">

Neattrim gives your AI assistant video, audio and image tools: trim, compress, convert, subtitle, transcribe,
translate and clean up recordings. Jobs run on Neattrim's servers.

This repository holds the public connection files for the hosted Neattrim MCP servers (registry entries, a Claude
Code plugin, a Gemini CLI extension and the logo). The servers themselves are hosted; there is nothing to install.

- Website: https://neattrim.com
- MCP documentation: https://neattrim.com/docs/mcp
- Guide for non-developers: https://neattrim.com/assistants
- Support: https://neattrim.com/contact
- Privacy: https://neattrim.com/privacy

## Servers

| Server | Address | Tools | Sign-in |
|---|---|---|---|
| Core | `https://api.neattrim.com/mcp` | 31: trim, compress, convert, edit video, GIF, meme, audio, image, background removal, passport photo, subtitles, transcription, translation, notes, clean-up, podcast, smart edit, shorts, reframe, plus jobs, uploads and library | OAuth 2.1 |
| Generate | `https://api.neattrim.com/generate/mcp` | 12: voices, text to speech, dubbing, text to video, reels, plus jobs, uploads and library | OAuth 2.1 |
| Full | `https://api.neattrim.com/full/mcp` | 36: core plus generate | OAuth 2.1 or API key |

Transport: Streamable HTTP. `initialize` and `tools/list` answer without sign-in; tool calls need a Neattrim account
(free accounts included, within the monthly allowance). Use the core server unless you want voice and video
generation.

## Connect

**Claude (claude.ai, Desktop):** Settings, Connectors, Add custom connector, URL `https://api.neattrim.com/mcp`.

**Claude Code:**

```sh
claude mcp add --transport http neattrim https://api.neattrim.com/mcp
```

or install this repository as a plugin:

```sh
/plugin marketplace add neattrim/mcp
/plugin install neattrim@neattrim
```

**Cursor, VS Code, Windsurf and other clients:**

```json
{
  "mcpServers": {
    "neattrim": { "type": "http", "url": "https://api.neattrim.com/mcp" }
  }
}
```

**Gemini CLI:**

```sh
gemini extensions install https://github.com/neattrim/mcp
```

**ChatGPT and API-key clients:** use `https://api.neattrim.com/full/mcp`.

## Example prompts

1. "What can Neattrim do, and how much of my allowance is left?"
2. "Compress https://example.com/clip.mp4 to under 25 MB."
3. "Trim this video from 0:05 to 0:12 and make a GIF of it."
4. "Transcribe this podcast episode and give me SRT subtitles."
5. "Translate these subtitles into Spanish and French."
6. "Remove the background from this product photo."
7. "Cut this interview into three vertical shorts with captions."

## Where it runs

Every tool on the hosted servers runs on Neattrim's servers. A file you give the assistant is uploaded, processed and
returned as a download link; uploads and results are deleted after 24 hours unless you keep them in your library.

## Registry entries

`servers/*.server.json` are the entries published to the official MCP Registry under the `com.neattrim` namespace.

## License

The files in this repository are MIT licensed. The Neattrim service has its own terms: https://neattrim.com/terms
