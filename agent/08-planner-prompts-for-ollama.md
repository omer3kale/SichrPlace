<context>
Workflow for building SichrPlace with OpenCode. Repo root = SichrPlace/. Specs live in SichrPlace/agent/. Agents are defined in SichrPlace/.opencode/agents/ (planner, coder, reviewer). Rules live in SichrPlace/AGENTS.md. Source-of-truth order: 06-decisions-and-video-funnel > 00 > 05 > 02/03/04 > 07.
Models: planner and reviewer = local Ollama (free); coder = kimi cloud (metered). Local models lose quality on long input, so every run gets only: 00-master-context.md + 06 section A + ONE module from 05 + ONE OpenAPI slice.
Unresolved rules go to agent/NOTES.md (the old 06-open-questions.md no longer exists).
Task lists go to agent/tasks/<module>.md (create the folder).
</context>

<task>
Use these three agents in this order for every module. Switch agents with Tab in OpenCode; call the reviewer with @reviewer.

    PLANNER (primary agent "planner"). Prompt:
    "Plan module <M#> from agent/05-modules-and-prompts.md. Read only agent/00-master-context.md, agent/06-decisions-and-video-funnel.md section A, and that module. Write at most 12 tasks to agent/tasks/<M#>.md. Each task: goal, files touched, endpoints, tables, tests, risks. No code. Unclear rules go to agent/NOTES.md as questions."

    CODER (primary agent "coder"), one task per prompt, fresh session every 2-3 tasks. Prompt:
    "Implement task <n> from agent/tasks/<M#>.md. Tests first. Output a diff only. Run only this module's tests. End with done / not done in max 5 lines."

    REVIEWER (subagent "reviewer", read-only). Prompt:
    "@reviewer review the last diff against task <n> and agent/03-state-machines.md. Table: severity | file:line | issue | fix."

    You: fix only items marked high or medium, run the tests, commit, git tag after the whole module.
    </task>

<format>
Planner returns a numbered task list in a Markdown file. Coder returns a unified diff plus the test command. Reviewer returns a table with columns severity, file:line, issue, fix.
</format>