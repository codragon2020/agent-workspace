# Agent Development Workspace

This workspace is dedicated to building AI agents using the Claude API and Anthropic SDK.

## Stack & Defaults

- **Model**: `claude-sonnet-4-6` for most agents; `claude-opus-4-6` for orchestrators requiring deep reasoning; `claude-haiku-4-5-20251001` for high-throughput leaf nodes
- **SDK**: `@anthropic-ai/sdk` (TypeScript/Node) or `anthropic` (Python)
- **Always enable prompt caching** on system prompts and large static context blocks to reduce latency and cost

## Agent Architecture Principles

### Tool Design
- Tools should do one thing well — avoid multi-purpose tools that blur agent responsibility
- Tool names must be unambiguous verbs: `search_web`, `read_file`, `create_ticket` not `process` or `handle`
- Tool input schemas must include a `description` for every field — the model reads these at runtime
- Return structured data from tools; never return raw HTML or unformatted blobs

### Orchestrator / Subagent Patterns
- Orchestrators plan and delegate; they should not directly execute low-level actions
- Subagents execute a narrow task and return structured results — keep them stateless where possible
- Pass only the context a subagent needs — do not forward the full conversation history by default
- Subagents should signal failure via structured error returns, not exceptions that bubble up opaquely

### State & Memory
- Keep in-flight task state in a structured object that can be serialized and resumed
- Distinguish between working memory (current run) and long-term memory (persisted across runs)
- Do not embed large memory blobs in the system prompt on every turn — retrieve selectively

### Agentic Loops
- Always set a `max_iterations` guard — never allow unbounded loops
- After each tool call, evaluate: did this advance the goal? If not, stop and explain
- Implement a "stuck detector": if the last N iterations produced no new information, escalate or abort

## Prompt Engineering for Agents

- System prompt = persona + capabilities + constraints + output format
- Be explicit about what the agent should NOT do (boundaries prevent hallucinated tool calls)
- For multi-step tasks, instruct the model to think step-by-step before choosing a tool
- Use `<thinking>` blocks to surface reasoning when debugging agent behavior
- Prefer structured output (JSON with schema) over free-form text for inter-agent communication

## Prompt Caching

Apply `cache_control: { type: "ephemeral" }` to:
1. The system prompt (if > ~1000 tokens)
2. Large static documents injected as user-turn context
3. Long tool result histories in multi-turn loops

Do NOT cache content that changes every turn (e.g., the current user message).

```python
# Python example — cache the system prompt
client.messages.create(
    model="claude-sonnet-4-6",
    system=[{
        "type": "text",
        "text": SYSTEM_PROMPT,
        "cache_control": {"type": "ephemeral"}
    }],
    ...
)
```

## Safety & Authorization

- Agents must require explicit human approval before: sending external messages, modifying production data, spending money, or deleting resources
- Log every tool call with its inputs and outputs — treat agent actions as an audit trail
- Scope API keys and credentials to the minimum permissions the agent needs
- Never let an agent self-modify its own system prompt or tool definitions at runtime

## Error Handling

- Tool failures should return `{ "error": "<description>", "recoverable": true|false }` so the agent can decide whether to retry or escalate
- Use exponential backoff with jitter for retryable API errors
- Surface unrecoverable errors to a human-in-the-loop checkpoint, not a silent fail

## Project Structure Convention

```
agent-workspace/
  agents/          # One file per agent (system prompt + tool definitions)
  tools/           # Tool implementations (pure functions, no agent logic)
  orchestrators/   # Multi-agent coordination logic
  memory/          # Persistent memory stores
  evals/           # Evaluation harnesses and golden datasets
  scripts/         # One-off utilities and dev helpers
```

## Evaluation

- Every agent needs at least one eval before shipping — "it worked in testing" is not an eval
- Golden datasets: input + expected tool sequence + expected output
- Track: task completion rate, tool call accuracy, token cost per task, latency p50/p95
- Regression test after every prompt or tool change

## Development Workflow

1. Define the agent's goal and boundaries in plain English first
2. Design the tool surface — what can the agent actually do?
3. Write the system prompt
4. Run manually against 3-5 representative inputs
5. Write evals for edge cases found in step 4
6. Only then wire up to production data or external services
