# MIDI Drift

## Symptom
The arrangement follows the key of the MIDI file but changes its pickup, skips a rest or gives the melody to the bass.

## Likely cause
Several MIDI parts compete for the lead, or the source itself begins with extra space. A performance can also vary even with a clear score.

## Conservative repair
Play the original MIDI in a sequencer. Note the first entrance and one rest. Export only the lead part from your own or licensed score, use the same prompt and compare those two moments on `v6.1`.

## Exploratory repair
Keep the file fixed and ask for a single plucked instrument to make the note attacks easy to hear. If every note must remain exact, retain the original MIDI part in your sequencer and arrange the new material around it. See [MIDI to Song](../workflows/14-midi-to-song.md).
