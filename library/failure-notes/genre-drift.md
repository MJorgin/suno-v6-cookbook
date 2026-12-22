# Genre Drift

## Symptom
The track starts as an acoustic ballad and becomes dance pop when the chorus arrives.

## Likely cause
The prompt names several genres as equal influences, or the chorus request changes the drums, tempo and bass together.

## Conservative repair
Keep one genre in the opening line. Move the second influence to a single instrument, such as a brushed shaker in the chorus. Keep the same model. For a separate test, set [Variety](https://suno.com/v6.1) to 0 where available.

## Exploratory repair
Try a single fusion bridge on `v6.1-wild`. Bring back one detail, such as the guitar rhythm, in a controlled [refinement](../workflows/03-wild-to-flagship-refinement.md).
