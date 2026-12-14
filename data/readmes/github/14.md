# Open Factory Spec

An open specification for defining software factories as code.

## What is the Open Factory Spec?

The **Open Factory Spec** is a declarative, version-controlled specification for describing the architecture and behavior of a **software factory**, independent of the infrastructure that runs it.

A software factory centralizes a system of agents into one shared configuration to build high-quality software. This means progressing from localized agent setups on each contributor's machine to a single definition, so that a team can build, measure, and improve agent outputs together.

The Open Factory Spec defines the infrastructure to make this possible. It is a coordinated system of agents, workflows, triggers, execution environments, governance controls, and evaluation loops, defined as structured Markdown and YAML files:

```text
my-factory/
├── factory.yaml                                # Required definition for repositories, defaults, governance, and an optional factory blueprint
├── stages/<name>.md                            # Stage prompt files referenced by blueprint
├── automations/<name>/automation.md            # Triggers to bring work into the factory using event-, webhook-, or cron- events
├── workers/                                    # Agent definitions to complete work sent to the factory
│   ├── foreman/
│   │   └── worker.md                           # Primary orchestrator for factory tasks (workerRole: foreman)
│   └── <name>/
│       ├── worker.md                           # Optional specialist workers (triage, spec, implement, review, ...)
│       └── skills/                             # Optional skills scoped to a single worker
├── runners/<name>.yaml                         # Linux, macOS, or Windows sandboxes where each worker runs
├── webhooks/<name>.yaml                        # Third-party webhook sources that can be tied to automations
├── skills/                                     # Agent Skills (SKILL.md) shared across all workers
├── scorers/<slug>/scorer.md                    # LLM-as-a-judge evaluators for runs, stages, or tasks
└── benchmarks/<suite-slug>/                    # Benchmarks to replay past factory runs to compare different factory configurations
    ├── suite.yaml                              # model/harness comparison matrix
    └── tasks/<task-slug>.yaml                  # reproducible tasks pinned to exact Git commit SHAs
```

Together, these files encode how an engineering organization builds software:

- **Blueprints:** How work moves between agents, humans, and systems.
- **Workers & Skills:** Agent responsibilities, instructions, reusable playbooks, and model or harness configurations.
- **Automations & Webhooks:** Events, schedules, and integrations that initiate work automatically.
- **Governance & Runners:** Repositories, execution sandboxes, network policies, cloud identity federation, and secret references.
- **Evaluation:** How factory performance is scored in production and benchmarked across changes.

## Why software factories as code?

The systems that build software should be engineered with the same rigor as the software they produce.

As teams move from individual coding agents to multi-agent software factories, two challenges surface quickly:

1. **Prompts and skills alone are hard to coordinate and measure.** Guiding a single agent with prompts and `SKILL.md` files works well in isolation. Once multiple specialist agents, repositories, triggers, and review loops interact, scattering orchestration logic across prose blocks makes it difficult to see how parts fit together. Plus, it's risky to adjust one step without breaking another, and impossible to tell whether a model or prompt change improved throughput or caused a quality regression.
2. **Every team shouldn't have to invent its own ad-hoc config format.** Grounding software factories in an explicit specification gives engineering teams a shared architecture to discuss, version, template, and build tooling around.

Just as infrastructure as code changed how teams provision and manage cloud infrastructure, defining a software factory declaratively lets teams govern their system of agents. This architecture serves three goals:

1. **Versioning:** The factory should be tracked in version control. This allows the team to review changes to the factory, compare different configurations as branches, and either commit or roll back changes after measuring performance.
- **Reproducibility:** Factory specs should be reproducible to share proven factory architectures across projects and across teams.
- **Improvability:** A factory spec should include tools to measure and improve its performance using your own data. Here, this is accomplished with [LLM-as-a-judge scoring](./docs/scorers.md) and [benchmarking](./docs/benchmarks.md) to measure performance against your own factory's tasks.

## How does the Open Factory Spec work?

An Open Factory Spec repository connects three pieces: **the workers and environments that execute tasks**, **the workflows that guide work from intake to delivery**, and **the evaluation loops that measure quality**.

### 1. Workers, runners, and environments

Every factory job starts with a **[worker](./docs/workers.md)**. At its core, a factory has a **foreman** that coordinates work and runs inside a **[runner](./docs/runners.md)**, an isolated cloud sandbox. The foreman is the entry point for incoming tasks. Work can arrive directly from Slack or an issue tracker, or through an **[automation](./docs/automations.md)** triggered by a repository event, cron schedule, or **[webhook](./docs/webhooks.md)**. From there, the foreman delegates specialized work to other workers as needed.

**[Factory configuration](./docs/factory.md)** in `factory.yaml` sets the shared environment and defaults for all workers and automations. Individual workers can override those defaults for their own role:

- **Models & harnesses:** Set a default model and agent harness for the factory. Specialized workers like planning, implementation, or code review can use their own model or harness setup when needed.
- **Cloud sandboxes:** Pair workers with repeatable Linux, macOS, or Windows [runners](./docs/runners.md) that provide the operating system, compute resources, and setup commands to build and test your code.
- **Capabilities & permissions:** Give workers access to reusable [skills](./docs/skills.md), MCP servers, cloud roles, network boundaries, and managed credentials without storing secret values in your repository.

![Software factory architecture stack from Factories as Code at the base up through Compute & Context, Inference, Improvement, Orchestration, and Access](./docs/assets/factory-stack.png)

### 2. Structuring the flow of work with Blueprints

By default, workers choose how a task gets done dynamically. If your team wants agents to follow more prescriptive stages, you can define a **[Blueprint](./docs/blueprints.md)** in `factory.yaml`. This lets you codify your engineering practices, visualize where work is in flight, and share workflows across teams.

[Factory Blueprints](https://www.warp.dev/blog/factory-blueprints-a-new-format-for-defining-software-factories-as-code) combine a structured workflow with the judgment of agents. Instead of rigid mechanical rules, transitions in a Blueprint are written in natural language so agents can decide the right path forward. For example, a Blueprint can require a spec when a change spans multiple services, while letting a small bug fix move straight from triage to implementation.

A Blueprint is built from three core concepts:

- **Stages:** Define the work an agent performs at a station in the factory, such as triage, spec writing, implementation, or code review.
- **Transitions:** Define the natural-language rules for moving from one stage to the next based on what the agent found or produced.
- **Gates:** Define checkpoints where work pauses for input or approval from a human before continuing.

![Blueprint workflow visualizer showing Start, Triage, Spec with a Schema sign-off human gate, Implement, Handoff, and End](./docs/assets/blueprint-workflow.png)

Here is a sample workflow. You can browse our [examples repository](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples) for more information:

```yaml
blueprint:
  worker: foreman
  start:
    to: triage
  stages:
    triage:
      worker: task-worker
      outputs: Scope assessment, affected repositories, and whether a spec is needed.
      prompt: Research and assess the scope of the incoming task.
      to:
        - stage: spec
          when: A spec is needed, or the requester asked for one.
        - stage: implement
          when: Well-defined single-service change, no spec needed.
        - stage: handoff
          when: Simple question or unclear ask; respond directly.

    spec:
      worker: task-worker
      outputs: Technical spec document and verification plan.
      prompt: Work with the requester to draft a technical specification.
      gates:
        schema_signoff:
          when: The proposed change modifies a database schema or public API contract.
          prompt: Review the spec and confirm whether the schema or API change is approved.
          outputs: "'approved' to proceed to implementation, or 'revise' with feedback."
      to:
        - stage: implement
          when: The spec is approved and ready to build.
        - stage: spec
          when: The gate or requester returned 'revise' with feedback. Keep revising.

    implement:
      worker: task-worker
      inputs: Triage context and approved spec document, if one was produced.
      outputs: Pull request URL and test verification summary.
      prompt: Implement the ask, run tests and linters, and open a pull request.
      to: handoff

    handoff:
      worker: foreman
      prompt: Respond with the result and link any pull requests or artifacts.
      to: end
```

The flow of work is separate from where the work runs and what model it uses. Multiple stages can share a single worker to keep context in one conversation, or run across separate workers with their own models, skills, and sandboxes. The foreman guides tasks through the Blueprint using its own judgment, so it can still adapt if a request asks to skip a step or take a different path.

### 3. Measuring and improving the factory

Because a factory's agents, workflows, and skills live in version control, teams can measure how the system performs and test changes against real work:

- **[Scorers](./docs/scorers.md)** use LLM-as-a-judge rubrics to grade completed agent conversations on criteria like code quality, test coverage, and efficiency. These scores help teams spot failure patterns and power [self-improvement loops](https://www.warp.dev/blog/build-self-improving-software-factory). Read [Using LLM-as-a-judge to score and improve your software factory](https://www.warp.dev/blog/using-llm-as-a-judge-scoring-to-measure-your-software-factory) to see how scoring works in practice.
- **[Benchmarks](./docs/benchmarks.md)** replay real coding tasks from your repositories to compare models, harnesses, and factory setups on quality and cost before rolling changes out. Read [Introducing Factory Benchmarks](https://www.warp.dev/blog/warp-factory-benchmarks) to see how teams benchmark on their own tasks.

![Scoring and self-improvement loop: review agent conversations, score quality, isolate failures, and propose improvements](./docs/assets/scoring-loop.png)

## Core Components

- **[Factory definition](./docs/factory.md):** The shared foundation for every worker. Connects repositories, credentials, work sources, and default execution settings.
- **[Blueprints](./docs/blueprints.md):** Workflows in `factory.yaml` that structure how work moves across stages, transitions, and human gates.
- **[Workers](./docs/workers.md):** Agents that get work done. Every factory starts with one Foreman to route tasks, plus optional specialist workers for triage, planning, implementation, and review.
- **[Automations](./docs/automations.md):** Triggers and prompts that start factory work automatically from code events, schedules, or alerts.
- **[Runners](./docs/runners.md):** Cloud sandboxes across Linux, macOS, and Windows that supply the compute, operating system, and setup commands for agent runs.
- **[Skills](./docs/skills.md):** Reusable procedures and playbooks shared across the factory or scoped to a single worker.
- **[Webhooks](./docs/webhooks.md):** Authenticated third-party webhook sources that connect external alerts and systems to automations.
- **[Scorers](./docs/scorers.md):** Evaluators that grade the quality and efficiency of completed agent runs against your team's criteria.
- **[Benchmarks](./docs/benchmarks.md):** Suites of repeatable tasks from your repositories used to compare models, harnesses, and factory configurations.

## Where can I use the Open Factory Spec?

- **[Warp Factories](https://www.warp.dev/factories)** runs, visualizes, scores, and benchmarks software factories in the cloud. Its Factory files use a separate runtime schema version. Read the [Warp Factories documentation](https://docs.warp.dev/factories/) for the format it accepts.
- **Custom runtimes and tools:** The Open Factory Spec separates what a factory does from the infrastructure that runs it. Teams and tool authors can build their own compatible runtimes, editor integrations, CI checks, and shared factory templates without locking into a single provider.

*Project status: The Open Factory Spec (`v0.2.0`) was developed by Warp through its experience building and operating software factories at scale. It is initially maintained by Warp, with the intention of opening its development to broader ecosystem participation over time.*

## Getting started

- **[Normative Specification (`SPEC.md`)](./SPEC.md):** Complete `v0.2.0` rules for directory layout, file formats, inheritance, hook enforcement, Blueprint execution, and cross-file invariants.
- **[Historical v0.1 snapshot](https://github.com/warpdotdev/open-factory-spec/tree/a2e08ab586c0c962b19a74cec89781c8bd6f88fa):** Use these schemas with definitions that declare `schemaVersion: "0.1"`.
- **[Example Factories](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples):** Examples for the Warp runtime, not validation fixtures for the public schemas.
- **[Component Guides (`docs/`)](./docs/):** Short overviews and examples for each part of a factory definition.
- **[JSON Schemas (`schemas/`)](./schemas/):** Schemas for editor autocomplete and validation.

## License

Published under the [MIT License](./LICENSE).
