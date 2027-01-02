# Project index

[Back to selected work](README.md)

## Customer success & support

- **[The Support Machine](https://assafbar2.github.io/the-support-machine/)**. A free field guide to operating AI customer support. The Second Edition adds six chapters on organizational resistance, build versus buy, customer agents, action receipts, recovery, and continuing evaluation. 29 chapters, 10 illustrations, 80 prompts, two AI skills. [Read online](https://assafbar2.github.io/the-support-machine/book.html) · [PDF](https://assafbar2.github.io/the-support-machine/the-support-machine-second-edition.pdf) · [Edition notes](https://assafbar2.github.io/the-support-machine/notes.html) · [Install the skill](https://assafbar2.github.io/the-support-machine/skill.html) · [Source](https://github.com/assafbar2/the-support-machine) · [Cover artwork](https://assafbar2.github.io/the-support-machine/assets/second-edition-social.png).
- **[NominalX](https://nominalx.vercel.app)**. Sales says the account is green; nothing is nominal until telemetry proves it. A zero-LLM, three-gate flight-readiness system (Flight Check, Static Fire fault injection, Crew Drill) with a real CLI, browser cockpit, and SHA-256 signed handover dossiers. [Thesis](https://github.com/assafbar2/nominalX/blob/main/THESIS.md) · [Source](https://github.com/assafbar2/nominalX).
- **[QueueLab](https://assafbar2.github.io/queuelab/post-training/)**. An open-source support post-training experiment and companion to *The Support Machine*. Fine-tuned LoRA adapters on 200 synthetic investigations: SmolLM2 1.7B improved from 0/60 to 53/60 evidence-backed decisions on 60 held-out scenarios, while Falcon 90M reached 3/60 and failed the bar. [Scorecard](https://github.com/assafbar2/queuelab/blob/main/reports/post-training-2026-11-20/README.md#measured-results) · [Source](https://github.com/assafbar2/queuelab).
- **[Promise Ledger](https://promise-ledger-chi.vercel.app/app)**. Checks whether a customer can actually use what shipped. Built, enabled, and verified are three facts. [Source](https://github.com/assafbar2/promise-ledger).
- **[Support Machine evals](https://github.com/assafbar2/support-machine-evals)**. Eval harness for The Support Machine skill: function checks, pass@k, versioned judge.
- **[RECEIPT](https://github.com/assafbar2/receipt)**. A support agent crashed after attempting an action. Check what happened before retrying.
- **[Stage Manager (CALL-E)](https://assafbar2.github.io/customer-success-voice-signal-hackathon/)**. When an account needs a decision, call the person who owns it, not the customer. [Source](https://github.com/assafbar2/customer-success-voice-signal-hackathon).
- **[fcli](https://github.com/assafbar2/fcli)**. Test Fin answers and check urgent Intercom tickets from the terminal.
- **[barnirhired](https://barnirhired.com/)**. A job-fit tool for people looking for technical, customer-facing roles. Live; source private.

## AI & developer tools

- **[Agent Switchboard](https://agentswitchboard.dev)**. A directory of 1,606 agents, MCP servers, and agent tools, with MCP and webMCP. [Source](https://github.com/assafbar2/agentswitchboard.dev).
- **[Suspect Memories](https://github.com/assafbar2/suspect-memories)**. A hackathon prototype that traces an agent’s regression to the memory that caused it.
- **[Moonloop](https://moonloop-lab.vercel.app/)**. Audit an agent’s decisions, then change one instruction and replay the same draws. [Experiment notes](#moonloop) · [Source](https://github.com/assafbar2/moonloop).
- **[Greenroom](https://github.com/assafbar2/greenroom)**. Ask a panel of models to debate a question before you choose an answer.
- **[Ground Truth](https://ground-truth-gamma.vercel.app)**. Compare five AI-written editorial perspectives on the same news topic. [Source](https://github.com/assafbar2/ground-truth).
- **[Flux](https://github.com/assafbar2/flux-hackathon-2026)**. A hackathon build that helps a new hire find who owns what and which GitLab issue to take first.
- **[Sentry Playground](https://playground-eight-lovat.vercel.app)**. Trigger errors in an instrumented React app and see what Sentry captures. [Source](https://github.com/assafbar2/Sentry-Playground).
- **[Muse connector (unofficial)](https://unofficial-sentry-muse-connector.vercel.app)**. An independent sketch of a Sentry connector for Meta Muse. [Source](https://github.com/assafbar2/unofficial-sentry-muse-connector).

### Moonloop

*Same luck. Different words.* An agent evaluation playground disguised as a slot machine. Play chips only.

I told the agent to hold a seven. It held it for one spin, then let it go. If that mistake had won me 42 chips, would I have noticed?

The **Journal** lets you check the decisions against the original instruction. **What if?** lets you change one rule and replay the same draws. In a scripted five-spin example, holding the first pair costs 4 chips. Waiting for a pair of moons earns 204. Both runs follow their instructions perfectly.

That’s why I want two scores: **how the player did** and **whether the agent did its job**. A win alone can’t answer the second question.

[Play Moonloop](https://moonloop-lab.vercel.app/) · [Source and examples](https://github.com/assafbar2/moonloop) · [What’s next: agent scoring in v1.1](https://github.com/assafbar2/moonloop/blob/main/ROADMAP.md)

## Computer Science

- **[Mainframe Lab](https://assafbar2.github.io/mainframe-assembly-lab/)**. Step forward and backward through IBM assembly. [Source](https://github.com/assafbar2/mainframe-assembly-lab).
- **[VMS LSE](https://assafbar2.github.io/vms-lse-pascal/)**. A VAX/VMS-style Pascal editor, compiler, linker, and runtime. [Source](https://github.com/assafbar2/vms-lse-pascal).
- **[Ada Revival](https://github.com/assafbar2/ada-revival)**. An in-browser Ada playground with SPARK proofs.
- **[Ada Quest](https://assafbar2.github.io/ada-quest/)**. Learn Ada and SPARK by finding bugs in small programs. [Source](https://github.com/assafbar2/ada-quest).
- **[Logo](https://assafbar2.github.io/logo-v2/)**. A remake of the turtle programming environment from the early days of personal computing. [Source](https://github.com/assafbar2/logo-v2).

## Games & simulations

- **[Swarm](https://github.com/assafbar2/swarm)**. A 24-month customer-base simulation drawn as one continuous hand-drawn line: hatch up to 2,000 synthetic builders, make product or pricing moves, survive external shocks, and get a final report card.
- **[Rumor Room](https://assafbar2.github.io/Rumor-Room-Muse-Edition/)**. Ten fictional scandals, four research turns, one lie. [Source](https://github.com/assafbar2/Rumor-Room-Muse-Edition) · [Case study](https://www.barnir.co/builds/rumor-room) · [Original AI build](https://github.com/assafbar2/rumor-room#readme).
- **[Conflict: 2027](https://conflict-2027.vercel.app/)**. A hackathon-built political simulation: can you negotiate a peace that lasts 48 turns? Playable; source private.
- **[Prime Suspects](https://assafbar2.github.io/prime-suspects/)**. Twelve numbers in a lineup, one culprit, five probes. [Source](https://github.com/assafbar2/prime-suspects).
- **[Odometer](https://odometer-game.vercel.app)**. A number puzzle. Playable; source private.

## Personal wellbeing

- **[NowPath](https://nowpath-bice.vercel.app)**. Prepare a grounding routine you can follow one step at a time when things get difficult. [Source](https://github.com/assafbar2/NowPath).
- **[Vessel](https://github.com/assafbar2/Vessel)**. A writing environment for working through difficult thoughts.

---

Currently at [Sentry](https://sentry.io). Previously RapidAPI, Netomi, PubNub, and Zendesk. [barnir.co](https://barnir.co)
