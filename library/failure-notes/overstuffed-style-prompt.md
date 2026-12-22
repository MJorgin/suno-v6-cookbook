# Overstuffed Style Prompt

## Symptom
The requested instrument appears in the wrong section, a new genre takes over, or the vocal direction changes between verses.

## Likely cause
The brief gives several instruments, moods and production changes equal priority. A detailed prompt can work if the instructions agree.

## Conservative repair
Underline one instruction that conflicts with the intended sound. For example, remove “full choir throughout” from a song that needs a solo verse. Keep the same lyrics, model and Variety when you retry.

## Exploratory repair
Move a global instruction to a single bracketed cue, such as `[Final chorus - choir enters]`. Listen for the first choir entrance on `v6.1`. See [Failure Diagnosis](../workflows/12-failure-diagnosis.md).
