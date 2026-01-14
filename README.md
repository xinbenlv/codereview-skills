Agent Skills for Code Review.

These skills follow the [Agent Skills specification](https://agentskills.io/specification) so they can be used by any skills-compatible agent, including Claude Code and Codex CLI.

## Overview

This plugin provides a comprehensive code review system modeled after industry-leading tools like CodeRabbit, Cursor BugBot, and Greptile. It uses an **Orchestrator + Specialists** architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                  codereview-orchestrator                     │
│                (Triage & Route - nothing else)               │
└──────────────────────────┬──────────────────────────────────┘
                           │
     ┌───────┬───────┬─────┴─────┬───────┬───────┬───────┐
     ▼       ▼       ▼           ▼       ▼       ▼       ▼
┌─────────┐ ┌─────┐ ┌─────┐ ┌─────────┐ ┌─────┐ ┌─────┐ ┌─────┐
│security │ │ api │ │data │ │concurr. │ │perf │ │test │ │style│
└─────────┘ └─────┘ └─────┘ └─────────┘ └─────┘ └─────┘ └─────┘
```

## Installation

### Marketplace

```
/plugin marketplace add xinbenlv/codereview-skills
/plugin install codereview@codereview-skills
```

### Manually

#### Claude Code

Add the contents of this repo to a `/.claude` folder in your project root (or whichever folder you're using with Claude Code). See more in the [official Claude Skills documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

#### Codex CLI

Copy the `skills/` directory into your Codex skills path (typically `~/.codex/skills`). See the [Agent Skills specification](https://agentskills.io/specification) for the standard skill format.

## Skills

### 🎯 Orchestrator

| Skill | Description | Use When |
|-------|-------------|----------|
| **codereview-orchestrator** | Triage, assess risk, route to specialists. Does NOT review code. | Entry point for all reviews |

### 🔍 Specialists

| Skill | Modeled After | Focus Area | Trigger |
|-------|---------------|------------|---------|
| **codereview-security** | Cursor BugBot | Vulnerabilities, auth, injection, secrets | Auth, input, API calls |
| **codereview-correctness** | - | Logic bugs, error handling, edge cases | Core business logic |
| **codereview-api** | - | Contracts, breaking changes, versioning | Routes, endpoints, schemas |
| **codereview-data** | - | Migrations, queries, transactions | Database, models |
| **codereview-concurrency** | - | Retries, idempotency, distributed systems | Async, workers, queues |
| **codereview-performance** | - | O(n²), N+1, memory leaks, caching | Loops, queries, I/O |
| **codereview-observability** | - | Logging, metrics, tracing, alerting | Monitoring code |
| **codereview-testing** | - | Coverage, quality, determinism | Test files |
| **codereview-style** | - | Readability, maintainability, docs | All files (final pass) |
| **codereview-config** | - | Secrets, feature flags, environment | Config, env files |
| **codereview-architect** | Greptile | Blast radius, dependencies, patterns | Core utilities, shared libs |

### 📋 Methodology

| Skill | Description |
|-------|-------------|
| **general-codereview** | Google's classic 5-step methodology: Pre-screen → Understand → Verify → Optimize → Check |

## Recommended Workflow

### Quick Review
```
1. Run codereview-orchestrator (triage & route)
2. Run recommended specialists in order
```

### Comprehensive Review
```
1. codereview-orchestrator   → Triage and generate plan
2. codereview-security       → Security issues
3. codereview-correctness    → Logic bugs
4. codereview-api            → Contract changes
5. codereview-data           → Database safety
6. codereview-concurrency    → Distributed concerns
7. codereview-performance    → Optimization
8. codereview-testing        → Test coverage
9. codereview-style          → Final cleanup
```

## Finding Schema

All specialist skills output findings in a consistent format:

```json
{
  "severity": "blocker|major|minor|nit",
  "category": "security|correctness|performance|...",
  "evidence": {
    "file": "path/to/file.ts",
    "line": 42,
    "snippet": "problematic code"
  },
  "impact": "What breaks or what's the risk",
  "fix": "Suggested change",
  "test": "What test would catch this"
}
```

## Feature Matrix

| Feature | Orchestrator | Security | Correct | API | Data | Concur | Perf | Observe | Test | Style | Config |
|---------|:------------:|:--------:|:-------:|:---:|:----:|:------:|:----:|:-------:|:----:|:-----:|:------:|
| PR Summary | ✅ | | | | | | | | | | |
| Risk Assessment | ✅ | | | | | | | | | | |
| Specialist Routing | ✅ | | | | | | | | | | |
| SQL Injection | | ✅ | | | | | | | | | |
| XSS/SSRF | | ✅ | | | | | | | | | |
| Auth Bypass | | ✅ | | | | | | | | | |
| Secret Detection | | ✅ | | | | | | | | | |
| Logic Bugs | | | ✅ | | | | | | | | |
| Error Handling | | | ✅ | | | | | | | | |
| Edge Cases | | | ✅ | | | | | | | | |
| Breaking Changes | | | | ✅ | | | | | | | |
| API Versioning | | | | ✅ | | | | | | | |
| Migration Safety | | | | | ✅ | | | | | | |
| Query Performance | | | | | ✅ | | | | | | |
| Transaction Safety | | | | | ✅ | | | | | | |
| Retry Logic | | | | | | ✅ | | | | | |
| Idempotency | | | | | | ✅ | | | | | |
| Race Conditions | | | | | | ✅ | | | | | |
| N+1 Detection | | | | | | | ✅ | | | | |
| Memory Leaks | | | | | | | ✅ | | | | |
| Caching | | | | | | | ✅ | | | | |
| Logging Quality | | | | | | | | ✅ | | | |
| Metrics Coverage | | | | | | | | ✅ | | | |
| Tracing | | | | | | | | ✅ | | | |
| Test Coverage | | | | | | | | | ✅ | | |
| Flaky Tests | | | | | | | | | ✅ | | |
| Code Readability | | | | | | | | | | ✅ | |
| Documentation | | | | | | | | | | ✅ | |
| Secret Management | | | | | | | | | | | ✅ |
| Feature Flags | | | | | | | | | | | ✅ |

## Comparison with Industry Tools

| Feature | This Plugin | CodeRabbit | BugBot | Greptile |
|---------|:-----------:|:----------:|:------:|:--------:|
| PR Summary | ✅ | ✅ | | |
| Interactive Chat | ❌ | ✅ | | |
| Security Analysis | ✅ | ✅ | ✅ | |
| Deep Context | ✅ | | | ✅ |
| Auto-fix Patches | ⚠️ Manual | ✅ | | |
| Low False Positives | ✅ | | ✅ | |
| Self-hosted | ✅ | | | |
| Customizable | ✅ | | | |

## License

MIT

## Author

Zainan Victor Zhou

---

*Based on "5 steps to perform code reviews at Google" (2013) and modern code review tools like CodeRabbit, Cursor BugBot, and Greptile.*
