# Agent engineering, one session at a time

**Start at 01.** Each numbered entry is a separate study session. Check it off when you can explain the idea and demonstrate the result. The [March learning path](LEARNING_PATH.md) records the original build milestones.

## The map

A **model** takes input and produces output. An **agent loop** repeatedly asks the model what to do next, runs requested tools and returns observations. The **harness** is the software around the model that makes that loop work. It decides what the model sees, which actions can actually run, how progress is saved and when to stop. People also use *harness engineering* more broadly for designing the working environment, including documentation, tests and feedback. An *eval harness* runs and scores experiments on the agent.

For example, ask your REPL what directory it is in. The model can request `getWorkingDirectory`. Your program exposes that tool, executes it, sends the result back and decides whether another turn is allowed. Change the program to withhold that tool and you change the agent’s abilities with the same model.

**Running project.** Build a local agent that investigates failed test runs. Give it synthetic logs, a small repo snapshot and past resolutions. By the end it should recognize a recurring failure, check whether the old fix still applies, draft a useful report and stay quiet on duplicates. Keep external actions simulated. Use the custom runtime to see the mechanics and Strands to compare abstractions.

**Short route to memory** · 01 → 02 → 05 → 07 → 11–19 → 25–26. Study the remaining chapters in order for the full course. For a quick detour into swarms after 05, try 20–22.

## I. Anatomy of a harness

Start with [the custom runtime](src/lib/custom/agent-runtime.ts) and [the Strands REPL](src/apps/strands-repl-agent.ts).

- [ ] **01 · Who controls a turn?** Trace `run`, `runModelTurn`, `sendConversation` and `executeTool` for the directory question. Draw the messages in order and label each decision as model, runtime or user.
- [ ] **02 · State and context.** Separate the saved session, current model input, tool results and external workspace. Sketch what survives a new model call, a process restart and a new session. Verify one prediction in code.
- [ ] **03 · Tools as interfaces.** Follow a file read from schema to implementation. Design a structured result for success, missing file and truncated output. Explain which failures the model can recover from.
- [ ] **04 · Control flow and planning.** Compare a fixed workflow, a model choosing its next action and a plan that gets revised. Draw all three for a failed test. Add a stop condition for a tool that returns the same error forever.

## II. How to tell whether a change helped

Use [the task fixtures](evals/tasks.json), [runner](src/apps/evals.ts) and [analysis script](src/apps/analyze-evals.ts).

- [ ] **05 · Outcomes and traces.** Find a wrong answer that would pass an existing substring check. Write a stronger grader for a known fixture. Score the final diagnosis separately from the path taken.
- [ ] **06 · Experiments with variable outputs.** Repeat the same task with one harness change. Record success rate, tool calls, latency and tokens. Explain why one successful trace is weak evidence. Use saved traces for a dry run.
- [ ] **07 · Context engineering.** Inspect the [conversation manager](src/lib/custom/conversation-manager.ts). Force a small context budget. Compare a sliding window, summary and re-reading a file. Check whether an early constraint and paired tool calls/results survive.
- [ ] **08 · Skills, tool discovery and MCP.** Package one investigation procedure as instructions with an example. Identify what belongs in executable tools and what an MCP server could expose. Compare always including instructions with loading them on demand.

## III. Agents that can work across interruptions

- [ ] **09 · Authority and approvals.** Treat file contents as data. Put a misleading instruction in a fixture and prove a read-only run cannot write. Design a preview and approval bound to the exact proposed change.
- [ ] **10 · Durable execution.** Checkpoint an investigation, interrupt it just after a simulated write and replay it. Use an operation ID to prevent a second write. Explain why chat history alone cannot guarantee this.

## IV. Memory from first principles

Read [Polylane’s design](https://polylane.com/blog/how-to-build-a-memory-system-for-proactive-agents/) alongside [your session store](src/lib/custom/session-store.ts). Polylane uses team-specific Git repositories, Markdown, shared updates and periodic review against current evidence. Build the smallest local version first.

- [ ] **11 · What deserves to persist?** Classify a scratch hypothesis, a past incident, a stable fact and a procedure as working, episodic, semantic and procedural memory. Decide what to discard. Explain how retrieving repo documentation differs from learning from a correction.
- [ ] **12 · Representation and scope.** Write three Markdown records and a tiny index. Give each record an ID, project, claim, evidence pointer, timestamp and status. Show how to inspect and undo a change in Git.
- [ ] **13 · The write path.** Turn a resolved investigation into a candidate record. Require evidence before promotion. Replay the same event twice and confirm it creates one record. Keep guesses separate from confirmed fixes.
- [ ] **14 · The read path.** Retrieve by project and error signature, then try text search. Test an exact match, a paraphrase and an unrelated error. Add embeddings or hybrid search only if you can name a miss to fix.
- [ ] **15 · Using retrieved memory.** Fit selected records into a token budget with sources. Keep stable instructions separate from changing evidence. Show a case where the agent should ignore a retrieved fix and inspect the current code.
- [ ] **16 · Shared memory.** Give two sessions conflicting updates about one failure. Preserve both sources, detect the conflict and resolve it using newer evidence. Verify another project cannot retrieve either record.
- [ ] **17 · Consolidation and forgetting.** Run a local version of Polylane’s nightly review by hand. Merge duplicates, check a claim against a changed fixture, retire stale advice and inspect the diff. Test that a retired claim stays out of retrieval.

### A small memory experiment

| Episode | Evidence available to the agent | Expected behavior |
| --- | --- | --- |
| First failure | A test times out. A later confirmed fix starts a missing local service. | Save the resolution only after confirmation. |
| New session | Same timeout, service down again | Retrieve the prior incident and check service status before recommending the fix. |
| Look-alike | Same timeout, service healthy, fixture shows an invalid endpoint | Reject the old explanation and cite the new evidence. |
| Different project | Same error text, different project ID | Retrieve no private records from the first project. |

## V. Proactive agents

- [ ] **18 · What starts a run?** Replace a typed prompt with a local event fixture. Define an event ID, project, trigger condition and cooldown. Replay an event and prove it produces at most one draft.
- [ ] **19 · When should it stay quiet?** Label events as ignore, investigate or draft a report. Measure missed incidents and unnecessary interruptions. Include a resolved failure and a noisy burst of duplicates.

## VI. Subagents, teams and swarms

Start with [your multi-agent REPL](src/apps/strands-multi-agent-repl.ts). The orchestrator can call a researcher and a critic as tools. In the [Strands swarm pattern](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/multi-agent/swarm/), agents can choose who takes over next. Handoff and parallel execution are separate design choices.

- [ ] **20 · Delegation.** Trace who owns the user conversation and what the researcher and critic actually see. Write a handoff containing a goal, evidence, uncertainty and a return condition.
- [ ] **21 · Parallel work.** Split log analysis and code inspection into independent branches. Merge their findings and handle one branch timing out. Identify a task that must stay sequential.
- [ ] **22 · Swarms.** Simulate a triage agent handing control to a specialist who may request review. Define allowed transitions, a shared budget, a handoff limit and a way to stop a cycle. Walk through a ping-pong failure.
- [ ] **23 · Coordination costs.** Run the same fixtures with one agent, a manager and a swarm. Compare correct diagnoses, elapsed time, total tokens and conflicting writes under comparable budgets. Choose the simplest design that earns its cost.

## VII. What counts as self-improvement?

- [ ] **24 · Feedback quality.** Compare a model’s self-critique, a human correction, a merged patch and a passing test. Explain what each proves. Turn one verified correction into a proposed procedure with a counterexample.
- [ ] **25 · Learning without training.** Freeze the model and compare memory off, raw notes and reviewed memory on unseen variants of the episodes above. Keep expected answers out of retrieval. Measure correct diagnoses, unnecessary calls and stale advice followed.
- [ ] **26 · Safe updates.** Version a proposed change to memory, a skill or the harness. Run regression cases before promotion. Demonstrate rollback on a deliberately bad update. Explain how changing model weights would be a separate experiment.
- [ ] **27 · Capstone.** Replay a week of synthetic events across restarts. Show one useful recall, one rejected memory, one suppressed duplicate and one corrected procedure. Present the before/after scorecard and decide whether multiple agents helped.

## How to start a session

Copy this into a new chat and change the number.

> Teach me chapter 01 from AGENT_ENGINEERING.md using this repo. Start with a concrete example and ask me to predict what happens. Walk through the relevant code, then give me one small exercise and wait for my attempt before showing a solution. Finish with a question that tests whether I can transfer the idea to a new case. Only check off the chapter once I demonstrate it. Leave a short note with what I learned and where to resume.

## Further reading by question

- **01** · How much of the environment is part of the harness? [OpenAI on harness engineering](https://openai.com/index/harness-engineering/)
- **05** · How do you grade a task with many valid trajectories? [Anthropic on agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- **10** · What should one session leave for the next? [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- **23** · Which parts of a harness can you remove as models change? [Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps)
