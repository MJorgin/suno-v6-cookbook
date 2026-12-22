# Chinese Singability Workflow

## When to use

Use this for Mandarin, Cantonese, bilingual Chinese/English, or English lyrics inserted into Chinese songs when pronunciation, line length, or emotional delivery is unstable.

## Recommended model

Try `v6.1` for clear diction. Use `v6-mini` for a free draft. Check the hard words again on the model you plan to keep.

## Inputs

- A choice of Mandarin, Cantonese or a bilingual arrangement
- Core hook in plain language
- Line length target
- Pronouns and tense choices
- English insert words, if any
- Vocal delivery notes

## Recipe

1. State the Chinese variant before writing lyrics.
2. Keep each line around one breath and one complete image.
3. Prefer common sung vocabulary over dense written phrases.
4. Put repeated sounds in the chorus hook.
5. Limit English inserts to short words that fit the stress pattern.
6. Mark the intended reading of ambiguous words in your notes. Listen back without looking at the lyrics and transcribe the first unclear phrase.

## Copy-ready template

```text
Create an original <Mandarin/Cantonese/bilingual> song with clear, natural singing.

Language:
<language variant>, with occasional English only for <word/phrase>.

Singability rules:
- Keep lines short enough for one breath
- Prefer natural spoken word order
- Make the chorus hook repeat <phrase>
- Avoid dense literary allusions and long number strings

Music:
<genre>, <tempo>, <instruments>.

Voice:
<tone>, <emotion>, <delivery>.

Lyrics:
[Verse]
<line>
[Chorus]
<repeatable hook>
```

## What to preserve

Preserve the Chinese variant, repeated hook, and simple emotional sentence. Pronunciation improvements should not turn the song into formal prose.

## Failure signals

- Words are blurred or rewritten.
- English stress breaks the Chinese phrase.
- The lyric reads well on paper but has too many syllables.
- Cantonese and Mandarin phrasing are mixed unintentionally.

## Next iteration

For a difficult Mandarin reading, change one surrounding word to make the meaning clear. For Cantonese and English, move the switch to a phrase boundary. Try [Key Counter](../examples/25-key-counter.md) or [Last Minibus](../examples/26-last-minibus.md).

## Evidence

`official` — [v6.1 pronunciation improvements across languages](https://help.suno.com/en/articles/15140993).

`official-informed` — The Mandarin, Cantonese and bilingual writing advice needs separate listening tests for each language.
