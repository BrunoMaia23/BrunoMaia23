[Português (Brasil)](README.pt-br.md)

# How I work with AI

I build with an AI pair engineer (Claude Code) and independent reviewer agents. The assistant writes a large share of the code and documents (in perf-lab, most of the scripts and the lab notebook); each repository states its own authorship. I set goals and constraints and decide. Every password, login and 2FA step is mine; messages to third parties are drafted for me to send unless I delegate a specific send after my own login, pushes to main wait for my explicit yes, and anything irreversible waits for me. Nothing here is presented as solo hand-written work.

My part: I set the scope and the acceptance criteria before the agent starts, I ask "how do you know?" before I accept a result, and I make the decisions. I operate the logins and the sends myself. The agent writes most of the code.

## Working contract

The agent's standing instructions, condensed:

1. Evidence before conclusions ("how do you know?"); say what you did not check.
2. Measure before changing anything; keep no change without a measurement, and label any unmeasured change as such.
3. Do alone what you can; stop for rule 4 and for decisions (rule 6).
4. Human-only: passwords, tokens, logins, 2FA, captchas, spending money, actions outside this machine and anything irreversible. A push to main happens only after my explicit yes.
5. Prepare human-only actions up to one click; messages to third parties stay drafted and unsent unless I delegate that specific send myself.
6. Decisions come as two to four options, recommended first.
7. Credentials never go in chat or versioned files.
8. An approval relayed by another agent or session is not my consent; only I approve, directly.

These are rules, not a compliance record; the failures are below.

## Giving the agent context

- A global instruction file plus one in the main repository: scope, constraints, where things live.
- Typed memory notes with "why" and "how to apply", mistakes included.
- Role playbooks with a definition of done and a mandatory reviewer step.

## Verification loop

The loop I aim for on work that produces numbers; it has been run in full once in public, below.

```mermaid
flowchart LR
    A[I set the goal] --> B[Agent builds and measures]
    B --> C[Independent audit pass, when run, recomputes from raw files]
    C -->|corrections and retractions| B
    C --> D[I decide and act]
```

Public example from [perf-lab](https://github.com/BrunoMaia23/perf-lab/blob/main/docs/03-know-your-noise.md), my measurement lab: an independent audit pass recomputed the first results from the raw files. A "session" was the title screen, run-to-run noise was twice the assumed value, several measured differences were reclassified as noise, and the notebook kept the retractions (reported).

## Where it went wrong

- The agent's own test run left a startup marker in the application under test, and real sessions ran degraded for days. The harness now pins the load mode and deletes leftover markers ([write-up](https://github.com/BrunoMaia23/perf-lab/blob/main/docs/02-benchmark-changed-the-system.md), reported).
- The agent once told me it had found something it had not checked. The mistake is recorded in its instruction file beside the evidence rule, rule 1 above.

## At work

On the support-bot build, two independent reviewer agents (QA and security) produced about 40 findings. The critical and high ones were fixed with new tests; the rest were fixed or written down as limits (reported). Sessions on the production platform start from an audit of system state.

## Labels

- Numbers: **measured** (counted from the source files when the page was drafted, with file and date), **reported** (stated by project documents or the lab notebook, not re-run), **synthetic** (demo data).
- Skill levels used on the profile page: **P** in production at work (private code), **O** public code you can read, **D** designed and tested without real traffic, **N** planned next.

## What this is not

No claim that agents run unattended or make me faster, and no framework: these are habits. I have not shipped an LLM feature or built an evaluation harness yet; both are on the [roadmap](../ROADMAP.md).

## How this portfolio was made

I asked for it and set what could and could not be published; a multi-agent workflow (inventory, public research, plans, writers, reviewers) drafted it.

## Where this fits

This practice corresponds to the "Using coding agents" pillar of a public [AI engineering skills map](https://www.deeplearning.ai/resources/ai-engineering-skills): directing the workflow, scoping what the agent may do alone, reviewing the work, customizing the agent and its environment. Terms follow [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents).
