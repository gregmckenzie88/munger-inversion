# Munger Inversion Skill

A Claude Code skill that applies Charlie Munger's inversion technique to software projects. Instead of asking "how do I make this succeed?", it systematically identifies how a project could fail and designs specific safeguards against each failure mode.

## What It Does

When you're planning a software project, designing architecture, preparing a deployment, or making technical decisions, this skill guides Claude through a structured failure analysis:

1. **Understands your plan** and confirms alignment
2. **Inverts** -- brainstorms failure modes across 8 dimensions (technical, architectural, operational, data, security, process, user-facing, integration)
3. **Assesses severity** -- rates each failure by likelihood and impact
4. **Designs safeguards** -- proposes specific, actionable countermeasures proportional to the risk
5. **Delivers** -- a structured report with failure analysis, priority safeguards, and a pre-launch checklist

## Installation

```bash
claude skill add --from https://github.com/gregmckenzie88/munger-inversion
```

Or clone and add locally:

```bash
git clone https://github.com/gregmckenzie88/munger-inversion.git
claude skill add ./munger-inversion
```

## Usage

The skill triggers automatically when you ask Claude to analyze risks, identify failure modes, or stress-test a plan. Examples:

- "I'm building a REST API with Node.js and PostgreSQL for a multi-tenant SaaS app. What could go wrong?"
- "We need to migrate our auth from sessions to JWT tokens with zero downtime. What failure modes should I be worried about?"
- "Help me do a pre-mortem on this Stripe billing integration."

## Benchmark Results

Tested across 3 realistic software project scenarios (SaaS API, auth migration, payment integration), comparing with-skill vs baseline (no skill):

| Metric | With Skill | Without Skill | Delta |
|--------|-----------|---------------|-------|
| **Pass Rate** | 100% | 56% | +44% |
| **Avg Time** | 133s | 103s | +30s |
| **Avg Tokens** | 16.6k | 13.7k | +2.9k |

The skill consistently adds:
- Structured output format (Plan Summary, numbered Failure Analysis, Priority Safeguards, Pre-Launch Checklist)
- Severity ratings (Likelihood/Impact) on every failure mode
- Actionable checkbox checklist for pre-launch verification

The baseline produces strong content (identifies real risks, gives good safeguards) but in inconsistent formats. The skill adds ~30 seconds and ~3k tokens per run for reliable structural consistency.

### Assertions Tested

| Assertion | With Skill | Without Skill |
|-----------|-----------|---------------|
| Structured sections (Plan Summary, Failure Analysis, Priority Safeguards, Checklist) | 3/3 | 0/3 |
| Identifies 5+ distinct failure modes | 3/3 | 3/3 |
| Likelihood/Impact ratings on each failure | 3/3 | 1/3 |
| Concrete, actionable safeguards | 3/3 | 3/3 |
| Pre-launch checklist with checkboxes | 3/3 | 0/3 |
| Domain-specific risk identified | 3/3 | 3/3 |

## License

MIT
