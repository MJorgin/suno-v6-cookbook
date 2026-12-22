# Isolate and Rebuild

## When to use

Use this when a source contains one useful layer, such as a vocal, guitar, synth, percussion pattern, or ambient texture, and the rest should be replaced.

## Recommended model

For a separate audio part, start with **Get Stems** where available. For an original arrangement inspired by a layer, try a `v6.1` prompt. The music model and the stem separation tool have different jobs.

## Inputs

- Source audio you own or have rights to use
- Timestamp and layer to isolate
- Layers to ignore or remove
- New genre, tempo, and instrumentation
- Whether the isolated layer should be clean, processed, or transformed

## Recipe

1. Confirm source rights and note a passage where the target layer is easy to hear.
2. To extract a part, open the song menu in Library, choose **Get Stems**, select a split type and check the price before extracting. In Studio, use **Split Stems** on an audio clip.
3. Solo the result during a pause in the target part. Check for leftover voices, drum attacks and room noise.
4. For a new arrangement, use the cleared part as a source, or attach the cleared original and identify the layer and timestamp in plain language.
5. Compare the result with the source. If you need an exact recorded part, keep that audio available for mixing.

## Copy-ready template

```text
Isolate one layer from my cleared source and rebuild an original track around it. I own or have rights to use this source.

Source:
<file name>, timestamp <mm:ss-mm:ss>.
Target layer: <vocal / guitar / synth / percussion / ambient texture>.
Ignore: <unwanted layers and noise>.

Transformation:
<keep dry / lightly processed / heavily transformed>.

New arrangement:
<genre>, <tempo>, <new instruments>, <structure>.
Keep the target layer recognizable, but all supporting music should be new.
```

## What to preserve

Decide whether the instrument itself or only its rhythm must remain recognizable. Compare both the solo part and the final mix.

## Failure signals

- Bleeding instruments remain central to the result.
- The new arrangement fights the source key or tempo.
- The source is processed beyond recognition despite a request to preserve it.
- The result resembles an existing released remix.

## Next iteration

For a noisy extraction, see [Stem Bleed](../failure-notes/stem-bleed.md). If the part is clean but gets buried, remove one competing instrument from the new arrangement.

## Evidence

`official` — [Get Stems and Split Stems](https://help.suno.com/en/articles/13925185), the [updated separator](https://suno.com/release-notes/v6-1-based-on-your-feedback) and [plain-language isolation](https://suno.com/blog/introducing-v6).

`official-informed` — The template and listening checks are practical suggestions.
