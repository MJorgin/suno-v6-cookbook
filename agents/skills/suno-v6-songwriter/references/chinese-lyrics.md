# Chinese Lyrics

Suno reports improved multilingual pronunciation and duet handling in the [v6.1 FAQ](https://help.suno.com/en/articles/15140993). The language-specific techniques below are `working-hypothesis`. They need listening tests with speakers of the target language.

## Mandarin

- State the singing language separately from the writing system. A lyric in traditional characters can be sung in Mandarin or Cantonese.
- Keep one breath and one image per line. Read the line aloud over the intended pulse.
- Give ambiguous characters context. For example, use “我还书那天” for returning a book or “我还在等你” for still waiting. If a pronunciation fails, try a synonym with the same meaning.
- Write numbers as they should be sung. Let the strongest word land near a sustained note.

```text
[Verse - Mandarin]
我还书那天又下雨
你在门口抖开伞
[Chorus]
我还在等你
等那阵雨过去
```

Listen for huán in “还书” and hái in “还在”. Keep the pronunciation notes outside the lyric block. If the first reading fails, try “送书回去那天又下雨” and recheck the extra syllable.

## Cantonese and English duet

Use natural Cantonese word order. Check that the melody leaves room for the tones, especially on the hook. Put the English answer after a breath and keep the roles distinct.

**Style**

```text
Soft Cantopop duet, 86 BPM, electric piano and a muted bass pulse.
The low alto sings Cantonese. The airy tenor answers in English.
Alternate solo lines until the final English refrain in unison.
```

**Lyrics**

```text
[Alto - Cantonese]
尾班車就嚟開
[Tenor - English]
Wait for me
[Alto - Cantonese]
我喺月台等你
[Tenor - English]
I can see you
[Both - English]
Wait for me
```

Check the first English entry, the return to Cantonese and the last shared line. If voices overlap, try a longer solo phrase before asking for a different voice. For a single singer, remove the second role and put the English answer at the end of each section.

## Repair one variable at a time

1. Mark the failing word and its occurrence. Keep the model fixed while comparing two lyric variants.
2. Try a shorter line, a clearer word or a slower note. Pick one change per take.
3. For an existing song, follow [Edit Lyrics](edit-and-mashup.md) and compare the neighboring line too.
4. For a model comparison, restore the same words and settings. On paid plans compare `v6` with `v6.1`. On Free compare lyric variants within `v6-mini`.
