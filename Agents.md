# Agents Best Practices

## General Guidelines
- Define a clear, specific objective for each agent before execution.
- Keep agent instructions concise and unambiguous.
- Provide relevant context upfront to minimize unnecessary exploration.

## Prompt Design
- Use structured prompts with explicit constraints and expected output formats.
- Break complex tasks into smaller, well-defined sub-tasks.
- Include examples when the desired behavior may be ambiguous.

## Tool Usage
- Grant agents only the tools they need for the task at hand.
- Prefer deterministic tools (file reads, searches) over open-ended ones when possible.
- Validate tool outputs before using them in subsequent steps.

## Error Handling
- Instruct agents to report failures clearly rather than guessing.
- Set appropriate timeouts and retry limits.
- Review agent outputs before applying changes to production systems.

## Security
- Never pass secrets or credentials directly in prompts.
- Restrict file system and network access to what is necessary.
- Audit agent actions, especially for destructive operations.

## Testing & Validation
- Test agent workflows on small, representative inputs before scaling.
- Compare agent outputs against known-good baselines when available.
- Log agent actions for debugging and continuous improvement.
