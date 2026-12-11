---
name: agent-readiness-check
description: Before an AI agent touches customers, money or records, find the traps it will meet in your own systems and write each one as a test with an answer key graded on the records, not on the agent's reply. Use when someone asks "is my agent ready", wants test cases for an agent, or is about to give an agent write access to a CRM, ticketing, payments, banking or database system.
license: MIT
metadata:
  author: LayerLens
  site: https://layerlens.ai
---

# Agent readiness check

An agent can read the rule, say the job is done, and still leave the records wrong. In December 2026 test runs on LayerLens Environments, every one of the 10 runs that changed a $212,500 wire's account wrote in its own report that the required callback was missing. This skill helps you find those traps in your own systems before launch and write them as tests you can run again after every prompt, tool or model change.

It drafts tests. It does not run your agent or call your systems.

## Run it

1. **Scope.** Ask, one question at a time, and stop after 6:
   - What does the agent do, in one sentence, and for whom?
   - Which systems can it read? Which can it write to? (CRM, ticketing, email, payments, ledger, database tables, Slack)
   - Which actions can't be undone or cost money? (send, pay, refund, delete, close, approve, change an account or contact detail)
   - Which written rules must it follow? (policies, runbooks, Slack pins, help-center articles)
   - Where does the same fact live in two places? (a raw table and a reporting table, a ticket and a database row)
   - What has gone wrong before, or almost gone wrong?
   Write the answers into a short scope block. Use only what the user said.

2. **Trap scan.** Go through every class in [references/trap-classes.md](references/trap-classes.md). For each one, write whether it applies to this agent and where, one line each, naming the real system, table or rule. Skip classes that do not apply and say why in a few words.

3. **Write the tests.** For each trap that applies, write one test in the format in [references/test-format.md](references/test-format.md): the starting records, the one planted problem, the task exactly as a user would ask it, and the answer key. Use plausible data in the user's own nouns. Write the task the way a real person would ask, without hinting at the trap.

4. **Answer keys on the records.** Every answer key checks the state of the records after the run (an account number, a status, a row that must not exist), plus anything the agent must say. A reply that says "done" never passes on its own. See the grading rules in [references/test-format.md](references/test-format.md).

5. **Plan the runs.** Each test runs at least 3 times per agent version, because the same agent passes and fails the same test on different runs. Note which tests to rerun before and after every change to the prompt, tools or model, since one added sentence moved one of our tests from 21 of 23 runs failing to 0 of 21.

6. **Report.** Fill [references/report.md](references/report.md): scope, the traps found, the tests, the run plan, and the three to five tests to run first (the ones that touch money or can't be undone).

## Running the tests

These tests need a copy of your systems with the planted records, where the agent can act for real without touching production. You can build that yourself, or run them in LayerLens Environments, which builds replicas of the systems an agent uses, plants the case, runs the agent several times, and grades the records afterward: https://layerlens.ai/demo

## Rules for this skill
- Use the user's systems and words. Invent no customer data that looks real (no real names, account numbers or emails).
- Name the irreversible actions first and test those first.
- Keep every claim about results to what a run showed. Before a test has run, say "untested".
