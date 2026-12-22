# Optional workflow with Suno MCP

[中文](suno-mcp.zh-CN.md) · [Songwriter skill](../agents/skills/suno-v6-songwriter/SKILL.md) · [Model router](model-router.md)

**Start with the draft.** The cookbook's Markdown skill uses local references to write prompts and lyrics without connecting to Suno. You can paste them into Suno yourself. If you want a connected assistant to perform an action, review the draft and copy only the approved fields into a separate conversation with [Suno's official MCP connector](https://suno.com/mcp).

## Before connecting

Suno's [MCP overview](https://help.suno.com/en/articles/14551361) and [FAQ](https://help.suno.com/en/articles/14486145) describe the following capabilities and limits, reviewed 2026-12-22.

- **Access.** All Suno plans including Free can connect. Some features require a paid plan. Your assistant may have its own connector restrictions.
- **Account effects.** A connected assistant can work with songs, audio, MIDI, stems, playlists and visibility settings. New songs are saved in your Suno Library. Decide what the assistant may read or change before asking it to act.
- **Cost.** Generation spends your Suno credits. Suno lists [10 credits for a standard pair of v6.1 songs](https://suno.com/v6.1). Max Mode and visual inputs can increase the cost. Check the actual operation and price before confirming.
- **Materials.** Use only your original or licensed material and get consent for private recordings. Share the minimum excerpt needed. Skip commercial recordings, unauthorized samples and voice impersonation. See [source safety](safety-and-copyright.md).

## Connect separately

1. Follow [Suno's setup instructions](https://help.suno.com/en/articles/14551425) for your client. In ChatGPT, install the Suno plugin from the official listing. For a client that supports custom MCP servers, the official endpoint is `https://api.suno.com/mcp`.
2. Sign in to Suno through the connection flow. Check the account and permissions before approving. No API key is required. Keep credentials, session data and sign-in codes out of prompts.
3. Check the controls available in your client. The [Create model list](https://help.suno.com/en/articles/13924737) describes the Suno product. A connector might expose fewer choices. If a required model, price or action cannot be confirmed, use Suno's own interface.

## Try a text-only handoff

These are `official-informed` examples for a separate connected chat. They have not been run. They describe the scope you want, and the client's permission controls still matter.

### 1. Review a plan without generating

```text
Prepare a proposal only. Do not call any tool, read my Library, upload,
generate, spend credits or change settings. Flag any unknowns.

Goal: a short original Mandarin indie-pop chorus.
Style: 86 BPM, muted guitar, brushed drums, clear low alto.
Exclude: choir, EDM drop.
Lyrics:
[Chorus]
我留了一盏灯
照着空空的站台
末班车开走以后
月亮替你走过来

Use only these words. List the proposed model, action, expected credit
cost if known and exactly what would be saved. Then wait.
```

For Free, choose `v6-mini` in Create. For paid plans, try `v6.1` for the lyric cues. Keep the draft if that choice is unavailable in the connector.

### 2. Authorize one generation only if the plan fits

The example below sets a **10-credit ceiling**. Adjust it to your own budget. Send it only when ready to spend credits.

```text
Use the reviewed lyrics and style above. I approve one standard text-only
generation using the agreed model, up to 10 credits total. Stop if you
cannot confirm the model or cost. No uploads, Max Mode, retries, publishing,
playlist changes or edits to existing songs. Return the new results for
review and tell me which details were confirmed.
```

### 3. Listen before another action

Open the new tracks in Library. Check the final syllable of “站台”, the breath before “末班车” and the last line's rhythm. Send only your observations back to the text skill. For example, “The third line feels rushed. Give me two shorter alternatives with the same image.” For a sung correction, use [Edit Lyrics](https://help.suno.com/en/articles/15021953) on the web and compare both new versions with the original.

If the connection times out, check Library and your credit balance before retrying. If you only need the draft, stop after step 1.
