# Skill adoption catalog

This tracks which skills from this repo (Paweł Huryn's `product-engineering`, MIT) are linked into **skills-central**, my single hub for skills. My core skills are the Mahesh Yadav–derived ones in skills-central (book-sim-lab, idea-evaluator, market-research, prd, prd-evaluator, user-research). They are never overwritten. A skill from this repo joins them only after it passes a trial.

**Status flow:** `trial` (linked, being tested) → `adopted` (permanent) or `dropped` (unlinked; the files stay in this clone). `parked` means not linked and not being trialed yet.

**How a skill gets linked:** a junction `skills-central\skills\<name>` → this clone. To unlink, delete the junction and run `skills-central\scripts\sync-skills.ps1`.

**Review loop:** a reminder email with this catalog goes out on the 1st and 15th of each month. Reply with `adopt: …`, `delete: …` or `keep trialing: …`.

## Tier 1: PM core (trial now)

| Skill | Pack | What it does | Overlaps a Mahesh skill? | Status | Trial prompts (pass = output I'd use at work with light edits) |
|---|---|---|---|---|---|
| propose | product | Researches an idea and proposes what to build, with sources and key screens | idea-evaluator (partial). Mahesh's judges *if* the idea is right for agentic AI; this one proposes *what* to build | trial | "Is a self-serve delivery-exception portal for small shippers worth building?" |
| competitor-analysis | product | Competitors and substitutes, strengths and weaknesses, where to differentiate | market-research (partial) | trial | "Competitive brief: last-mile delivery tracking vs UPS, DHL, Amazon Logistics" |
| market-segments | product | 3–5 customer segments with jobs, pains and product fit | none | trial | "Segments for an AI customs-documentation assistant" |
| beachhead-segment | product | Picks the first segment to win (pain, willingness to pay, winnable share, referrals) | none | trial | "Which of those segments should we launch with first?" |
| value-proposition | product | 6-part value proposition (Who, Why, What before, How, What after, Alternatives) | none | trial | "Value proposition for proactive delay notifications to B2B shippers" |
| value-curve | product | Blue Ocean value curve on one segment's top needs, plus price | none | trial | "Value curve: our tracking vs two competitors for SMB shippers" |
| growth-loops | product | Designs growth loops that compound (viral, usage, collaboration, UGC, referral) | none | trial | "Growth loops for an internal PM-tools adoption program" |
| work-humanizer | work-humanizer | Edits AI-sounding work writing to read as human-written, keeping the meaning | none | trial | Run it on a PRD section drafted by the prd skill |

## Tier 2: building with agents (parked; trial when I start building)

| Skill | Pack | What it does | Status |
|---|---|---|---|
| agent-instructions | agent-harness | Writing CLAUDE.md / AGENTS.md rules that actually get followed | parked |
| handover | agent-harness | Handover note a fresh session starts from (`/handover` only) | parked |
| retro | agent-harness | Turns a session's friction into a setup improvement (`/retro` only) | parked |
| flight-deck | agent-harness | Status reports for long agent work that must survive compaction | parked |
| guardrail-hooks | agent-harness | Turns a repeatedly broken rule into a hook or permission | parked |
| windows-agent-shell | agent-harness | Git Bash / PowerShell quoting, encoding and CRLF problems on Windows | parked |
| delegation | agent-teams | Briefing and verifying subagents or other CLIs (Codex, Gemini, Grok) | parked |
| app-lifecycle | app-stack | SaaS stages from idea to production, each with a done-when | parked |
| ui-design | app-stack | Design system, colour, type and components for product screens | parked |
| document-app | ai-shipping | Writes or checks an app's system docs from its code | parked |
| shipping-artifacts | ai-shipping | Docs that make an AI-built app reviewable for handoff or audit | parked |
| intended-vs-implemented | ai-shipping | Audits AI-built code against its docs and permissions | parked |

## Tier 3: stack-specific engineering (parked; not linked)

Kept in this clone for reference: clerk-production, supabase-production, embedded-agents, mcp-server, environments, legal-pages, transactional-email, product-analytics, saas-authorization, uptime-monitoring, release-gate, test-harness, derive-tests, static-audit, independent-review, ship-check, start-here.

## Skipped

| Skill | Why |
|---|---|
| code-review | Same name as Claude Code's built-in `/code-review`. Only link it under a new name if it's ever needed. |

## Decision log

| Date | Change |
|---|---|
| 2026-12-01 | Catalog created. Tier 1 (8 skills) linked for trial. |
