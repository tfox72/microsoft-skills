# Microsoft Skills

Agent Skills (`SKILL.md`) for Microsoft 365 Copilot and Copilot Studio. They follow the open Agent Skills format, so the same files also work in Claude, GitHub Copilot and other tools that read `SKILL.md`.

## Skills

| Skill | What it does |
|---|---|
| [code-review](code-review/SKILL.md) | Severity-ranked code review for Python, PowerShell, VBA, DAX, Power Query M, SQL, Fabric/Spark notebooks and HTML/CSS/JS, with a concrete impact and minimal fix for each finding. |

## Using a skill

**Microsoft 365 Copilot Chat (personal skill):** Agents > More agents > drop-down next to **Add** > **Upload skill**, then pick the skill's `SKILL.md`.

**Copilot Studio:** open your agent, go to the **Skills** tab and upload the `SKILL.md`.

**Agent Builder (declarative agent):** each skill folder includes an `agent-builder-setup.md` with a name, description and instructions condensed to fit Agent Builder's limits (30 / 1,000 / 8,000 characters).
