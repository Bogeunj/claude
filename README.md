# Claude skills

Claude Code skills live in `.claude/skills/`. They load automatically in any Claude Code session opened in this repository.

| Skill | What it does | Source |
| --- | --- | --- |
| [diagram-design](.claude/skills/diagram-design/SKILL.md) | Editorial diagrams (architecture, flowchart, sequence, ER, timeline, Sankey, and about 50 more types) as self-contained HTML/SVG, with PNG export and draw.io / Mermaid / Excalidraw / PlantUML import | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) (MIT) |
| [pptx-architecture-drawer](.claude/skills/pptx-architecture-drawer/SKILL.md) | Text description of a system architecture → layered SVG diagram checked by a layout evaluator, then exported to an editable PowerPoint slide (native shapes and connectors). Needs `python-pptx` and `rsvg-convert` | [Andy1314Chen/architecture-drawer](https://github.com/Andy1314Chen/architecture-drawer) (MIT) |

To use a skill in every project, copy its folder to `~/.claude/skills/`.
