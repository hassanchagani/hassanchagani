# Hi, I'm Hassan

I lead AI-native software delivery (AI DevEx) at Capital One. My goal is to give builders superpowers with AI tools today while building toward an AI-native software factory. Previously, I led AI Strategy and Enablement for Small Business Cards & Payments.

I am a product leader without a traditional software engineering background. Outside of work, I build, run, and evaluate personal multi-agent systems hands-on so I know what holds up in practice.

## How I think about AI delivery

Most AI adoption stalls when teams drop a model in without the workflows, guardrails, and context around it. I do not frame reliability as "trusting" AI. An agent earns autonomy through confidence measured on accuracy and quality, tracked per task. Autonomy expands where the evidence holds and pulls back where it does not. Defining what quality means for each task takes most of the work.

## What I'm building

### Public sandbox: card-fee-calculator
A small Python library for card processing fees with tests, CI, and an `AGENTS.md` file. I use [card-fee-calculator](https://github.com/hassanchagani/card-fee-calculator) as a public sandbox for testing software-factory workflows.

### Always-on personal agent host
I run an always-on Mac Mini that executes scheduled agent workflows (Hermes, OpenClaw, Claude Code, Codex, and Ollama) while I drive interactive builds from my laptop.

### Shared context across agents via MCP
A git-backed store of markdown notes served over an MCP server with progressive disclosure: a short briefing points to deeper files that agents load only when needed. Keeping one curated context layer lets multiple coding agents and cloud assistants stay aligned without copying prompts across tools.

### Governed coding-run delegation
One broker dispatches coding runs across Claude Code, Codex, and Google Antigravity CLI. Each run requires my explicit approval, executes in an isolated git worktree with time and spend caps, and reports back through a webhook when it finishes.

### Coding-agent evals and bake-offs
I run structured comparisons across Claude Code, Codex, and Antigravity on real repo tasks such as CI repair, lint and API fixes, and UI changes with blind screenshot review and archived diffs. This is personal evaluation practice to see where each harness actually works.

### One instruction layer across tools
I consolidate my agent instructions into a single master `AGENTS.md`, thin tool-specific overrides like `CLAUDE.md`, and a separate private-context layer. Treating instructions as a governance layer cuts drift across machines and tools, though seams still remain where individual tools expect their own format or manual updates.

### Personal ops automation
Scheduled agents handle daily engineering-blog and news digests, inbox and LinkedIn triage, browser and form workflows, a PDF-parsing personal finance app, and a gift-finder app.

### Early Childhood Education Game (planned rebuild)
A Pokemon-style educational RPG inspired by Montessori three-period lessons, built around exploration, quiz battles, and positive feedback through XP and rewards. I started on Phaser 3 and later tried building an expanded version through the Unreal Engine MCP, which is when my MacBook Pro crashed. Given how heavy Unreal Engine is, I am not going back to it and plan to rebuild the game on a lighter stack as a real-world test case for my local software factory.

## Community work

I co-lead the AI Training Hub for the Ismaili community (IPN), a national Train the Trainer program designed to move community members from AI consumers to AI builders. Courses include *Building an AI-Native Mindset*, *Everyone Can Code*, *Building Your First AI Agent*, and *Becoming a 100x Dev*.

## What I'm focusing on now

- Evaluating coding agents and defining task-level quality bars
- Shared agent memory and context governance across tools
- Local software-factory workflows with human-in-the-loop approvals and isolation

Connect on [LinkedIn](https://linkedin.com/in/hassanchagani).
