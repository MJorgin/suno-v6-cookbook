# Suno v6 and v6.1 prompt anatomy

For a first draft, describe the music and the voice. Add a source instruction only when you have something to preserve. With [v6.1](https://help.suno.com/en/articles/15140993), you can also place a production cue directly before the line where the change should happen.

## A short example you can paste

**Style**

```text
Late-night acoustic pop, 76 BPM. Low clear alto, fingerpicked guitar.
Keep the verses close and dry. Widen the last chorus with soft harmonies.
```

**Lyrics**

```text
[Verse - guitar alone under the lead]
Your ticket stayed inside my coat
The station clock was running slow
[Chorus - brushes enter]
I missed the last train home
[Final chorus - add a soft harmony]
I missed the last train home
```

Listen for the first brush stroke and the first harmony. If both arrive too early, remove the harmony cue on the next take and check the drums alone. This is a `working-hypothesis`. See the [bracket cue comparison](../library/examples/28-silent-stairs.md).

## Four decisions behind a prompt

### 1. Creative Intent

Describe the song's purpose, story, and emotional trajectory.

```text
A quiet late-night city ballad about choosing to stay instead of leaving.
The emotion moves from restrained doubt in verse one to tender certainty in
the final chorus.
```

### 2. Music Direction

Use objective musical language:

- genre and scene;
- era or production reference without naming an artist;
- tempo or tempo feel;
- key or harmonic color if known;
- instruments and arrangement density;
- mix texture, space, and dynamics.

```text
Mandopop ballad, 72 BPM, sparse piano intro, warm fingerpicked acoustic guitar
in verse two, soft brushed drums entering before chorus, intimate close vocal,
gentle string pad only under the final chorus.
```

### 3. Vocal Direction

Describe voice and delivery rather than asking for a named person:

- apparent age and gender if relevant;
- timbre and register;
- breathiness, rasp, clarity, power, restraint;
- language and pronunciation priorities;
- lead/background relationship.

```text
Female lead, clear mid-alto, gentle breath at verse starts, controlled and
intimate rather than belting; subtle doubled harmonies only in the chorus.
```

### 4. Edit or Source Instruction

For source-based workflows, be explicit:

```text
Use my owned voice memo only for the melody and phrase timing. Keep the verse
melody, replace the rough guitar-piano accompaniment with a sparse studio
arrangement, and do not preserve background noise.
```

## Style Prompt Template

```text
<genre and scene>, <tempo feel>, <core instruments>, <arrangement path>,
<vocal identity and delivery>, <production space>, <emotional arc>.
Avoid: <unwanted genres, instruments, vocal habits, production effects>.
```

## Bad: Synonym Pile

```text
Dreamy ethereal magical floating soft gentle airy tender quiet emotional
cinematic beautiful nostalgic ambient pop.
```

The terms repeat one idea and leave little musical structure.

## Better: Each Term Does Work

```text
Intimate dream pop, 82 BPM, clean electric arpeggios, soft sub-bass, brushed
electronic drums entering in chorus, breathy female mid-alto, close vocal with
short reverb, sparse verse and wider synth-pad chorus.
Avoid: distorted guitars, rap, choir, aggressive EDM drop.
```

Keep exclusions specific and short. Use the Exclude Styles field when available.

## One change per take

For [Variety and Max Mode](https://suno.com/v6.1), check which settings your current route exposes. Record the starting settings before trying these separate comparisons.

| Question | Keep fixed | Change | Check |
|---|---|---|---|
| Does the style drift? | Model, lyrics, prompt and Max | Current Variety vs 0 | Is the guitar still the main instrument? |
| Is the second voice late? | Style, model and controls | Move one [duet cue](lyric-and-section-tags.md) just before the response | Who sings the first word? |
| Does the final chorus lose clarity? | Model, full lyrics, arrangement and Variety | Standard vs Max, if the extra credits are acceptable | Compare the same line early and late in the song |

For a lyric change to a recording you already like, start with [Edit Lyrics](../library/workflows/04-lyric-micro-edit.md). Keep production instructions out of the replacement words.
