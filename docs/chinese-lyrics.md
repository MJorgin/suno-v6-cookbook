# 中文、粤语与双语歌词怎么写

[中文首页](../README.zh-CN.md) · [普通话案例](../library/examples/25-key-counter.md) · [粤英混唱](../library/examples/26-last-minibus.md) · [对唱案例](../library/examples/27-two-platforms.md)

[Suno 在 v6.1 公告中](https://help.suno.com/en/articles/15140993)提到多语言发音、对唱分工和方括号指令有改善。具体到某个多音字、粤语声调或某次男女声交接，仍要试听。下文的歌词和写法都属于待验证的创作建议。

如果能用 `v6.1`，可先用它测试咬字和段落。免费用户直接用 `v6-mini` 跑同一段歌词。比较模型时固定歌词、曲风和参数，先听完两版再改词。

## 普通话，先听多音字

把读音容易混的字放进自然语境。试试这段，先别把拼音写进要唱的歌词。

```text
[Verse]
车站旁的银行关了灯
我提着行李等到清晨
[Chorus]
你说这班车还会来
我还你一把旧雨伞
```

听四个位置。银行的「行」读 háng，行李的「行」读 xíng。「还会来」读 hái，「还你」读 huán。先让听者记下听到的字，再对照原词。若「还你」读错，可以只改成「把伞还给你」，检查换词后重音有没有挤到下一拍。

数字和缩写先写成想听到的读法。时间「03:15」可写成「凌晨三点一刻」，房号「315」可写成「三一五」。地名按当地读法单独核对。

## 粤语，先定口语还是书面语

在 Style 里点明 `Cantonese lead vocal, conversational Hong Kong Cantonese`。先试一段语气统一的口语词。

```text
[Verse]
落雨喇，你有冇带遮
我喺楼下等多阵
[Chorus]
唔使急，慢慢嚟
我仲喺度等紧你
```

让熟悉粤语的听者检查「喺」「嚟」「紧」有没有被唱成普通话，句尾「遮」「你」是否清楚。再听旋律走势会不会让词义难辨。若只有某个拖长的字难懂，先缩短它或换一个落点，保留其余句子。

## 中英切换，给英文一个位置

让中文负责叙事，把英语留给短回应。标记谁唱、在哪里接、哪里一起唱。下面的 A、B 是方便排练的称呼。

**Style**

```text
Mandarin pop duet, 78 BPM, felt piano and brushed drums.
A is a low warm baritone. B is a clear alto.
Separate solo turns, then both sing the last line together.
```

**Lyrics**

```text
[Verse - A solo]
末班车开过了桥
[Verse - B solo]
Stay a while
[Chorus - both in unison]
我们走回去就好
```

听第二句是否换人、英语重音是否落在「while」、最后一句是否真的同唱。[方括号指令](lyric-and-section-tags.md)是创作提示，标签名称和分配结果都需要实测。出现串声时，先删掉和声要求，再试一次。

## 句长与用韵

- 慢歌可从每句 8–14 字试起。快歌或长音多的句子再缩短。能自然换气比凑齐字数更重要。
- 主歌每句只推进一个画面。副歌先保留一句能复唱的短句，再补上下句。
- 先把口语念顺，再调尾韵。把需要拖长的字放在能唱开的音上。
- 歌词太挤时，先删修饰语。比如「我们在最后那一班车前面挥手告别」可试「末班车前挥挥手」。

## 已有成歌，先选操作

| 想改的地方 | 入口 | 怎么核对 |
|---|---|---|
| 唱出来的一个词或一句 | 网页版歌曲菜单 → Edit → [Edit Lyrics](https://help.suno.com/en/articles/15021953) | 在 Lyrics 中仅替换目标词句，保留其余歌词。对照原曲听两个新版本，检查相邻句、节奏和音色。 |
| 整段旋律、编曲或衔接 | [Replace Section](../library/workflows/05-section-replacement.md) | 圈选目标区域，听前后两个接缝。 |
| 页面歌词写错，音频正确 | [Edit Displayed Lyrics](https://suno.com/release-notes/edit-lyrics-are-available-from-within-the-song-page) | 只校对展示文字，原演唱不变。 |

例如，把第二遍副歌的「我们走回去就好」换成「陪我走回去就好」。在 Edit Lyrics 中找到第二遍，只替换这一行。别把「只改第二遍副歌」这句操作说明贴进要唱的歌词。新版本可能连带改变别处，原曲仍保留。

## 记录一次试听

按[六组试听方案](listening-tests.zh-CN.md)记录模型、日期、原文、唯一变量、每个版本的时间点和听到的结果。遇到识别不清的词，记为「听不清」。保留唱错和没有改善的样本，方便下一位创作者复核。
