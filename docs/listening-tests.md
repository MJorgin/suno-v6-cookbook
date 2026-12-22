# Six listening tests for v6 and v6.1

[中文试听手册](listening-tests.zh-CN.md) · [Report a result](../.github/ISSUE_TEMPLATE/listening-test.md)

**Status on 2026-12-22 — all six tests are planned.** No audio has been generated or scored for this release. The examples remain `verified: false`.

[Suno's model notes](https://help.suno.com/en/articles/15140993) motivate these questions. The scoring rules below are proposals for comparing your own takes. Test 5 checks a tool on a fixed recording. The other five compare the two music models.

| Test | Input | What to record |
|---|---|---|
| [1. Mandarin](#1-mandarin-pronunciation) | [Key Counter](../library/examples/25-key-counter.md) | Five target syllables |
| [2. Cantonese and English](#2-cantonese-and-english) | [Last Minibus](../library/examples/26-last-minibus.md) | Four language switches |
| [3. Duet](#3-duet-handoffs) | [Two Platforms](../library/examples/27-two-platforms.md) | Four solo lines and one shared entrance |
| [4. Cues](#4-bracketed-production-cues) | [Silent Stairs](../library/examples/28-silent-stairs.md) | Four drum events |
| [5. Edit Lyrics](#5-edit-lyrics) | [Porch Light Edit](../library/examples/29-porch-light-edit.md) | A one-word change and any collateral changes |
| [6. Long song](#6-long-song-continuity) | [Night Watch](../library/examples/30-night-watch.md) | Clarity in early and late refrains |

## Set up a comparison

1. Pick **one** question. Check [model access](https://help.suno.com/en/articles/13924737) and the credit cost shown in Create. If you cannot select both models, a single-model listening note is still useful. Identify it as such.
2. For tests 1–4 and 6, use Advanced mode on the same device. A is `v6` and B is `v6.1`. Copy the example's style, exclusions and lyrics exactly. Preserve line breaks and bracket cues. If an optional field such as exclusions is missing, omit it for both and log that change. If you cannot supply the same style, lyrics and cues to both, mark the runs as non-comparable. Leave extra sources, Voices and Custom Models off.
3. Where available, set Variety to 0 and leave Max Mode off for both runs. Record hidden settings as unknown. Changing Max Mode or simplifying the lyrics belongs in a separate test. [Suno's v6.1 page](https://suno.com/v6.1) explains these controls and credit implications.
4. Decide how many runs to make before listening. For a small comparison, make one request per model and keep both takes from each. If budget permits, repeat in reverse order. Keep early endings, wrong words and missed cues. Record requests and takes separately.
5. Assign neutral clip IDs and shuffle playback if possible. Keep volume comparable. On the first pass, transcribe what you hear without reading the targets. On the second, check the targets and mark timestamps. Use a fluent listener for each language. Record uncertainty separately.
6. Score every take. Award one point for each clear match in tests 1–4. A skipped or unclear target earns no point. Distinguish skips from unclear audio in the notes. Keep each test's original denominator and report the individual scores. A few random takes cannot establish a general model ranking.

## 1. Mandarin pronunciation

Use [Key Counter](../library/examples/25-key-counter.md). Score the first occurrence of each phrase. Listen for the syllable reading in context. The sung melody can change its pitch contour.

| Phrase | Target character | Reading |
|---|---|---|
| 银行 | 行 | háng |
| 一行 | 行 | háng |
| 行吗 | 行 | xíng |
| 还能 | 还 | hái |
| 还给 | 还 | huán |

Record a score out of five and transcribe any substitutions. Keep the pinyin out of the input.

## 2. Cantonese and English

Use [Last Minibus](../library/examples/26-last-minibus.md). For each boundary below, award a point when both adjoining words are intelligible, in order and in the intended languages.

- 站 → One
- stop → 等
- 下 → Wait
- me → 我

Score out of four. Note Mandarin substitutions, dropped syllables and added backing voices separately. A take can keep the words while changing the singer.

## 3. Duet handoffs

Use [Two Platforms](../library/examples/27-two-platforms.md). Label the two voices by ear and write down who sings each turn before checking the requested order.

| Line opening | Intended part |
|---|---|
| 我在三号 | Alto alone |
| 我在对面 | Baritone alone |
| 你把围巾 | Alto alone |
| 看见了吗 | Baritone alone |
| 隔着两条 | Both entering together on the same melody |

Score out of five. A second voice doubling the whole song fails the four solo checks. Log harmony on the shared entrance separately from unison.

## 4. Bracketed production cues

Use [Silent Stairs](../library/examples/28-silent-stairs.md). Keep the bracketed directions identical across A and B. Tap a steady pulse before judging an entrance.

1. The verse has no audible drum hits.
2. The kit enters within one beat of the first **Wake**.
3. The bridge starting **Your note** has no new drum hits. Ignore a fading cymbal tail.
4. The kit re-enters within one beat of the final **Wake** after a break.

Score out of four. If you want to measure the contribution of the cue text itself, compare the full and stripped cues on one fixed model in a new trial.

## 5. Edit Lyrics

Use [Porch Light Edit](../library/examples/29-porch-light-edit.md). **A is the original recording. B1 and B2 are the two edited versions.** There is no model comparison in this test.

1. Use an owned or authorized source with the correct original line. Record the first chorus timestamp. Keep the same source across retries.
2. Follow [Edit Lyrics on the web](https://help.suno.com/en/articles/15021953). Change only the first chorus occurrence of *porch* to *hall*. Keep all other text and the loaded settings.
3. Compare both new versions with A at the corresponding lyric positions. Write down what was actually sung. Record whether *hall* replaced *porch*, then check the preceding and following lines, the melody on *light*, the lead timbre and the guitar pattern.
4. Mark each preservation check as unchanged, changed or unclear. Include timestamps for any drift elsewhere in the track. Separate a successful word change from a successful preservation check.

The original stays in the Library. The new versions may differ elsewhere. Editing the displayed lyric sheet alone does not exercise this tool.

## 6. Long-song continuity

Use [Night Watch](../library/examples/30-night-watch.md). Request the four-minute arrangement in one pass. Record the actual duration and the timestamps of all refrains.

- Require a duration of at least 3:00 and two distinct performances of the refrain. The first must start in the first minute and the final one at or after 2:30. If a take misses any requirement, record the reason and exclude it from the clarity comparison. Report the number ineligible for each model.
- Within each eligible take, score the first and last refrain separately. Give one point for each intelligible target word — *little*, *barges*, *timber*, *grain*. Record both scores out of four and the change (last minus first).
- Note changes in guitar attack, distortion or vocal distance with timestamps. If the arrangement changes substantially, flag that difference as a possible explanation for the change in clarity.

Compare the within-song changes across models. If one model yields no eligible takes, report that limit and leave the comparison open.

## Blank listening record

Copy one record per take. Use a shared request ID for takes returned together. For test 5, identify the original as well as each derived version. Keep private recordings and account information out of public reports.

```yaml
test_number:
case_id:
cookbook_revision:
date:
platform_and_mode:
request_id:
clip_id:
condition:                 # A, B, B1 or B2
model_shown:
source_model_if_editing:
source_alias_and_permission:
variety:
max_mode:
other_settings_and_omissions:
prompt_or_case_link:
differences_from_case:
listener_languages:
playback_order:
duration:
timestamps:
observations_per_target:
score_and_denominator:
preservation_or_eligibility_notes:
failures_and_uncertainties:
verified: false
```

Summarize the run with the number of requests, all take scores, missing data and a conclusion limited to those takes. Attach the record to a contribution and follow the [case evidence rules](./case-schema.md#version-and-evidence-rules) before changing any verification flag.
