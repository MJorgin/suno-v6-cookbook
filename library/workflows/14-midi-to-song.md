# MIDI to Song

## When to use

You have the notes of a melody and want to hear them in a different arrangement. If the sound of the instrument itself matters, use a [recorded riff](./08-sample-riff-to-beat.md).

## Recommended model

Try `v6.1` for a detailed melody. Suno's [MIDI upload guide](https://help.suno.com/en/articles/14594177) lists desktop web **Create → Simple** for Pro and Premier. Check your Create form for access on other plans.

## Inputs

- A `.mid` or `.midi` file containing a composition and performance you own or have permission to adapt
- The intended lead instrument, backing parts and playing feel
- One feature to listen for, such as an offbeat entrance or a deliberate rest

## Recipe

1. Play the MIDI in your sequencer. Pick a short passage and write down where the melody starts and stops.
2. Export the lead part alone for a first comparison. Save your full arrangement separately.
3. Drag the MIDI into the Simple form on desktop web. Describe the sound and the role of the melody in the prompt.
4. Listen for the pickup, pitch contour and length of the final rest. Mark the first bar where the result departs from the score.
5. If the lead stays clear, add a second part in a separate test.

## Copy-ready template

```text
I own this four-bar MIDI melody. Use it as the lead for a small jazz trio.
Play it on muted trumpet with a soft attack and a little space between notes.
Keep the two-note pickup and the empty last beat of bar four.
Use upright bass and quiet brushes beneath it. Instrumental throughout.
```

## What to preserve

Keep the same source file and melody when comparing instrument choices. MIDI supplies note events. Describe the timbre separately.

## Failure signals

- The first note lands on the downbeat instead of the pickup.
- The backing part takes over the melody.
- Fills obscure the intended rest.

## Next iteration

Keep the same score and request solo trumpet. If the notes still drift, see [MIDI Drift](../failure-notes/midi-drift.md). For another arrangement, try [Paper Kite](../examples/31-paper-kite-midi.md).

## Evidence

`official` — [MIDI in Create](https://help.suno.com/en/articles/14594177) and [v6.1 MIDI conditioning](https://help.suno.com/en/articles/15140993).

`official-informed` — The four-bar test makes deviations easier to identify. Expect some variation in the performance.
