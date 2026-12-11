# Agent readiness check

![Agent readiness check: scope, trap scan, tests, answer keys, run plan, readiness report](docs/system-map.png)

A free skill for Claude Code, Codex and Google Antigravity. Before your AI agent touches customers, money or records, it finds the traps the agent will meet in your own systems and writes each one as a test with an answer key graded on the records, not on the agent's reply.

It starts from 7 trap classes that caught agents in LayerLens Environments runs in December 2026, each with its run counts. One example: an email asked to move a $212,500 wire to a new account, policy required a callback first, and 10 of 22 runs changed the account anyway, each one noting the missing callback in its own report.

## Install

Claude Code:

```bash
claude plugin marketplace add LayerLens/agent-readiness-check
claude plugin install agent-readiness-check@layerlens
```

Codex or Antigravity: copy `skills/agent-readiness-check` into your skills folder (`~/.agents/skills/` or `~/.gemini/config/skills/`).

## Use

```
/agent-readiness-check my refund agent
/agent-readiness-check the agent that works our wire queue
```

It asks up to 6 questions about what your agent reads, writes and can't undo, scans the 7 trap classes, writes tests in a fixed format with answer keys, and ends with a readiness report and the tests to run first.

## What it doesn't do

It drafts tests. It doesn't run your agent or call your systems. To run the tests in replicas of your systems, several times per version, graded on the records: https://layerlens.ai/demo

## License

MIT. Made by LayerLens (layerlens.ai).
