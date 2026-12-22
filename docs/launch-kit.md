# GitHub release checklist

[中文](launch-kit.zh-CN.md) · [Release history](../CHANGELOG.md) · [English post drafts](press-en.md) · [中文发布文案](press-zh-CN.md)

## v0.2.0

**Suno v6.1 Cookbook — Control, Exploration & Agent Workflows**

Use the [v0.2.0 entry](../CHANGELOG.md) for the release description. The [v0.1.0 snapshot](https://github.com/MJorgin/suno-v6-cookbook/tree/v0.1.0) retains the original launch material.

## Check before tagging

1. Open both [English](../README.md) and [Chinese](../README.zh-CN.md) entry points. Follow a first-song route, an edit and a listening test. Confirm relative links, section anchors and the rendered card.
2. Compare [workflows](edit-and-mashup-workflows.md), [genres](genre-playbook.md) and [cases and failures](example-index.md) against the files. For v0.2.0 expect **18 workflows, 12 genres, 36 examples and 12 failure notes**. Count the six listening protocols separately.
3. Check every example against the [schema](case-schema.md). IDs must be unique. Keep model metadata intact on older cases. Require test records for verified claims. This release has zero recorded listening tests.
4. Read the [skill](../agents/skills/suno-v6-songwriter/SKILL.md) from a standalone copy with its five references. Check for working local links and no scripts, account actions or runtime dependencies. Keep the [optional MCP handoff](suno-mcp.md) outside that folder.
5. Run `git diff --check` and `git diff --cached --check`. Review all new files, the release notes and the intended commit. Check the remote branch and tags for changes.
6. Publish the version tag on the reviewed commit. Check the GitHub release, tag, main branch, links and displayed counts against that commit.

## Repository details

| Field | Suggested value |
|---|---|
| Repository | `MJorgin/suno-v6-cookbook` |
| Description | Bilingual Suno v6 and v6.1 cookbook with prompts, editing recipes, Chinese lyrics, listening tests and a text-only songwriter skill. |
| Preview | [1280 × 640 PNG](../assets/social-card.png) rendered from [the SVG source](../assets/social-card.svg) |
| Topics | `suno`, `suno-v6`, `ai-music`, `music-generation`, `prompt-engineering`, `multimodal`, `agent-skills`, `songwriting`, `mandopop`, `markdown` |

## After release

Use the [listening report template](../.github/ISSUE_TEMPLATE/listening-test.md) to collect successful and unsuccessful takes. Triage reports by model, case and date. When a result is reproducible, link it from the case’s Evidence section. Keep raw observations separate from recommendations.
