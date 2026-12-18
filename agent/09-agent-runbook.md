<context>
Setup for building SichrPlace with OpenCode + Ollama. Local models (free, no usage meter) do planning and review; the cloud coder (kimi-k2.7-code:cloud, metered) writes code. Files in this folder: AGENTS.md, opencode.json, .opencode/agents/{planner,coder,reviewer}.md. Put AGENTS.md and opencode.json in the repo root (or merge into your existing OpenCode config) and keep the specs in /agent.
</context>

<task>
Run once:

    ollama serve with a bigger default window: OLLAMA_CONTEXT_LENGTH=32768 ollama serve (macOS app: Settings > Context length).

    Pull and bake local models with a fixed window:
    ollama pull qwen2.5-coder:7b && ollama pull qwen2.5-coder:14b
    printf 'FROM qwen2.5-coder:14b\nPARAMETER num_ctx 32768\n' > Modelfile14 && ollama create qwen2.5-coder:14b-32k -f Modelfile14
    printf 'FROM qwen2.5-coder:7b\nPARAMETER num_ctx 32768\n' > Modelfile7 && ollama create qwen2.5-coder:7b-32k -f Modelfile7
    (use 16384 if the Mac runs out of memory; run ollama ps to check)

    ollama list must show kimi-k2.7-code:cloud; if the exact name differs, edit opencode.json.
    Per module loop:
    A. opencode, press Tab to the planner agent, prompt: "Plan M3 from 05. Write /agent/tasks/M3.md." (free)
    B. Switch to coder: "Implement task 1 from /agent/tasks/M3.md." Review the diff, run tests, commit. Start a fresh session for each 2-3 tasks. (metered)
    C. In the coder session, call the reviewer subagent: "@reviewer review the last diff." (free)
    D. Fix only what the reviewer flagged, re-run the tests, merge.
    </task>

<format>
Follow the steps in order. After each module, git tag m<N>-done and delete the session context (new session).
</format>