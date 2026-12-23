# Awesome Suno v6 Cookbook

[English](README.md) · [写第一首歌](#写第一首歌) · [修改已有歌曲](#修改已有歌曲) · [36 个案例](docs/example-index.md) · [v0.2.0](CHANGELOG.md)

**这是一本 Suno v6 和 v6.1 写歌手册，收录了 36 个原创提示词案例。** 你可以直接复制风格描述和歌词，也可以换上自己的词。每个案例都写明了试听时该留意什么、效果不理想时可以怎么改。

歌曲在 [Suno 创作页](https://suno.com/create) 生成，无需下载仓库或安装工具。这是社区编写的非官方指南。

## 写第一首歌

试试[《水开了》](library/examples/35-kettle-hook.md)。桌上摆了两只杯子，等的人还没来。试着让歌手把「水开了」三个字越唱越高，停一拍再问「你怎么还没来呢」。

打开 **[Suno Create](https://suno.com/create) → Advanced**，选 `v6-mini`（免费版可用）。把下面两段分别复制到对应输入框，保留方括号。

**风格（Styles）**　这段提示词让歌手带一点睡意，配上闷音吉他和轻柔的底鼓。

```text
Mandarin bedroom pop, 88 BPM.
One sleepy close vocal over a plucked muted guitar
and a soft kick.
A small rising three-note hook on 水开了.
Leave a beat of silence before the final line.
```

**歌词（Lyrics）**　`[Verse]` 是主歌，`[Chorus]` 是副歌。

```text
[Verse]
隔壁又在煎蛋
香味钻过门缝
我把闹钟按停
等你敲第二声

[Chorus]
水开了 水开了
杯子并排放好了
水开了 水开了
你怎么还没来呢
```

点 **Create**，听最后一遍「水开了」和「你怎么还没来呢」之间有没有停一拍。

**再试一次**　只把末句换成「你是不是睡过了」，其他文字和设置不动。两句都是七个字，听听哪一句更像在催人，哪一句更像在开玩笑。

## 修改已有歌曲

如果你喜欢刚才那版的旋律，只想把最后一句换成「你是不是睡过了」，就从曲库打开原曲，选 **Edit Lyrics**。

| 想改什么 | 在 Suno 里怎么做 |
|---|---|
| 唱对了，页面文字写错了 | 用 [Edit Displayed Lyrics](https://suno.com/release-notes/edit-lyrics-are-available-from-within-the-song-page) 修正展示文字，音频保持原样。 |
| 歌手要换一个词，尽量保留原唱法 | 网页版歌曲菜单 → Edit → [Edit Lyrics](library/workflows/04-lyric-micro-edit.md)。在原歌词中只替换目标词。[看单词替换示例](library/examples/29-porch-light-edit.md) |
| 想换掉副歌旋律，或把桥段的配器减到只剩吉他和贝斯 | 付费版可用 [Replace Section](library/workflows/05-section-replacement.md) 选中时间范围，替换后听前后两处衔接。[看八小节桥段示例](library/examples/36-breakwater-bridge.md) |

**改词后要听哪里？** [Edit Lyrics](https://help.suno.com/en/articles/15021953) 会保留原曲，另生成两个版本。除了核对新词，也听听「水开了」的旋律和末句前的停顿有没有变。

## 按问题找案例

| 你遇到的问题 | 从这里开始 |
|---|---|
| 词写好了，怎么描述曲风和编曲？ | [提示词结构](docs/prompt-anatomy.md) · [12 份曲风指南](docs/genre-playbook.md) |
| 「银行」和「行吗」总有一个唱错？ | [中文歌词指南](docs/chinese-lyrics.md) · [多音字试唱](library/examples/25-key-counter.md) |
| 粤语切到英文时吞字？ | [《尾班小巴》的四次语言切换](library/examples/26-last-minibus.md) |
| 主歌想让两个人轮流唱，副歌再一起唱？ | [站台对唱](library/examples/27-two-platforms.md) · [两人唱串了怎么办](library/failure-notes/duet-role-swap.md) |
| 想让鼓到副歌第一拍才进？ | [方括号写法](docs/lyric-and-section-tags.md) · [听鼓何时进、何时停](library/examples/28-silent-stairs.md) |
| 手里只有一段哼唱或一份乐谱？ | [把哼唱做成歌](library/workflows/06-voice-memo-to-song.md) · [四小节 MIDI 练习，附文件](library/examples/31-paper-kite-midi.md) |
| 已有视频，要让音乐对准某个镜头？ | [用 Studio 给视频配乐](library/workflows/16-studio-video-scoring.md) |
| 已有歌曲，想做歌词视频？ | [用 Visuals 给歌配画面](library/workflows/17-song-to-visuals.md) |

[36 个原创案例](docs/example-index.md)有中英双语索引。更多做法见 [18 个工作流](docs/edit-and-mashup-workflows.md)和 [12 篇问题排查](docs/example-index.md#troubleshooting)，详细步骤多为英文。

## 如何选模型

- **免费试写**　选 `v6-mini`，可以从头写完一首歌。
- **已有明确构思**　试 `v6.1`，例如指定哪个声部先唱、哪一拍进鼓。
- **想多听几种旋律**　试 `v6.1-wild`，例如让不同乐器回应同一句唱词。
- **复用旧案例**　案例 01–24 保留了当时的模型标记。做版本对照时可以选回 `v6` 或 `v6-wild`。

[查看各套餐可用的模型](https://help.suno.com/en/articles/13924737) · [Variety、Max Mode 与积分消耗](docs/model-router.md) · [v6.1 新功能](docs/what-is-new-in-v6.md) · [迁移旧提示词](docs/v5-to-v6-migration.md)

## 用 AI 助手起草提示词

把 [`suno-v6-songwriter` 文件夹](agents/skills/suno-v6-songwriter/)连同 `references/` 放进 AI 助手的技能目录，或直接阅读 [Skill 说明](agents/skills/suno-v6-songwriter/SKILL.md)。试试把这段话交给助手。

> 帮我写一首普通话双人对唱。两个人在相对的站台上，主歌一人一句，副歌一起唱。请把风格和歌词分开给我，再告诉我第一次试听该注意哪一句。

Skill 只写文字，不会连接 Suno 或消耗积分。需要让助手操作 Suno 时，另见[官方 MCP 接入指南](docs/suno-mcp.zh-CN.md)。连接后的生成操作会使用账号积分。

## 案例验证与反馈

**36 个案例目前都没有实测记录。** 「预期效果」是试听时要检查的目标。`official-informed` 表示写法依据官方功能设计，`working-hypothesis` 表示仍待验证的想法。只有附带可复现记录的案例才能标记为 `community-tested`。

想做一次对照，可以从[六组中文试听方案](docs/listening-tests.zh-CN.md)里选一组，记下模型、改动和出问题的时间点。[提交试听记录](https://github.com/MJorgin/suno-v6-cookbook/issues/new?template=listening-test.md) · [贡献指南](CONTRIBUTING.md) · [案例格式](docs/case-schema.md)

![Suno v6 Cookbook，收录 18 个工作流、12 份曲风指南、36 个案例和 12 篇问题排查](assets/social-card.png)

请只使用原创或已获授权的素材，避免冒充真人。[素材与声音使用指南](docs/safety-and-copyright.md) · [文字许可 CC BY 4.0](LICENSE)
