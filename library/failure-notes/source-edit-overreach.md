# Source Edit Overreach

## Symptom
A small change alters the voice, tempo or surrounding lyrics. A source-based prompt may also carry over room noise alongside the melody.

## Likely cause
The selected passage contains competing material, or an edit intended to change words also asks for a new style. New versions can vary outside the requested line.

## Conservative repair
For a sung change, start with [Lyric Micro-Edit](../workflows/04-lyric-micro-edit.md) and retain the original style. For a cleared recording, narrow the timestamp to one clean phrase and name the one feature you want to carry over.

## Exploratory repair
If a new arrangement is desirable, test a separate [rebuild](../workflows/09-isolate-and-rebuild.md) around one isolated layer. Keep the original available for a side-by-side listen.
