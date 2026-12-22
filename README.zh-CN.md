# Awesome Suno v6 Cookbook

[English](README.md) · [v0.2.0 更新记录](CHANGELOG.md) · [模型选择](docs/model-router.md) · [写歌 Skill](agents/skills/suno-v6-songwriter/SKILL.md) · [参与贡献](CONTRIBUTING.md)

用 **Suno v6 和 v6.1** 写第一首歌、只改一句唱词，或让两个人轮流唱。每个案例都有可复制的提示词、值得听的位置，以及下一次可以怎么改。

![18 个工作流、12 份曲风指南、36 个案例和 12 篇失败诊断](assets/social-card.png)

> 这是独立社区项目，与 Suno 官方无隶属关系。只使用原创或已获授权的歌词、录音、乐谱和画面，避免冒充真人和未授权采样。详见[素材与声音使用指南](docs/safety-and-copyright.md)。

## 如何选模型

| 你现在想做什么 | 建议从这里开始 |
|---|---|
| 免费写首歌，或快速试一段副歌 | `v6-mini`，试试[《水开了》](library/examples/35-kettle-hook.md) |
| 指定段落、发音或双人分工 | `v6.1`，试试[站台对唱](library/examples/27-two-platforms.md) |
| 多找几种旋律或小众曲风 | `v6.1-wild`，试试[五拍旋转木马](library/examples/33-five-step-carousel.md) |
| 复用旧案例或做版本对照 | 保留 `v6` 或 `v6-wild`，固定歌词和编曲再换模型 |

按 [Suno 官方模型清单](https://help.suno.com/en/articles/13924737)，免费版可用 `v6-mini`，Pro、Premier、Platinum 可选全部五款。具体编辑工具另有套餐限制。

**第一次试唱**可以先打开《水开了》，把 Style Prompt 和 Lyrics 里的文本分别填入对应位置。听完试着哼一遍「水开了」，再只替换最后一句，听语气有什么变化。想控制风格偏移或试 Max Mode，先看[参数与积分说明](docs/model-router.md)。

## 按问题找做法

| 你想做什么 | 先看做法 | 直接试一个案例 |
|---|---|---|
| 写风格和编曲 | [提示词结构](docs/prompt-anatomy.md) · [12 份曲风指南](docs/genre-playbook.md) | [用 Wild 找旋律](library/examples/32-tin-roof-bossa.md) |
| 改唱出来的一个词 | [Edit Lyrics](library/workflows/04-lyric-micro-edit.md) | [只换一个单词](library/examples/29-porch-light-edit.md) |
| 换一整段编曲或旋律 | [Replace Section](library/workflows/05-section-replacement.md) | [重写八小节桥段](library/examples/36-breakwater-bridge.md) |
| 处理多音字、粤语和中英混唱 | [中文歌词指南](docs/chinese-lyrics.md) | [「行」与「还」](library/examples/25-key-counter.md) · [粤英切换](library/examples/26-last-minibus.md) |
| 控制哪句谁唱、鼓什么时候进 | [双人对唱](library/workflows/13-duet-direction.md) · [方括号指令](docs/lyric-and-section-tags.md) | [鼓的进入和退出](library/examples/28-silent-stairs.md) |
| 把哼唱或乐谱做成歌 | [人声备忘录](library/workflows/06-voice-memo-to-song.md) · [MIDI](library/workflows/14-midi-to-song.md) | [四小节旋律](library/examples/31-paper-kite-midi.md) |
| 采样、分离或组合自有素材 | [多模态输入](docs/multimodal-inputs.md) · [Mashup](library/workflows/10-owned-source-mashup.md) | [两段语音合成一首歌](library/examples/19-two-voice-memo-mashup.md) |
| 检查长歌后半段是否变糊 | [长歌一致性](library/workflows/15-long-song-continuity.md) | [对照首尾副歌](library/examples/30-night-watch.md) |
| 给视频配乐，或给歌曲做视频 | [Studio 2.1 视频轨](library/workflows/16-studio-video-scoring.md) · [Visuals](library/workflows/17-song-to-visuals.md) | [温室短片配乐](library/examples/34-glasshouse-score.md) |
| 在手机上边听边调 | [Spin](library/workflows/18-spin-exploration.md) | 点赞保存歌曲，收藏保留当前组合 |

[全部 18 个工作流](docs/edit-and-mashup-workflows.md) · [36 个案例索引](docs/example-index.md) · [12 篇失败诊断](docs/example-index.md#troubleshooting) · [v6.1 新能力与来源](docs/what-is-new-in-v6.md) · [旧提示词迁移](docs/v5-to-v6-migration.md)

## 六组试听方案

[对照实验手册](docs/listening-tests.zh-CN.md)包含五组 v6 与 v6.1 对照，以及一组 Edit Lyrics 改词前后对照。每组都有输入、判断标准和记录模板。**本版尚未录入实测结果。** 案例 01–24 保留了原来的模型记录，方便复查。

## 用 AI 助手写歌

把 [`suno-v6-songwriter` 整个目录](agents/skills/suno-v6-songwriter/)连同 `references/` 复制到助手的技能目录，或直接阅读 [Skill 说明](agents/skills/suno-v6-songwriter/SKILL.md)。它只输出文字，无需登录、联网或安装依赖。

需要通过助手生成音乐时，可以参考单独的[中文 Suno MCP 指南](docs/suno-mcp.zh-CN.md)。连接官方服务后，生成会消耗账号积分，执行前先核对素材和预算。仓库里的 Skill 不会自动执行。

## 证据标签

| 标签 | 含义 |
|---|---|
| `official` | Suno 官方资料明确说明的产品能力 |
| `official-informed` | 根据官方能力设计的做法 |
| `working-hypothesis` | 等待试听验证的创作建议 |
| `community-tested` | 有可复现实验记录的社区测试 |
| `legacy-v5` | 等待重新验证的 V5 或 V5.5 经验 |

[贡献指南](CONTRIBUTING.md) · [案例格式](docs/case-schema.md) · [发布清单](docs/launch-kit.zh-CN.md) · [CC BY 4.0](LICENSE)

文字内容采用 CC BY 4.0 许可，相关商标归各权利人所有。
