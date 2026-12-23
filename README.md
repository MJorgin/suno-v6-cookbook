# Awesome Suno v6 Cookbook

[简体中文](README.zh-CN.md) · [Try a song](#try-a-song) · [Edit a song](#edit-a-song) · [36 examples](docs/example-index.md) · [v0.2.0](CHANGELOG.md)

**36 original prompt examples and editing guides for Suno v6 and v6.1.** Each example gives you text to paste into Suno, a moment to listen for and one change to try if the take misses the mark.

You make the music in [Suno Create](https://suno.com/create). This independent community guide requires no installation.

## Try a song

Can you keep the first verse quiet and bring the drums in on the word *Wake*? Try the opening of [Silent Stairs](library/examples/28-silent-stairs.md).

In **[Suno Create](https://suno.com/create) → Advanced**, choose `v6.1` if available or `v6-mini` on Free. Copy each block into its own field, including the square brackets.

**Styles** — Describe the band and the voice.

```text
Small-room indie pop, 90 BPM, straight eighths.
A close, unhurried lead, nylon guitar, electric bass
and a dry acoustic drum kit. Short natural room sound.
```

**Lyrics** — Put a cue just before the words in each section.

```text
[Verse - voice and guitar only]
I know the stair that tells on me
The third one from the ground
I take the long way past the rail
And never make a sound

[Chorus - drums enter on the first word]
Wake up, the street is turning blue
The milk truck beat me home to you
```

Select **Create**. Listen for the first drum hit. Does it land on *Wake*, creep in during the verse or arrive a line late?

**Try one change.** Replace `[Chorus - drums enter on the first word]` with `[Chorus]`. Keep the other text and settings the same. Compare where the drums enter in each take. The [full example](library/examples/28-silent-stairs.md) also asks the drums to stop and return.

## Edit a song

Say the line is “You left the porch light on for me.” You want *hall* in place of *porch*. The right tool depends on what you hear.

| What needs fixing? | Where to start |
|---|---|
| The singer already sings *hall*. The page says *porch*. | [Edit Displayed Lyrics](https://suno.com/release-notes/edit-lyrics-are-available-from-within-the-song-page) updates the text and leaves the audio alone. |
| The singer sings *porch*. You want to keep the melody. | On the web, open the song menu → Edit → [Edit Lyrics](library/workflows/04-lyric-micro-edit.md). Change just that word in the existing lyrics. [Try the one-word edit](library/examples/29-porch-light-edit.md). |
| You want a different melody or arrangement for the whole passage. | On a paid plan, use [Replace Section](library/workflows/05-section-replacement.md). Select the passage and listen across both boundaries. [Try an eight-bar bridge](library/examples/36-breakwater-bridge.md). |

[Edit Lyrics](https://help.suno.com/en/articles/15021953) keeps your original and gives you two new versions. After checking *hall*, listen to the melody on *light* and the guitar under the next line. Both can change.

## Find a recipe

| What do you want to do? | Where to start |
|---|---|
| Turn my own lyrics into an arrangement | [Build a prompt](docs/prompt-anatomy.md) · [12 genre guides](docs/genre-playbook.md) |
| Have two singers trade lines before a shared chorus | [Direct a duet](library/workflows/13-duet-direction.md) · [Fix a role swap](library/failure-notes/duet-role-swap.md) |
| Check Mandarin pronunciation or switch languages | [One character, two readings](library/examples/25-key-counter.md) · [Cantonese and English](library/examples/26-last-minibus.md) |
| Build a song from a melody I wrote | [Start with a voice memo](library/workflows/06-voice-memo-to-song.md) · [Four-bar MIDI exercise with score](library/examples/31-paper-kite-midi.md) |
| Keep a riff from a rough recording | [Isolate the guitar](library/examples/18-isolate-guitar-and-rebuild.md) · [Check for stem bleed](library/failure-notes/stem-bleed.md) |
| Find out why the final chorus sounds muffled | [Compare two refrains](library/examples/30-night-watch.md) · [Check the arrangement](library/failure-notes/late-song-drift.md) |
| Match music to a cut in an existing film | [Score video in Studio](library/workflows/16-studio-video-scoring.md) |
| Make a lyric video from a finished song | [Create a clip in Visuals](library/workflows/17-song-to-visuals.md) |

[18 workflows](docs/edit-and-mashup-workflows.md) · [36 original examples](docs/example-index.md) · [12 troubleshooting notes](docs/example-index.md#troubleshooting)

## Choose a model

- **Free or quick draft** — Try `v6-mini`. You can finish a whole song on it.
- **Detailed arrangement** — Start with `v6.1` for a specific vocal handoff, MIDI phrase or drum entrance.
- **More melodic options** — Try `v6.1-wild` to explore different answers to the same sung line.
- **Earlier recipes** — Cases 01–24 keep their original model labels. Choose `v6` or `v6-wild` to revisit an older prompt.

[Model access by plan](https://help.suno.com/en/articles/13924737) · [Variety, Max Mode and credits](docs/model-router.md) · [What changed in v6.1](docs/what-is-new-in-v6.md) · [Migrate older prompts](docs/v5-to-v6-migration.md)

## Draft a prompt with an assistant

Copy the [`suno-v6-songwriter` folder](agents/skills/suno-v6-songwriter/), including `references/`, into your assistant’s skills directory, or read the [instructions](agents/skills/suno-v6-songwriter/SKILL.md) directly. Try a request like this one.

> Write a duet about two people on opposite train platforms. Give each singer a solo line and bring them together in the chorus. Give me separate Styles and Lyrics blocks and one moment to check on the first listen.

The skill drafts text offline. It cannot connect to Suno or spend credits. To generate through a connected assistant, see the separate [Suno MCP guide](docs/suno-mcp.md). Those actions can use account credits.

## What has been tested?

**None of the 36 examples has a documented listening result yet.** Each expected result is a listening target. `official-informed` means a recipe draws on a documented feature. `working-hypothesis` marks an idea to test. We reserve `community-tested` for reproducible reports.

Pick one of the [six listening tests](docs/listening-tests.md) and note the model, the change and the timestamp of any surprise. [Report a take](https://github.com/MJorgin/suno-v6-cookbook/issues/new?template=listening-test.md) · [Contribute](CONTRIBUTING.md) · [Case schema](docs/case-schema.md)

![Suno v6 Cookbook with 18 workflows, 12 genre guides, 36 examples and 12 troubleshooting notes](assets/social-card.png)

An independent community project, unaffiliated with Suno. Use original or authorized material and avoid impersonation. [Source and voice guidelines](docs/safety-and-copyright.md) · [Text licensed under CC BY 4.0](LICENSE)
