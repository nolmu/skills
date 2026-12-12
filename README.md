# Nolmu skills for coding agents

An agent skill that teaches coding agents (Claude Code, Codex, Cursor, GitHub Copilot, Windsurf, Cline and
others) to add and keep [Nolmu](https://nolmu.com) deep links in a mobile app: the link domains, iOS
Associated Domains, the Android intent filter, the Nolmu SDK, routing and deferred links.

## Install

In your app's project folder:

```bash
npx skills add nolmu/skills
```

This uses the open [skills](https://github.com/vercel-labs/skills) CLI, which puts the skill where your agent
reads it. Without Node, download the file for your agent from
[docs.nolmu.com/docs/guides/ai-agents](https://docs.nolmu.com/docs/guides/ai-agents).

Then ask your agent to add Nolmu deep links. In the [Nolmu dashboard](https://app.nolmu.com), your app's
Overview has a ready prompt with your app's details (Get started, Set up with an AI agent).

## Skills

| Skill | What it does |
| --- | --- |
| [`nolmu`](skills/nolmu/SKILL.md) | Set up and maintain Nolmu deep links in Flutter, Expo, React Native and native apps |

The skill is generated from the Nolmu docs; changes are made there and copied here.
