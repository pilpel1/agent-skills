# Agent Skills

A personal, cross-platform collection of reusable AI agent skills structured around the open **Agent Skills (`SKILL.md`)** and **Agent Plugins 1.0.0** specifications.

Works across **Google Antigravity** (App, CLI, IDE, Remote Agents), **OpenAI Codex**, **Claude Code**, **Cursor**, **Gemini CLI**, **VS Code**, **Windsurf**, and other compatible tools.

## Included Skills

| Skill | Command | Description |
| :--- | :--- | :--- |
| [`anti-ai-slop-ui`](./skills/anti-ai-slop-ui/SKILL.md) | `/anti-ai-slop-ui` | Flexible studio guide for building rich, intentional, crafted web UIs with strong art direction, color & surface craft, typography, ergonomics, accessibility, and RTL/Hebrew polish. |
| [`goal-prompt`](./skills/goal-prompt/SKILL.md) | `/goal-prompt` | Drafts measurable, project-aware Goal mode prompts with explicit verification, constraints, autonomy boundaries, and stop conditions. |

---

## Installation

### 1. Universal Install (`npx skills`) — Codex, Claude Code, Cursor, Antigravity, Gemini CLI & More

Install all skills globally:

```bash
npx skills add pilpel1/agent-skills -g
```

Install a single skill globally:

```bash
npx skills add pilpel1/agent-skills@anti-ai-slop-ui -g
```

List available skills in this repo:

```bash
npx skills add pilpel1/agent-skills --list
```

### 2. Google Antigravity (App, CLI, IDE & Remote)

**Option A — Install as an Antigravity Plugin:**

```bash
agy plugin install https://github.com/pilpel1/agent-skills
```

**Option B — Live Git-Synced Global Skills (`git pull` updates everything immediately):**

1. Clone this repository once to your machine:
   ```bash
   git clone https://github.com/pilpel1/agent-skills.git ~/agent-skills
   ```
2. Add or update `~/.gemini/config/skills.json`:
   ```json
   {
     "entries": [
       { "path": "~/agent-skills/skills" }
     ]
   }
   ```
3. Run `git -C ~/agent-skills pull` whenever you add or refine a skill.

**Option C — Antigravity Remote Agents (Cloud):**

Attach `pilpel1/agent-skills` to a Remote project (skills load automatically via [`.agents/skills.json`](./.agents/skills.json)), or upload individual skill folders under **Plugins > Skills** for global Remote availability.

### 3. Manual Copy Paths (Quick Reference)

Copy any `skills/<skill-name>/` directory into the target platform's global skills folder:

| Platform | Global Path |
| :--- | :--- |
| **Antigravity** (App, IDE, CLI) | `~/.gemini/config/skills/<skill-name>/SKILL.md` |
| **Cross-tool Standard** | `~/.agents/skills/<skill-name>/SKILL.md` |
| **Claude Code** | `~/.claude/skills/<skill-name>/SKILL.md` |
| **Codex** | `~/.codex/skills/<skill-name>/SKILL.md` |

---

## Adding a New Skill

1. Create a folder under `skills/<skill-name>/` (lowercase kebab-case).
2. Add a `SKILL.md` with YAML frontmatter where `name` matches the folder name and `description` is concise (≤ 1,024 characters):
   ```markdown
   ---
   name: my-new-skill
   description: Clear description of what the skill does and when to trigger it.
   ---

   # My New Skill

   Instructions here...
   ```
3. Add optional `references/`, `scripts/`, `examples/`, or `agents/` files inside the skill folder.
4. Update the table above, commit, and push.
