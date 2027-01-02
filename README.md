I run global technical support for a developer platform.
The public work is the operating system: the book, the evals, the evidence checks.
QueueLab is a measured lab result: 0/60 to 53/60 on held-out fictional cases. It is not a customer-impact claim.
[barnir.co](https://barnir.co)

## Selected work

### The Support Machine

I wrote this free field guide for the CX leaders who have to sell AI experience and support to the executive team and earn the trust of the people who own the queue. I cover the AI NIMBY problem (“yes, but here?”) and how to recognize the skeptic who’s right to stop the launch.

The playbook, the science, quality and correctness evaluations, humans in the loop (sorry), the new roles in the team, real KPIs, and more.

[Read the Second Edition](https://assafbar2.github.io/the-support-machine/book.html) · [Install the AI skill and chat with the book](https://assafbar2.github.io/the-support-machine/skill.html) · [Code](https://github.com/assafbar2/the-support-machine)

### QueueLab

*Most AI support demos wrap a giant model. I fine-tuned a 1.7B model on Apple Silicon to stop guessing and check the records first.*

Built as an open-source companion to *The Support Machine*, QueueLab pairs a deterministic support simulator with real LoRA post-training on 200 synthetic investigations. In five minutes of local training, **SmolLM2 1.7B jumped from 0/60 to 53/60 evidence-backed decisions** on 60 held-out scenarios and cut unsupported recommendations from 36/60 to 7/60. **Falcon 90M stalled at 3/60** and failed the bar. Every raw trace, failure, and side-by-side before-and-after replay is public, with no install or API key needed.

[Watch the before-and-after replay](https://assafbar2.github.io/queuelab/post-training/) · [Measured scorecard](https://github.com/assafbar2/queuelab/blob/main/reports/post-training-2026-11-20/README.md#measured-results) · [Code](https://github.com/assafbar2/queuelab)

### Promise Ledger

Checks whether a customer can actually use what shipped. Built, enabled, and verified are three facts.

Engineering can close the ticket. The changelog can say the feature is generally available. The customer can still be blocked. Promise Ledger checks the original promise against the evidence, and a human approves the update before anything sends.

[Try it live](https://promise-ledger-chi.vercel.app/app) · [Code](https://github.com/assafbar2/promise-ledger)

### Support Machine evals

Eval harness for The Support Machine skill: function checks, pass@k, versioned judge.

Fifteen operator traps, deterministic checks, and a versioned judge. The question is whether loading the skill stops a model from falling into those traps.

[Code](https://github.com/assafbar2/support-machine-evals)

## Projects by subject

### Customer success & support

- [The Support Machine](https://assafbar2.github.io/the-support-machine/): A field guide to running AI support. ([code](https://github.com/assafbar2/the-support-machine))
- [QueueLab](https://assafbar2.github.io/queuelab/post-training/): Open-source support post-training experiment and companion to *The Support Machine* (SmolLM2 1.7B: 0/60 to 53/60 evidence-backed decisions). ([code](https://github.com/assafbar2/queuelab))
- [Promise Ledger](https://promise-ledger-chi.vercel.app/app): Checks whether a customer can actually use what shipped. Built, enabled, and verified are three facts. ([code](https://github.com/assafbar2/promise-ledger))
- [Support Machine evals](https://github.com/assafbar2/support-machine-evals): Eval harness for The Support Machine skill: function checks, pass@k, versioned judge.
- [NominalX](https://nominalx.vercel.app): Zero-LLM, three-gate flight-readiness system for enterprise deployments: Flight Check, Static Fire, Crew Drill, and signed handover dossiers. ([code](https://github.com/assafbar2/nominalX))
- [RECEIPT](https://github.com/assafbar2/receipt): Check what an agent did before retrying.
- [Stage Manager (CALL-E)](https://assafbar2.github.io/customer-success-voice-signal-hackathon/): Call the account owner when a decision can’t wait. ([code](https://github.com/assafbar2/customer-success-voice-signal-hackathon))
- [fcli](https://github.com/assafbar2/fcli): Test Fin answers and triage Intercom tickets from the terminal.
- [barnirhired](https://barnirhired.com/): Find jobs in technical, customer-facing teams.

### AI & developer tools

- [Agent Switchboard](https://agentswitchboard.dev): A directory of 1,606 agents, MCP servers, and agent tools. ([code](https://github.com/assafbar2/agentswitchboard.dev))
- [Suspect Memories](https://github.com/assafbar2/suspect-memories): Find the saved memory that broke an agent.
- [Moonloop](https://moonloop-lab.vercel.app/): Can an agent win and still fail its assignment? A playground for evaluating instruction adherence, decision-making and counterfactual replay. Disguised as a slot machine. ([code](https://github.com/assafbar2/moonloop) · [experiment notes](https://github.com/assafbar2/assafbar2/blob/main/PROJECTS.md#moonloop))
- [Greenroom](https://github.com/assafbar2/greenroom): Put a question to a panel of AI models.
- [Ground Truth](https://ground-truth-gamma.vercel.app): Compare five AI-written takes on one news story. ([code](https://github.com/assafbar2/ground-truth))
- [Flux](https://github.com/assafbar2/flux-hackathon-2026): Help a new hire pick their first GitLab issue.
- [Sentry Playground](https://playground-eight-lovat.vercel.app): Trigger a React error and see what Sentry captures. ([code](https://github.com/assafbar2/Sentry-Playground))
- [Muse connector (unofficial)](https://unofficial-sentry-muse-connector.vercel.app): A prototype Sentry connector for Meta Muse. ([code](https://github.com/assafbar2/unofficial-sentry-muse-connector))

### Computer Science

- [Mainframe Lab](https://assafbar2.github.io/mainframe-assembly-lab/): Run IBM assembly one instruction at a time. ([code](https://github.com/assafbar2/mainframe-assembly-lab))
- [VMS LSE](https://assafbar2.github.io/vms-lse-pascal/): Write, compile, and run Pascal in a VAX/VMS-style editor. ([code](https://github.com/assafbar2/vms-lse-pascal))
- [Ada Revival](https://github.com/assafbar2/ada-revival): Write Ada and prove it correct with SPARK.
- [Ada Quest](https://assafbar2.github.io/ada-quest/): Learn Ada and SPARK by fixing small bugs. ([code](https://github.com/assafbar2/ada-quest))
- [Logo](https://assafbar2.github.io/logo-v2/): Program the Logo turtle, as on early home computers. ([code](https://github.com/assafbar2/logo-v2))

### Games & simulations

- [Swarm](https://github.com/assafbar2/swarm): Simulate 2,000 synthetic customers over 24 months and watch the floor react.
- [Rumor Room](https://assafbar2.github.io/Rumor-Room-Muse-Edition/): Investigate a fictional scandal and spot the lie. ([code](https://github.com/assafbar2/Rumor-Room-Muse-Edition))
- [Conflict: 2027](https://conflict-2027.vercel.app/): Negotiate a peace that holds for 48 turns.
- [Prime Suspects](https://assafbar2.github.io/prime-suspects/): Find one culprit among twelve numbers in five probes. ([code](https://github.com/assafbar2/prime-suspects))
- [Odometer](https://odometer-game.vercel.app): A playable number puzzle.

### Personal wellbeing

- [NowPath](https://nowpath-bice.vercel.app): Prepare a grounding routine for a difficult moment. ([code](https://github.com/assafbar2/NowPath))
- [Vessel](https://github.com/assafbar2/Vessel): A writing space for working through difficult thoughts.

---

[Project descriptions, demos, and downloads](PROJECTS.md) · [barnir.co](https://barnir.co)
