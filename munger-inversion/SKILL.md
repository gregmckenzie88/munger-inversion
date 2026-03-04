---
name: munger-inversion
description: Apply Charlie Munger's inversion technique to software projects — systematically identify how a project, feature, migration, or deployment could fail, then design specific safeguards against each failure mode. Use this skill whenever the user is planning a software project, designing architecture, preparing a deployment or migration, launching a feature, making technical decisions, or any time they want to stress-test a plan. Also trigger when the user mentions "inversion", "pre-mortem", "failure modes", "what could go wrong", "risk analysis", or asks you to review a plan for weaknesses.
---

# Munger Inversion for Software Projects

Charlie Munger's inversion principle: instead of asking "how do I make this succeed?", ask **"how could this fail?"** — then systematically prevent each failure. This works because humans are better at spotting problems than predicting success, and because preventing known failure modes is more tractable than optimizing for an abstract notion of "good."

## When to Apply

Use inversion when the user is:
- Planning a new feature, service, or system
- Preparing a deployment, migration, or infrastructure change
- Making an architectural or technology choice
- Reviewing an existing plan or design
- Starting a project and wanting to de-risk it

## The Process

### Step 1: Understand the Plan

Before inverting, make sure you understand what the user is trying to accomplish. Read relevant files, ask clarifying questions if the scope is ambiguous. You need a concrete picture of what "success" looks like before you can invert it.

Summarize the plan back to the user in 2-3 sentences to confirm alignment.

### Step 2: Invert — Brainstorm Failure Modes

Now imagine it's 6 months from now and the project has failed catastrophically. Work backward: what went wrong?

Think across these dimensions (not all will apply to every project — use judgment):

- **Technical failures**: Bugs, data corruption, race conditions, memory leaks, integration breakdowns, performance degradation under load
- **Architectural failures**: Wrong abstraction, premature optimization, tight coupling that blocks future changes, scalability walls, choosing a technology that gets abandoned
- **Operational failures**: Deployment goes sideways, monitoring gaps mean you don't notice problems, no rollback plan, configuration drift between environments
- **Data failures**: Data loss, inconsistent state, migration corrupts records, backups that don't actually work, schema changes that break downstream consumers
- **Security failures**: Injection vulnerabilities, exposed secrets, insufficient auth, privilege escalation, dependency with known CVEs
- **Process failures**: Unclear ownership, no testing strategy, knowledge silos (one person leaves and nobody knows how it works), scope creep that delays delivery indefinitely
- **User-facing failures**: Feature doesn't solve the actual problem, confusing UX leads to errors, edge cases that crash the experience, accessibility gaps
- **Integration failures**: Third-party API changes, rate limits hit in production, webhook delivery failures, version incompatibilities

Be specific to the user's actual project — generic risks like "it might have bugs" aren't useful. Tie each failure to something concrete about their plan.

### Step 3: Assess Severity

For each failure mode, briefly assess:
- **Likelihood**: How probable is this? (Low / Medium / High)
- **Impact**: If it happens, how bad is it? (Low / Medium / High / Critical)

Focus attention on the high-likelihood and high-impact quadrant, but don't ignore low-probability catastrophic risks (these are the ones that kill projects because nobody planned for them).

### Step 4: Design Safeguards

For each significant failure mode, propose a concrete, actionable safeguard. Safeguards should be proportional to the risk — don't propose a week of work to guard against a minor inconvenience.

Good safeguards are:
- **Specific**: "Add a database migration rollback script that restores the previous schema" not "have a rollback plan"
- **Actionable**: Something the team can actually do, not a vague aspiration
- **Preventive or detective**: Either stop the failure from happening, or ensure you'll notice quickly if it does
- **Proportional**: The cost of the safeguard should be less than the expected cost of the failure

Types of safeguards to consider:
- Automated tests targeting the specific failure scenario
- Monitoring and alerting for early warning signs
- Circuit breakers and graceful degradation
- Rollback procedures and feature flags
- Code review checklists for the specific risk area
- Documentation of decisions and their rationale
- Incremental rollout strategies (canary, blue-green, feature flags)
- Data validation and integrity checks
- Timeout and retry policies with backoff

### Step 5: Deliver the Analysis

Present the analysis in this structure:

```
## Plan Summary
[2-3 sentence summary of what the user is building/doing]

## Failure Analysis

### 1. [Failure Mode Name]
**What goes wrong**: [Concrete description of the failure scenario]
**Likelihood**: [Low/Medium/High] | **Impact**: [Low/Medium/High/Critical]
**Safeguard**: [Specific, actionable prevention or detection measure]

### 2. [Next failure mode...]
...

## Priority Safeguards
[Top 3-5 safeguards ranked by importance — these are the ones to implement first]

## Pre-Launch Checklist
- [ ] [Actionable item derived from the safeguards]
- [ ] [Another item]
- [ ] ...
```

Order failure modes by severity (highest impact + likelihood first). The priority safeguards section gives the user a clear starting point — they shouldn't need to implement everything at once.

## Principles

- **Be specific, not generic.** "The database might go down" is useless. "If the users table exceeds 10M rows, the unindexed `last_login` query in the dashboard will timeout, causing the admin panel to show a blank page" is useful.
- **Think like a pessimist, plan like an optimist.** The failure brainstorm should be ruthlessly negative. The safeguards should be practical and achievable.
- **Proportionality matters.** A weekend hackathon project doesn't need the same rigor as a banking system migration. Scale the analysis to match the stakes.
- **Surface non-obvious risks.** The user probably already knows the obvious ones. Your value is in finding the failures they haven't considered — second-order effects, interaction between components, edge cases in the deployment process itself.
- **Respect the user's context.** If they're a solo developer, don't suggest "establish a 3-person on-call rotation." If they're shipping to millions of users, don't skip operational concerns.
