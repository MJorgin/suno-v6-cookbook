# GitHub 发布清单

[English](launch-kit.md) · [更新记录](../CHANGELOG.md) · [中文发布文案](press-zh-CN.md) · [英文发布文案](press-en.md)

## v0.2.0

**Suno v6.1 Cookbook — Control, Exploration & Agent Workflows**

发布说明见[更新记录](../CHANGELOG.md)。首发文案和初版案例保存在 [v0.1.0 快照](https://github.com/MJorgin/suno-v6-cookbook/tree/v0.1.0)。

## 发布前核对

1. 从[中文](../README.zh-CN.md)和[英文](../README.md)首页各打开一个新歌案例、一次改词和一组试听，检查链接、页内跳转和封面。
2. 核对 [18 个工作流](edit-and-mashup-workflows.md)、[12 份曲风指南](genre-playbook.md)、[36 个案例和 12 篇诊断](example-index.md)。六组试听方案单独计数。
3. 按[案例格式](case-schema.md)检查字段和唯一 ID。旧案例保留原模型记录。标记为已验证的案例必须能查到测试记录。本版尚无实测数据。
4. 单独复制[写歌 Skill](../agents/skills/suno-v6-songwriter/)及五份参考资料，检查离线链接。确认目录内仅有 Markdown。[可选 MCP 指南](suno-mcp.zh-CN.md)应放在该目录之外。
5. 执行 `git diff --check` 和 `git diff --cached --check`。逐项检查新增文件、目标提交、远端主分支和版本标签。
6. 让版本标签指向已检查的提交。发布后复核 GitHub Release、标签、主分支、首页链接和统计数字。

## 仓库信息

沿用 `MJorgin/suno-v6-cookbook`。简介与推荐 Topics 见[英文清单](launch-kit.md#repository-details)。封面是由 [SVG 源码](../assets/social-card.svg)导出的 [1280 × 640 PNG](../assets/social-card.png)。

## 发布后

通过[试听反馈模板](../.github/ISSUE_TEMPLATE/listening-test.md)收集结果。按案例、日期和模型整理反馈，保留失败和无法判断的样本。能够复现后，在案例的 Evidence 段落链接原始记录。
