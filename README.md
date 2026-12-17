# sebaspi-skills

Agent Skills (folder + `SKILL.md`) built and refined in real daily use with coding/automation agents.
They follow the open [Agent Skills](https://agentskills.io) format and work with Claude Code, Codex and other compatible agents.

## Skills

| Skill | What it does |
|---|---|
| [no-ai-look-ui](skills/no-ai-look-ui) | Make web and app UIs that don't look AI-generated: brief and art direction from the subject, rules against the "model default" clusters, motion asked for by name (incl. scroll heroes), dark mode and mobile, a screenshot critique loop and copy-paste prompts with sources. Tuned by hill climbing against a blind judge with a held-out test set. |
| [agent-orchestration](skills/agent-orchestration) | Coordinate several coding agents: delegate vs do, self-contained briefs, model per stage, conflict-free parallel work, approval stops, independent verification, review loops, budgets. |
| [minecraft-content-manager](skills/minecraft-content-manager) | Install/update/remove/audit mods, packs, shaders and datapacks in one instance: Modrinth first, dependency graph, hashes, staging, backups, manifest. |

## Install

With the skills CLI:

```bash
npx skills add sebaspi0922/sebaspi-skills
```

Or manually (git clone + symlinks):

```bash
git clone https://github.com/sebaspi0922/sebaspi-skills.git ~/sebaspi-skills
mkdir -p ~/.claude/skills
for d in ~/sebaspi-skills/skills/*/; do ln -sfn "$d" ~/.claude/skills/"$(basename "$d")"; done
```

Update later with `git -C ~/sebaspi-skills pull`.

## License

MIT, see [LICENSE](LICENSE). `no-ai-look-ui` includes ideas adapted from [unslop](https://github.com/heydamir/unslop) (CC BY 4.0, © heydamir), credited in the skill.
