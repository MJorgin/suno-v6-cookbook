# Awesome Suno v6 Cookbook

[中文入口](README.zh-CN.md) · [v0.2.0 changes](CHANGELOG.md) · [Model guide](docs/model-router.md) · [Songwriter skill](agents/skills/suno-v6-songwriter/SKILL.md) · [Contribute](CONTRIBUTING.md)

Write a first song, change one sung line or test a duet in **Suno v6 and v6.1**. Each example includes a prompt, a listening target and a way to try again.

![18 workflows, 12 genre guides, 36 examples and 12 failure notes](assets/social-card.png)

> Independent community guide, unaffiliated with Suno. Use original or authorized lyrics, recordings, scores and visuals. Avoid impersonation and unlicensed samples. [Source and voice guidelines](docs/safety-and-copyright.md)

## Make a first take

1. **Pick a model.** On Free, try `v6-mini`. On a paid plan, start with `v6.1` for a specific arrangement or `v6.1-wild` for melodic surprises. [Compare all five models](docs/model-router.md).
2. **Pick a recipe.** Try [Kettle Hook](library/examples/35-kettle-hook.md) for a short Mandarin chorus or [Silent Stairs](library/examples/28-silent-stairs.md) for a drum entrance. Copy the style and lyric blocks into their respective fields.
3. **Listen for one event.** Can you hum the hook? Did the drums enter on cue? Keep the take and change just one thing. [Diagnose a miss](docs/example-index.md#troubleshooting).

## Find the right workflow

| I want to… | Start here | Try a case |
|---|---|---|
| Write with a genre and a clear arrangement | [Prompt anatomy](docs/prompt-anatomy.md) · [12 genre guides](docs/genre-playbook.md) | [Explore a bossa hook](library/examples/32-tin-roof-bossa.md) |
| Change a word the singer actually sings | [Edit Lyrics](library/workflows/04-lyric-micro-edit.md) | [Porch → hall](library/examples/29-porch-light-edit.md) |
| Rebuild a passage and check the joins | [Replace Section](library/workflows/05-section-replacement.md) | [Eight-bar bridge](library/examples/36-breakwater-bridge.md) |
| Check Mandarin or Cantonese diction | [Chinese lyrics](docs/chinese-lyrics.md) | [Polyphonic characters](library/examples/25-key-counter.md) · [Cantonese and English](library/examples/26-last-minibus.md) |
| Direct two singers | [Bracket cues](docs/lyric-and-section-tags.md) · [Duets](library/workflows/13-duet-direction.md) | [Two Platforms](library/examples/27-two-platforms.md) |
| Develop a melody I own | [Voice memo](library/workflows/06-voice-memo-to-song.md) · [MIDI](library/workflows/14-midi-to-song.md) | [Four-bar motif](library/examples/31-paper-kite-midi.md) |
| Sample, isolate or combine sources | [Source checklist](docs/multimodal-inputs.md) · [Mashup](library/workflows/10-owned-source-mashup.md) | [Two voice memos](library/examples/19-two-voice-memo-mashup.md) |
| Keep the last chorus clear | [Long songs](library/workflows/15-long-song-continuity.md) | [Night Watch](library/examples/30-night-watch.md) |
| Work with video | [Score a video in Studio](library/workflows/16-studio-video-scoring.md) · [Make a video with Visuals](library/workflows/17-song-to-visuals.md) | [Glasshouse Score](library/examples/34-glasshouse-score.md) |
| Explore on mobile | [Spin](library/workflows/18-spin-exploration.md) | Save a song or bookmark its ingredients |

**Browse the library** · [18 workflows](docs/edit-and-mashup-workflows.md) · [36 examples](docs/example-index.md) · [12 failure notes](docs/example-index.md#troubleshooting)

## What changed in v0.2.0?

The [v6.1 update](docs/what-is-new-in-v6.md) covers five models, Variety and Max Mode, sung lyric edits, MIDI, Studio 2.1, Visuals and Spin. Older songs and prompts have a [migration guide](docs/v5-to-v6-migration.md). Cases 01–24 retain their original model labels.

### Six listening tests

The [comparison guide](docs/listening-tests.md) pairs five v6 vs v6.1 experiments with one before-and-after Edit Lyrics check. It includes the exact inputs, scoring criteria and a blank log. **No listening results have been recorded for this release.** A failed take is just as useful to report as a successful one.

### Use an assistant

Copy the entire [`suno-v6-songwriter` folder](agents/skills/suno-v6-songwriter/), including `references/`, into your assistant’s skills directory, or read the [instructions](agents/skills/suno-v6-songwriter/SKILL.md) directly. The skill only drafts text. It needs no account, packages or network access.

The optional [Suno MCP guide](docs/suno-mcp.md) explains how to hand off a reviewed draft to a separate connected assistant. Generation can spend credits. The cookbook never runs that step.

## Evidence and contributions

| Label | Meaning |
|---|---|
| `official` | A feature documented by Suno |
| `official-informed` | A recipe based on a documented feature |
| `working-hypothesis` | An idea that still needs listening tests |
| `community-tested` | A documented, reproducible community test |
| `legacy-v5` | Earlier V5 or V5.5 guidance awaiting retesting |

[Contribute a result](CONTRIBUTING.md) · [Case schema](docs/case-schema.md) · [Release checklist](docs/launch-kit.md) · [CC BY 4.0](LICENSE)

Text is licensed under CC BY 4.0. Trademarks belong to their respective owners.
