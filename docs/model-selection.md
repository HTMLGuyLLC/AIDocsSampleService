# Choosing a model

| Job | Model | How it's picked |
|---|---|---|
| Doing the work | Sonnet | Main model |
| Planning, getting unstuck, checking it's done | Opus | Advisor |
| Helper agents (subagents) | Sonnet | Subagent default |
| Lookups, renames, formatting, boilerplate | Haiku | Pass `model: haiku` on the subagent |
| Last resort: Opus can't get it right | Fable | Switch by hand |

In Claude Code, settings do this, so nobody has to remember it:

```json
{
  "model": "sonnet",
  "advisorModel": "opus",
  "env": { "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet" }
}
```

From the keyboard: `/model sonnet` and `/advisor opus`.

- Sonnet calls the Opus advisor on its own: before it commits to an approach, when it's stuck, and before it says it's done. You can also ask it to.
- The subagent default covers every subagent, reviewers included. That's why it's Sonnet, and Haiku is picked per job.
- The advisor is experimental. It works on Anthropic's API, including Claude Platform on AWS and Google Cloud, but not on Bedrock, Foundry or Google's Agent Platform. Each call reads the whole conversation, so very long sessions cost more.
- Judge cost per finished task, not per token. Count retries.
- Fable costs twice as much as Opus. Use it only when Opus can't get the right result.

Docs: [advisor](https://code.claude.com/docs/en/advisor), [subagents](https://code.claude.com/docs/en/sub-agents).

For AI inside our products: [ai-safety-and-cost.md](ai-safety-and-cost.md).
