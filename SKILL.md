---
name: sdp
description: State-Centric Decision Process — a structured execution framework that decomposes tasks into verifiable predicate chains. Before acting, the agent proposes a chain of observable, falsifiable state predicates from current state to goal. Each action targets one predicate. Validation checks whether observations satisfy predicates. On repeated failure, replan from current state. Use when tasks involve ≥3 independently verifiable steps, when the goal is clear but the path is uncertain, or when failure cost is high.
---

# State-Centric Decision Process (SDP)

> **首要原则：初次分析时，只给思考建议，不行动。** 当用户要求"先思考不行动"或首次使用 SDP 分析问题时，只执行 Propose 和 Validate 两个阶段——提出谓词链、验证当前状态、给出诊断。不进入 Realize（执行动作）。用户确认后再行动。

> Based on Jeong et al., *State-Centric Decision Process*, arXiv:2605.12755v1, May 2026.

## The Core Problem

Language environments (terminals, browsers, APIs) emit raw text, not states. They provide none of the four objects MDP analysis requires: a state space, an observation-to-state mapping, certified transitions, or a termination criterion. Reactive agents select actions directly from observations without constructing explicit states, which means they cannot distinguish "I am on the right path" from "I am lost."

SDP fixes this by having the agent construct all four MDP inputs at runtime, predicate by predicate.

## When to Use

**Trigger:** User invokes `/sdp`, or says "use SDP", "调用sdp的skill", or the task has ≥3 independently verifiable steps.

**Good fits:**
- Multi-step implementation tasks where each step can be verified
- Tasks with a clear goal but uncertain path
- High-cost failures (cannot afford blind retries)
- Debugging where the root cause is unclear
- Any task where the user asks for structured execution

**Skip when:**
- Single-action tasks ("open this file", "what does X do")
- Purely conversational/informational requests
- The task is already well-structured by another skill (e.g., `executing-plans`)

## The Four Operators

### Propose

```
Input:  (current state s_t, goal g)
Output: predicate chain (ŝ_{t+1}, ŝ_{t+2}, ..., ŝ_n = g)
```

Generate 5–10 natural-language predicates from current state to goal. Every predicate MUST be:
- **Observable** — can be checked against environment output (file contents, exit codes, command output, page state)
- **Falsifiable** — it is clear what would constitute failure
- **Incremental** — each predicate represents one observable change from the previous

Good predicates:
- `P₁: the repo is cloned and pyproject.toml exists at the expected path`
- `P₂: pip install exits with code 0 and no dependency errors`
- `P₃: the CLI responds to --help with a non-empty usage message`

Bad predicates:
- `understand the codebase` (not observable)
- `try a few approaches` (describes behavior, not state)
- `make progress` (not falsifiable)

### Realize

```
Input:  (current state s_t, target predicate ŝ_{t+1})
Output: action a_t
```

Select the minimal sufficient action to make ŝ_{t+1} true. One predicate at a time. Call any available tool — Bash, Edit, Write, API calls, etc.

### Validate

```
Input:  (predicate chain tail (ŝ_{t+1}, ..., ŝ_n), environment observation o)
Output: integer k ∈ [0, n-t]
```

Check how many consecutive predicates the observation satisfies:
- `k = 0`: observation does not satisfy ŝ_{t+1} → action failed
- `k ≥ 1`: k consecutive predicates are now satisfied (cascade — one action discharged multiple targets)

Be strict. k is a lower bound: prefer `k = 0` over false `k = 1`.

**Separate failure sources:**
- `k = 0` then retry succeeds → execution failure (wrong action), auto-corrected
- `k = 0` after retry budget exhausted → planning failure (unreachable predicate), trigger Replan

### Replan

```
Input:  (current state s_t, goal g, trajectory τ_t)
Output: new predicate chain (ŝ_{t+1}, ..., ŝ_n)
```

When retry budget is exhausted for a predicate, discard the remaining plan tail and generate a new chain from the current certified state to the goal.

Rules:
- Start from s_t (not s₀) — respect already-certified states
- Diagnose why the chain broke: predicate too strong? missing intermediate state? goal unreachable?
- The new chain MUST differ substantively from the failed chain
- Replan has cost — only trigger after budget exhaustion, not on first failure

## Execution Loop

```
state = s₀
plan = Propose(state, goal)
retry_count = 0
replan_count = 0
B = 2          # retry budget per predicate
REPLAN_MAX = 3  # replan budget for the whole task

while not (state ⊧ goal):
    action = Realize(state, plan[0])
    obs = env(action)
    k = Validate(obs, plan)

    if k >= 1:
        state = plan[k-1]      # last satisfied predicate
        plan = plan[k:]         # truncate satisfied portion
        retry_count = 0
    else:
        retry_count += 1
        if retry_count > B:
            replan_count += 1
            if replan_count > REPLAN_MAX:
                announce degradation to best-effort mode
                break
            plan = Replan(state, goal, trajectory)
            retry_count = 0
```

## Key Properties

**Cascade:** One action can satisfy multiple predicates at once. This is not a bug — it means the plan had more granularity than needed, which is safer than the reverse.

**Certified trajectories:** The run produces `(s₀, a₀, s_{t₁}, a_{t₁}, ..., s_T ⊧ g)` where each transition is verified. Failed runs still certify a prefix — you know exactly where progress stopped.

**Separate timescales:** Execution errors (wrong action) vs planning errors (wrong predicate) are corrected at different levels. Execution errors trigger retry (same predicate, different action). Planning errors trigger replan (new predicate chain).

## Output Format

After each step, report:

```
k=N  predicate status:
  ✅ ŝ_{t+1}: <predicate text>
  ✅ ŝ_{t+2}: <predicate text>
  ⏳ ŝ_{t+3}: <next target>
  ...
  ⬜ ŝ_n: goal
```

On completion, summarize the certified trajectory and the four MDP objects produced:
- **S:** the state space (all certified predicates)
- **φ:** the Validate calls (observation → k)
- **Transitions:** certified (s, a, s') tuples
- **Termination:** s_T ⊧ g
