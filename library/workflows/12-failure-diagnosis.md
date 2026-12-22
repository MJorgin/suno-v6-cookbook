# Failure Diagnosis

## When to use

Use this when a result is wrong but the cause is unclear. Diagnose one variable at a time instead of adding more style words.

## Recommended model

Start on the same model that produced the failure. If you switch from `v6` to `v6.1` to test diction, keep the words and controls fixed. On Free, compare one prompt change at a time on `v6-mini`.

## Inputs

- The failed prompt
- The generated result description
- The one problem that matters most
- A reference to the section, source timestamp, or lyric line involved

## Recipe

1. Identify a single problem and its timestamp. Save the original prompt, model, source and settings.
2. Pick a [failure note](../failure-notes/) and choose one repair. Predict what should change at that timestamp.
3. Compare the original with a new take. Log the actual timestamp of the corresponding phrase, since the new performance may run at a different speed.
4. Check an untouched section for unwanted changes. Include misses and mixed results.
5. Repeat within your budget or mark the result inconclusive. Return to the baseline before testing a different variable.

### Pick the closest symptom

| If you hear… | Start here |
|---|---|
| Unwanted changes of style | [Genre drift](../failure-notes/genre-drift.md) · [Overstuffed style prompt](../failure-notes/overstuffed-style-prompt.md) · [Wrong model choice](../failure-notes/wrong-model-choice.md) |
| The wrong words or singer | [Mumbled bilingual lyrics](../failure-notes/mumbled-bilingual-lyrics.md) · [Lyric edit mismatch](../failure-notes/lyric-edit-mismatch.md) · [Duet role swap](../failure-notes/duet-role-swap.md) |
| A hook that disappears | [Weak chorus hook](../failure-notes/weak-chorus-hook.md) · [Late-song drift](../failure-notes/late-song-drift.md) |
| Unexpected changes to a source | [Source edit overreach](../failure-notes/source-edit-overreach.md) · [Stem bleed](../failure-notes/stem-bleed.md) |
| Notes or accents out of time | [MIDI drift](../failure-notes/midi-drift.md) · [Video sync](../failure-notes/video-sync.md) |

## Copy-ready template

Use this in your listening notes.

```text
Date and task:
Source and permission, if applicable:
Baseline model, mode and Variety:
Original prompt and lyrics:
Problem phrase and timestamp:
One change:
Expected audible difference:
Observed difference in each take:
Unwanted changes outside the target:
Decision: keep / revert / inconclusive
```

## What to preserve

Preserve the diagnosis record. Knowing which variable changed the result is more valuable than a single lucky generation.

## Failure signals

- Every new prompt changes five variables.
- Several genres compete for the same section.
- Source instructions ask to preserve and replace the same element.
- A local edit is used to solve a global arrangement problem.

## Next iteration

If the repair is ambiguous, repeat with the same settings. If the result is technically correct but too predictable, test `v6.1-wild` separately. See [Wrong Model Choice](../failure-notes/wrong-model-choice.md).

## Evidence

`official` — [Suno model distinctions](https://help.suno.com/en/articles/13924737).

`working-hypothesis` — The template and listening checks are practical suggestions.
