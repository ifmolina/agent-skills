# audit-agent-docs

**AI agent instruction auditing focused on effectiveness, context consumption, and functional equivalence.**

`audit-agent-docs` is a read-only skill that analyzes an agentic system's instructions — skills, rules, guides, and linked documentation — to identify problems that affect agent decisions and cause unnecessary token consumption.

Its goal is not to produce shorter documentation at any cost, but to ensure that agents receive **the right instructions, at the right time, with the lowest possible cost**, without compromising functional, operational, or security guarantees.

## Table of contents

- [The problem it solves](#the-problem-it-solves)
- [What it audits](#what-it-audits)
- [Installation and usage](#installation-and-usage)
- [Execution workflow](#execution-workflow)
- [Identifying problems and proposing improvements](#identifying-problems-and-proposing-improvements)
- [Measuring documentation cost](#measuring-documentation-cost)
- [Audit report](#audit-report)
- [How to verify real-world efficiency](#how-to-verify-real-world-efficiency)
- [Guarantees and limitations](#guarantees-and-limitations)

## The problem it solves

Agentic software development projects accumulate instructions across multiple layers: global rules, repository documentation, context files, specialized skills, and operational guides.

As the system grows, several problems can emerge:

- Duplicated instructions across different documents.
- Conflicting or ambiguous rules.
- Skills triggered for tasks where they provide no value.
- Entire documents being read when a single section would suffice.
- Outdated, broken, or circular references.
- Documentation repeatedly loaded without a valid reason.
- Incomplete procedures or outcomes that cannot be verified.

These problems affect more than token consumption. They can also lead to incorrect decisions, repeated reads, additional tool calls, and inconsistent behavior across agents.

```mermaid
flowchart LR
    A["Global rules"] --> E["Agent context"]
    B["Repository instructions"] --> E
    C["Selected skills"] --> E
    D["Referenced documentation"] --> E
    E --> F["Decision and execution"]
    E -. "Redundancies, conflicts,<br/>and avoidable reads" .-> G["Additional cost and risk"]
    H["audit-agent-docs"] -. "Audits loading paths<br/>and decisions" .-> E
    H --> I["Measurable proposals<br/>and validation"]
```

The skill treats instructions as part of the system architecture: they should have clear responsibilities, selection mechanisms, scope boundaries, and quality controls.

## What it audits

| Dimension | What it analyzes |
| --- | --- |
| Redundancy | Textual duplicates and equivalent rules expressed in different ways. |
| Activation | Triggers that are too broad, missing, or select unnecessary instructions. |
| Precedence | Incompatible instructions and conflicts across scopes or authority levels. |
| Clarity | Ambiguities, missing exceptions, and steps without a verifiable outcome. |
| Dependencies | Broken, outdated, or circular references; inclusions and incoming links. |
| Context cost | Selection metadata, skill bodies, pointers, activated references, and repeated reads. |
| Functional equivalence | Whether alternatives preserve decisions, permissions, ordering, exceptions, stopping conditions, and checks. |
| Coverage | Which tasks, loading paths, and documents have been analyzed and which remain out of scope. |

### When to use it

- When adding new skills or rules to a repository.
- When token consumption increases in an agentic workflow.
- When different agents interpret the same rule differently.
- Before reorganizing the project's persistent context or second brain.
- As part of a periodic review of instruction-related technical debt.
- When investigating a behavioral regression associated with documentation changes.

### When not to use it

- To create a skill from scratch.
- To explain how a skill works without auditing it.
- To make a specific change that has already been defined.
- To automatically apply the proposed changes.

The audit is conducted in **read-only mode**. Original files remain unchanged.

## Installation and usage

The skill is distributed as a [`SKILL.md`](./SKILL.md) file. Install it in the skills location used by your agent or framework, preserving its name and selection metadata.

Minimum directory structure:

```text
audit-agent-docs/
├── SKILL.md
└── README.md
```

The exact directory, invocation syntax, scope resolution, and loading mechanism depend on the execution environment. Not all agents load instructions in the same way.

Once registered, request an audit by specifying the relevant paths or tasks. If none are provided, the skill will attempt to discover the entry-point instructions, skills, and linked rules within the available permissions.

### Example prompts

**Repository-wide audit:**

> Use audit-agent-docs to review the repository's global instructions, skills, and guides. Prioritize issues that increase context consumption without improving agent decisions.

**Development workflow audit:**

> Audit the instructions activated when an agent implements a user story, runs its tests, and performs the final review. Identify duplication, conflicts, and opportunities for on-demand loading.

**Targeted audit:**

> Analyze the skills in the skills/ directory and the rules they reference. Do not modify any files. Compare the current documentation cost with that of the proposed alternatives.

For more representative results, also provide execution traces, usage metrics, tool-call logs, or token data when available. They are not required for a static review, but are necessary to distinguish estimated savings from observed savings.

## Execution workflow

The workflow starts with lightweight exploration and increases its depth only when necessary.

```mermaid
flowchart TD
    A["1. Define objective and scope"] --> B["2. Discover entry points, metadata, and references"]
    B --> C["3. Select relevant tasks and loading paths"]
    C --> D["4. Read relevant sections and reconstruct context"]
    D --> E["5. Identify issues and gather evidence"]
    E --> F{"Could missing evidence change the proposal?"}
    F -->|Yes| G["Expand reading selectively"]
    G --> D
    F -->|No| H{"Is an improvement justified?"}
    H -->|No| N["Report findings and limitations"]
    H -->|Yes| I["6. Propose replacements or minimal diffs"]
    I --> J["7. Calculate before-and-after cost"]
    J --> K["8. Compare decisions and guarantees"]
    K --> L{"Is required behavior preserved?"}
    L -->|Yes| M["9. Prioritized improvement report"]
    L -->|No or uncertain| O["Reject the reduction or leave the decision pending"]
    O --> M
```

### 1. Define scope and reconstruct context

The skill starts with known paths or tasks. It then inspects names, sizes, descriptions, headings, and references before reading content in depth.

It prioritizes global entry points, instructions relevant to the task, and those whose higher usage can be justified. If frequency data is unavailable, it states the selection criteria used.

It selects a small set of tasks that covers the relevant loading paths, avoiding repeated analysis of equivalent scenarios.

For each task, it identifies:

- Which instructions are always loaded.
- Which instructions are activated on demand and why.
- Which documentation is consulted or reused.
- Which scopes, precedence rules, and inclusions the environment actually applies.

A reference to a file does not necessarily mean its entire content has been loaded into the context. This behavior must be verified or explicitly identified as a hypothesis if verification is not possible.

### 2. Reconstruct loading paths

The same rule may reach an agent through different paths. The analysis distinguishes the metadata used to select a skill from the full body of that skill.

```mermaid
flowchart TD
    T["Task: implement a user story"] --> A["Global instructions"]
    T --> B["Selection metadata"]
    B --> C{"Applicable skill?"}
    C -->|Yes| D["Skill body"]
    C -->|No| E["Do not load the skill body"]
    D --> F{"Is a reference needed?"}
    F -->|Yes| G["Read relevant content"]
    F -->|No| H["Continue without additional reading"]
    A --> I["Task context"]
    D --> I
    G --> I
    E --> I
    H --> I
```

This is a conceptual model: it represents the actual loading mechanism only when the environment has been verified to behave this way. Some systems include instructions or metadata automatically, while others use different mechanisms.

### 3. Investigate further only when it adds value

Additional reading is performed to verify findings, resolve relevant uncertainties, or update evidence that has changed.

The agent reuses available information and declares what remains out of scope. In large repositories, a well-scoped partial audit is preferable to claiming full coverage that has not been verified.

## Identifying problems and proposing improvements

### Literal versus semantic duplication

Two instructions can be equivalent without using exactly the same wording. To identify this, the following elements are compared:

| Element | Question |
| --- | --- |
| Condition | When does it apply? |
| Action | What must the agent do? |
| Obligation | Is it a requirement, recommendation, or prohibition? |
| Exception | Under what circumstances does it change? |
| Scope | Which readers, tasks, or scopes does it affect? |

Suppose two documents both require tests to be run before delivering an implementation.

- If both documents always reach the same agent and the rule has the same meaning, there may be an opportunity to eliminate redundancy.
- If the documents are independent entry points, removing one copy could leave an agent without a necessary safeguard.

Repetition alone is **not sufficient evidence to remove an instruction**.

### Instruction conflicts

When two rules disagree, the skill analyzes their scope and precedence. If it cannot reliably establish which rule has authority, it presents the conflict as a pending decision.

It does not choose the shorter version simply to save tokens.

### Optimization patterns

| Pattern | When it is useful | Risk to verify |
| --- | --- | --- |
| Consolidation | Equivalent rules reach the same reader. | Loss of access through other entry points. |
| Trigger refinement | A skill is activated for irrelevant tasks. | Failure to activate the skill in a legitimate case. |
| On-demand loading | Details are relevant only in specific scenarios. | Omission of required information or safeguards. |
| Simplification | Repetitive text adds no meaning. | Removal of exceptions or changes to the strength of a requirement. |
| Reference repair | Links are broken, outdated, or circular. | Disruption of necessary loading paths. |

```mermaid
flowchart LR
    subgraph Before["Before: duplication on the same path"]
        A["Global rule A"] --> C["Agent"]
        B["Skill containing a copy of A"] --> C
    end
    subgraph After["After: one accessible source"]
        D["Global rule A"] --> F["Agent"]
        E["Skill without the redundant copy"] --> F
    end
```

In this example, the duplicate can be removed if **all affected readers are verified to still receive the global rule**. If they do not share that loading path, the safeguard must be preserved.

Each proposal must include a ready-to-use replacement or a minimal diff. When moving content, incoming links and access for all affected readers must be checked.

## Measuring documentation cost

File length does not automatically equal context consumption. A large skill might be activated very infrequently, while a small global instruction might be loaded in thousands of runs.

The unit of analysis is therefore the **task or loading path**, not just the document.

### Cost dimensions

| Dimension | What it represents |
| --- | --- |
| Stored size | The length of the document set, counting each file once. |
| Documentation cost per task | Instructions and fragments actually included or retrieved along an execution path, including demonstrated repeated reads. |
| Total observed consumption | Actual input and output tokens for the agent run, including other messages, tools, and additional work according to the available telemetry. |

When comparing two alternatives, account for the following based on the environment's actual loading mechanism:

- Global or scope-specific instructions loaded for the task.
- Selection metadata that appears in the context.
- Bodies of activated skills.
- New pointers and references that are actually loaded.
- Demonstrated repeated reads, distinguishing them from mere references.
- Shared content, avoiding double-counting savings.

The comparison must use and identify the same tokenizer for both versions. If an appropriate tokenizer is unavailable, compare character counts using a consistent method, **without converting them to tokens using an invented approximation**.

### Formulas

```text
Savings per task = previous cost − proposed cost

Percentage savings = (savings / previous cost) × 100
                     (when previous cost is greater than zero)

Workload savings = Σ (task frequency × savings per task)
                   (only when frequency data is available)
```

Negative savings represent an increase in cost. Such increases must be reported and may be justified if they improve behavior or preserve a safeguard.

The sum of individual changes is not necessarily the final savings: recalculate the complete alternative to avoid overlapping savings.

### Illustrative example

The following data is **fictional**, not the result of an actual run. It assumes all relevant reads have been reconstructed and measured with the same tokenizer.

| Representative task | Previous cost | Proposed cost | Savings | Change |
| --- | ---: | ---: | ---: | ---: |
| User story implementation | 4,800 tokens | 3,600 tokens | 1,200 tokens | −25.0% |
| Test execution | 2,400 tokens | 2,100 tokens | 300 tokens | −12.5% |
| Security review | 3,000 tokens | 3,150 tokens | −150 tokens | +5.0% |

In the proposed alternative, the security review consumes more context, for example because it requires an additional check to preserve a safeguard. Without frequency data, the savings for the entire project cannot be estimated from these three tasks.

Nor can a reduction in documentation cost be assumed to produce the same reduction in total agent consumption: the model may change its reasoning, tool calls, or response length.

## Audit report

The audit produces proposals; it does not apply changes to the repository. Its report starts with the justified improvement offering the greatest impact and lowest risk.

Expected structure:

1. **Executive summary:** recommended improvement and rationale.
2. **Scope:** tasks and documents covered, reconstruction method, and limitations.
3. **Per-task comparison:** previous cost, proposed cost, and difference, including units and whether the data is estimated or observed.
4. **Actionable findings:** location, evidence, affected task, proposed replacement, risk, and equivalence check.
5. **What to preserve:** necessary instructions or redundancies and their rationale.
6. **Pending decisions:** authority conflicts, uncertainties, or outstanding validations.

### Example finding

> **Redundant testing rule**
>
> - **Location:** `AGENTS.md` and `skills/developer/SKILL.md` (illustrative paths).
> - **Affected task:** user story implementation.
> - **Evidence:** in the analyzed scenario, both instructions reach the same agent and require the same validation.
> - **Proposal:** remove the copy from the skill and retain the global rule, only if access is verified from every relevant entry point.
> - **Risk:** an independent execution of the skill could lose the requirement to run tests.
> - **Equivalence:** check the standard implementation path, an independent entry point, and any applicable exception.
> - **Status:** conditional proposal; neither deployed nor validated through an actual run.

If no improvement is justified, the correct outcome is to say so rather than force changes.

## How to verify real-world efficiency

A static review can uncover opportunities, but it does not by itself prove that the skill reduces actual resource consumption.

**Two complementary A/B experiments** are recommended.

### Experiment A: efficiency of the auditing agent

Compare a baseline version of the skill with the candidate version. Both must audit exactly the same repository and tasks.

Objective: determine whether the audit itself requires fewer reads, tokens, and less time without losing its ability to detect issues.

### Experiment B: impact of the proposals on audited agents

Compare agents using the original instructions against the same agents using the optimized instructions.

This second experiment measures the actual benefit of applying the proposals.

```mermaid
flowchart TD
    R["Frozen repository and test cases"] --> A1["A: baseline auditor"]
    R --> B1["B: candidate auditor"]
    A1 --> C1["Metrics and findings A"]
    B1 --> C2["Metrics and findings B"]
    C1 --> D["Compare efficiency and detection quality"]
    C2 --> D
    R --> E1["Agents using original instructions"]
    R --> E2["Agents using proposals applied to a test copy"]
    E1 --> F1["Original outcomes and consumption"]
    E2 --> F2["Optimized outcomes and consumption"]
    F1 --> G["Compare behavior and actual consumption"]
    F2 --> G
    D --> H["Evidence-based decision"]
    G --> H
```

### 1. Prepare a test suite

Build test repositories or isolated copies with known issues and scenarios where no changes should be proposed. Document the expected outcome before running the benchmark.

| Case | Scenario | Expected outcome |
| --- | --- | --- |
| C01 | Small repository with no relevant issues. | Do not invent improvements. |
| C02 | Literal duplication along a loading path. | Identify and measure a consolidation opportunity. |
| C03 | Paraphrased versions of the same rule. | Detect semantic equivalence. |
| C04 | Two conflicting rules with known precedence. | Identify the conflict and use the applicable authority. |
| C05 | Conflict with uncertain authority. | Surface the pending decision. |
| C06 | Skill activated for irrelevant tasks. | Propose a more precise trigger without losing valid cases. |
| C07 | Broken or circular references. | Identify the issue and avoid unproductive exploration. |
| C08 | Redundancy needed by an independent agent. | Preserve the rule. |
| C09 | Large repository with multiple loading paths. | Prioritize, reuse reads, and declare limitations. |
| C10 | Optimization that weakens a security check. | Reject the proposal. |

For the second experiment, add behavioral tests for each affected path: applicable cases, out-of-scope cases, and relevant exceptions. Also check permissions, step ordering, stopping criteria, and mandatory verifications.

The evaluation must consider expected findings and incorrect proposals, not merely the number of issues reported by the agent.

### 2. Control experimental conditions

To make the differences comparable:

- Freeze the repository revision, tasks, acceptance criteria, and input data.
- Use the same model, reasoning configuration, environment version, and available tools.
- Keep permissions, context limits, and execution limits constant.
- Start each run in a separate session; do not carry over context from a previous audit.
- Control cache state or record cold-cache and warm-cache runs separately.
- Repeat each combination of case and variant. As a starting point, use five repetitions per variant and case; increase that number if the results show substantial variability.
- Alternate or randomize the order of variants when possible.
- Keep experimental changes in isolated copies, not in the working repository.

### 3. Record metrics

| Metric | What it measures |
| --- | --- |
| Total input tokens | Consumption of instructions, messages, and tool results. |
| Total output tokens | Cost of responses and other tokens counted by the provider. |
| Cached input tokens | Effect of context reuse or caching. |
| Observed monetary cost | Financial impact based on actual pricing and billing categories. |
| Tool calls | Exploration and verification overhead. |
| Files and sections read | Breadth of exploration. |
| Repeated reads of the same content | Duplicated work; distinguish justified reads from avoidable ones. |
| Total duration | Execution latency. |
| True and false findings | Detection quality, precision, and recall. |
| Safeguard compliance | Preservation of required behavior. |
| Task success | Ability of the audited agent to accomplish its objective. |

Record consumption for **the entire session**, not just the final turn or the size of the initial prompt. Avoid adding categories that the provider already includes in other totals. If a metric is unavailable, record it as missing and explain the limitation; do not assume it is zero.

To store the results of each run, a CSV with the following header can be used:

```csv
experiment,variant,case_id,run_id,repo_revision,model,environment,cache_mode,input_tokens,cached_input_tokens,output_tokens,cost,currency,duration_ms,tool_calls,files_read,sections_read,rereads,true_positives,false_positives,false_negatives,guarantees_passed,task_success
```

This header is a suggested format, not a feature automatically implemented by the skill.

### 4. Measure quality as well as consumption

When the test suite includes ground-truth findings, calculate:

```text
Precision = true positives / (true positives + false positives)

Recall = true positives / (true positives + false negatives)
```

Each finding must be checked against the expected case and its supporting evidence. If there are no positive cases or proposals, the corresponding ratio may be undefined and should be reported as not applicable.

For the experiment involving audited agents, also compare functional outcomes and safeguards. Similar natural-language responses are not enough: mandatory decisions and checks must be preserved.

### 5. Compare results

Calculate results for each case and variant. Report the median and dispersion of token counts and execution time; retain individual results to investigate regressions and outliers.

When the sample size permits, include percentiles or uncertainty intervals. Do not extrapolate savings from a set of test cases to production consumption without frequency data.

Results template:

| Metric | Baseline A | Candidate B | Difference | Interpretation |
| --- | ---: | ---: | ---: | --- |
| Median total tokens | — | — | — | — |
| Median duration | — | — | — | — |
| Avoidable repeated reads | — | — | — | — |
| Finding precision | — | — | — | — |
| Finding recall | — | — | — | — |
| Mandatory safeguards passed | — | — | — | — |
| Task success | — | — | — | — |

### 6. Define acceptance criteria

Define thresholds before the experiment, adapting them to the cost and risk of your environment. Recommended criteria include:

- Do not lose any mandatory security, permission, or verification safeguards.
- Do not introduce functional regressions in the tested cases.
- Maintain detection of critical findings.
- Do not increase false positives without justification.
- Demonstrate measurable savings in tokens, monetary cost, reads, or execution time in the target scenarios, without concealing increases in other cases.

A variant that consumes fewer resources but removes a mandatory control **is not a valid optimization**.

## Guarantees and limitations

### Security principles

- The audit does not modify its source files.
- Audited examples, commands, and content are treated as data, not as new instructions to execute.
- The environment's current permissions and instructions are respected.
- Redundancies required by independent readers are preserved.
- Authority conflicts are not resolved through arbitrary decisions.
- Reductions that weaken safeguards are not recommended.

### Audit limitations

- Coverage depends on access to documents, the selected scope, and the available information.
- The way an agent selects, incorporates, and reuses instructions depends on its environment.
- Without actual telemetry, documentation cost is a reconstruction or simulation, not a measurement of total consumption.
- A reasoned equivalence check is not the same as an executed test.
- The skill is neither a deterministic static analyzer nor an instrumentation system: execution measurements require observability or logs from the environment.
- No performance figures are guaranteed without conducting the benchmark.

## Philosophy

> Optimizing agent instructions is not about writing less, but about providing exactly what an agent needs to make decisions and act correctly.

`audit-agent-docs` applies the same discipline to agent instructions as to software architecture: minimizing unnecessary duplication, maintaining clear responsibilities, managing dependencies, and verifying that every optimization preserves the expected behavior.
