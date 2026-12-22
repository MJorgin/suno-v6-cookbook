# Lyric and Section Tags

[Suno’s v6.1 release notes](https://help.suno.com/en/articles/15140993) describe improved responses to bracketed production cues. A section name tells the model where it is in the song. A cue asks for an audible event. The spellings on this page are experiments, with no guarantee that a given tag will work.

## Try a two-voice exchange

In Style, describe the duet as a low baritone and a clear alto over piano. In Lyrics, place each change just before the line that needs it.

```text
[Verse - baritone solo]
I saved your place beside the stairs
[Verse - alto solo]
I left a light to find you there
[Chorus - both voices together, drums enter]
We made it home before the rain
```

Mark who sings each of the three lines and when the drums enter. If the singers overlap early, remove the drum request and try only the handoff. See [Two Platforms](../library/examples/27-two-platforms.md) for a Mandarin example and the [listening log](listening-tests.md) for scoring.

## Common Tags

| Tag | Use |
|---|---|
| `[Intro]` | Instrumental or atmospheric opening |
| `[Verse 1]` | First narrative section |
| `[Pre-Chorus]` | Rising transition |
| `[Chorus]` | Repeated emotional and melodic hook |
| `[Post-Chorus]` | Short tag or lift after chorus |
| `[Bridge]` | Contrasting section |
| `[Interlude]` | Instrumental or melodic break |
| `[Breakdown]` | Sparser arrangement |
| `[Build]` | Energy ramp |
| `[Drop]` | Electronic payoff, only when genre-appropriate |
| `[Outro]` | Ending statement |
| `[Fade Out]` / `[End]` | Closing instruction |

## Delivery Cues

Use one short cue per section:

```text
[Verse 1 - whispered close]
[Chorus - open and warmer]
[Bridge - raw breaking]
[Outro - fading breath]
```

Avoid stacking several contradictory cues:

```text
[Chorus - whispered belting rap choir solo soft powerful]
```

## Instrumental Work

For instrumental tracks, describe the arrangement in the Style Prompt and use
minimal structural cues:

```text
[Intro - solo piano]
[Main Theme - warm cello enters]
[Bridge - higher register]
[Outro - piano alone]
```

## Lyric Density

Start with:

- ballad verses: 4–6 short lines;
- pop verses: 4–8 lines depending on tempo;
- rap verses: more words only if the beat has space;
- chorus: 2–4 repeatable hook lines;
- fast electronic genres: fewer words per section.

If a line contains many consonant clusters, long English words, or mixed
Chinese-English terminology, leave more melodic space around it.
