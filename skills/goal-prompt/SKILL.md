---
name: goal-prompt
description: Create or refine a ready-to-paste Codex `/goal` prompt with a concrete outcome, project-aware context, constraints, measurable verification, autonomy boundaries, and explicit stop conditions. Use when a user asks to formulate, improve, review, or translate a Goal mode objective; wants to send Codex on long-running project work; refers to `/goal`, Goal mode, a roadmap, milestone, MVP, or definition of done; or needs help turning an unclear project intention into a persistent Codex goal.
---

# Goal Prompt

Produce a self-contained Goal mode prompt that another Codex session can execute and verify.

## Workflow

1. Determine the intended outcome and scope from the user's request.
2. Inspect the current project read-only when a workspace is available:
   - Map the top-level structure and the smallest relevant subtrees before choosing files to read. Exclude dependency, build, cache, generated and large artifact directories.
   - Read applicable instruction and convention files, including `AGENTS.md` when present.
   - Discover project documents by purpose and content, not only by exact filename. Look for roadmaps, plans, milestones, backlogs, TODOs, status or handoff notes, READMEs, architecture/decision records, changelogs, contributing guides and relevant files under documentation directories.
   - Inspect manifests, dependency files, CI configuration, test configuration, task runners, deployment/configuration files and the smallest relevant code areas needed to understand the requested outcome and available verification.
   - Use `git status` and recent history when a repository exists.
   - Treat `ROADMAP.md`, `TODO.md` and `README.md` as common examples, not required names or an exhaustive list.
   - Read only enough to establish current state, constraints, commands and completion criteria. Do not exhaustively load the repository.
3. Do not edit the project, install dependencies, run costly tests, or begin the requested implementation. This skill drafts the Goal prompt only.
4. If one reasonable interpretation is strongly supported, state it as an assumption and draft the prompt.
5. Ask one concise question before drafting when different plausible answers would materially change the outcome, milestone, authority, or definition of success.
6. For requests equivalent to “continue the project,” “advance according to the roadmap,” or “finish the next phase” that do not name a milestone or concrete deliverable, always ask the user to choose the Goal scope before drafting. Do not infer, recommend, or claim completion of a milestone in that clarification. Ask neutrally whether the Goal should cover a named milestone, the roadmap's next sprint, or the full MVP.
7. Keep the Goal objective at most 4,000 characters. Point to project files for detailed instructions instead of copying an entire roadmap.
8. Return a ready-to-paste `/goal` prompt in one code block. Add only a short note about material assumptions or the reason for a necessary question.

## Required Goal Elements

Include these elements when applicable:

- **Outcome:** Describe the artifact or behavior that must exist, not merely research or activity.
- **Scope and context:** Name the relevant project files, milestone, priority level, subsystem, and current-state assumptions.
- **Constraints:** Preserve compatibility, resource limits, architecture, security, user changes, and approaches to avoid.
- **Verification:** Specify tests, measurements, commands, review criteria, or observable behavior that prove completion.
- **Autonomy:** Allow safe, local, reversible implementation work to continue without unnecessary questions.
- **Stop conditions:** Require user input for paid services, new credentials, destructive or irreversible work, publishing/deployment not already authorized, or a material product/architecture choice with no project-backed default.
- **Completion rule:** Do not declare success because a plan, partial implementation, time limit, or token limit was reached. Complete only after the defined outcome is verified.
- **Handoff:** Require a concise final report of changes, verification, measurements, known limitations, and exact remaining blockers.

## Drafting Rules

- Make the objective outcome-oriented and measurable.
- Scope large roadmaps to named priorities or milestones. Avoid “finish the whole roadmap” unless that is genuinely bounded and verifiable.
- Separate successful completion from a legitimate blocked state.
- Prefer behavior-preserving, project-consistent changes.
- Do not grant broader authority than the user requested.
- Do not include a token budget unless the user explicitly requests one.
- Do not embed secrets, tokens, or `.env` values.
- Do not require specific implementation steps when multiple sound approaches exist; constrain only decisions important to safety, compatibility, cost, or acceptance.
- Include environment facts discovered from the project, such as Linux/WSL, supported runtime, memory limits, or required test commands.
- When a roadmap contains conflicting or stale claims, instruct Codex to verify the current code and update documentation to match reality.
- Never claim a milestone is complete from its position, heading, or unchecked task list. Require an explicit status marker plus supporting code or verification evidence.
- Treat a milestone's `Definition of Done` as acceptance criteria, not as evidence that the milestone is done.
- Never invent files, commands, settings, test runners, or implemented behavior. Include them only after verifying they exist; otherwise describe the required verification behavior generically.
- Prefer the first incomplete P0 milestone or the roadmap's explicit “next sprint” only when current-state evidence agrees. Otherwise ask the user whether the Goal should cover the next milestone, a named sprint, or the full MVP.
- Do not tell the user that project documents conflict or are stale without quoting concrete, verified evidence. When evidence is inconclusive, ask a neutral scope question without asserting a project status.

## Output Pattern

Use this shape, adapting or omitting headings to stay concise:

```text
/goal <verified outcome>

Context and scope:
- ...

Constraints:
- ...

Done when:
- ...

Continue autonomously through safe, in-scope work. Stop and ask only if:
- ...

On completion, report:
- ...
```

The text after `/goal` is both the first task prompt and its completion criteria. Make every “done when” item independently checkable.
