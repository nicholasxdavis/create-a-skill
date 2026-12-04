# Create a Skill

`create-a-skill` is a reusable Agent Skill for creating, improving, auditing, validating, and evaluating other Agent Skills. It turns domain expertise, repeated tasks, technical documentation, established workflows, and tool usage into focused, reusable skill packages.

It prioritizes research-backed instructions, progressive disclosure, context efficiency, reliable discovery, measurable outcomes, and evidence-driven refinement rather than generic prompt engineering.

It follows the open [Agent Skills specification](https://agentskills.io/specification) and is designed to work with compatible AI agents rather than being tied to a specific agent product, programming language, framework, or domain.

![Create a Skill banner](https://github.com/nicholasxdavis/create-a-skill/blob/main/assets/banner.png?raw=true)

## What it guides

- Researching authoritative documentation, source code, real implementations, and established domain practices before writing instructions
- Cross-checking consequential claims and investigating counterexamples, conflicting recommendations, and known failure modes
- Determining whether a skill is the appropriate mechanism instead of unnecessarily creating one
- Writing valid `SKILL.md` files with focused names, discoverable descriptions, and actionable instructions
- Designing realistic workflows, conditional decisions, examples, constraints, and measurable completion criteria
- Keeping the main skill under 500 lines and approximately 5,000 tokens where practical, without treating these recommendations as universal format limits
- Organizing supporting references, executable scripts, templates, and assets through progressive disclosure
- Using deterministic scripts and validators where predictable execution matters
- Separating portable Agent Skills requirements from agent-specific extensions
- Testing automatic discovery, explicit invocation, and execution quality independently
- Comparing skill-assisted performance against a no-skill or previous-version baseline
- Improving instructions based on observed failures rather than adding unnecessary rules
- Validating metadata, directory structure, file references, dependencies, and available scripts before delivery
- Delivering actual skill files with installation instructions, test results, and documented limitations

## Install

Install the skill locally by placing `SKILL.md` in your agent's supported skill directory.

For Claude Code, use the project-level location:

```text
.claude/skills/create-a-skill/SKILL.md
```

For a personal installation available across projects:

```text
~/.claude/skills/create-a-skill/SKILL.md
```

Once the repository is published, it can also be installed using the Agent Skills CLI:

```bash
npx skills@latest add OWNER/REPOSITORY --skill create-a-skill
```

Use `--global` for a personal installation across projects:

```bash
npx skills@latest add OWNER/REPOSITORY --skill create-a-skill --global
```

Replace `OWNER/REPOSITORY` with the published GitHub repository path.

## Agent compatibility

The skill uses the portable Agent Skills format and is intended for compatible agents such as Claude Code, Codex, Cursor, Gemini CLI, and GitHub Copilot where Agent Skills are supported. Installation, discovery, tool access, and invocation behavior vary by client and version.

The skill requires no bundled scripts, external packages, API keys, or dedicated model. Access to local files is necessary to create skill packages directly. Web access is recommended for researching current documentation and verifying domain-specific requirements. Shell execution, subagents, and evaluation runners are optional capabilities that enable more extensive validation and behavioral testing.

When a capability is unavailable, the skill continues using available evidence and explicitly identifies checks that could not be performed. Compatibility with individual clients has not been independently tested.

## Use

Ask your AI agent to create a skill for a particular task, workflow, or area of expertise:

```text
Create a skill for auditing React applications for performance,
accessibility, and security issues. Research current official
documentation and create the complete skill package.
```

The skill can also improve an existing skill:

```text
Review my existing SKILL.md, identify unnecessary instructions,
fix discovery issues, and improve its execution workflow without
removing useful behavior.
```

When a request begins inside a project repository, the skill inspects relevant project files, existing conventions, tools, dependencies, documentation, and examples before asking questions. It asks only for missing information that materially affects the implementation.

Before authoring, it determines whether a reusable skill is the appropriate solution. Persistent project instructions may be better for always-relevant context, MCP or APIs for external access, scripts for deterministic operations, and runtime permissions or hooks for mandatory enforcement.

When external research is available, the skill consults primary documentation, source code, tests, release notes, and relevant implementations. It cross-checks important requirements and looks for evidence that contradicts its initial approach. Community discussions and popular GitHub repositories can reveal useful patterns and failure modes, but popularity is not treated as proof of effectiveness.

The skill establishes representative tasks and acceptance criteria before writing substantial instructions. When an appropriate evaluation runner is available, it compares the agent's behavior without the skill or with the previous version against the proposed implementation. If live testing is unavailable, it prepares reproducible test cases and identifies the baseline as unmeasured.

Every generated skill begins with valid YAML frontmatter and a concise Markdown instruction document. The main file contains the knowledge needed for common tasks. Larger bodies of specialized knowledge, reusable scripts, and output templates are added only when they provide practical value.

The skill does not force every generated skill to follow an identical section structure. A small writing-preference skill may require only a few instructions and examples, while a deployment or data-processing skill may require precise commands, prerequisites, error handling, and deterministic validation.

Discovery and execution are evaluated separately. A skill that activates reliably may still produce poor results, and a skill that performs well when manually invoked may fail to activate automatically. Both behaviors are tested independently when supported by the runtime.

When evaluation reveals a problem, the skill targets the actual cause: metadata for discovery failures, procedures or examples for execution failures, reference routing for excessive context usage, and scripts or validators for recurring mechanical errors. It does not add instructions merely to make a skill appear more comprehensive.

The final delivery includes the actual skill package, relevant installation instructions, an example invocation, validation results, and any remaining limitations. It does not claim that tests passed when they were not executed.

## Repository structure

```text
SKILL.md
README.md
```

The skill itself intentionally consists of a single instruction document. It has no required supporting scripts, references, assets, or generation dependencies. Skills created through it may include those resources when the task requires them.

A generated skill package may look like this:

```text
skill-name/
  SKILL.md
  references/
  scripts/
  assets/
```

Only `SKILL.md` is required. Supporting directories are optional and should contain useful resources rather than empty scaffolding.

## Research and methodology

The authoring methodology draws from the open Agent Skills specification, official agent documentation, published engineering evaluations, and established open-source skill implementations.

- [Agent Skills specification](https://agentskills.io/specification)
- [Anthropic Agent Skills engineering](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)
- [Anthropic Skill Creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator)
- [Claude Code skills documentation](https://code.claude.com/docs/en/skills)
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)
- [Vercel Skills CLI](https://github.com/vercel-labs/skills)
- [Vercel agent evaluations](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals)
- [Superpowers writing-skills](https://github.com/obra/superpowers/tree/main/skills/writing-skills)
- [Skills.sh](https://skills.sh)
- [Claude Code community discussion on skill activation](https://www.reddit.com/r/ClaudeCode/comments/1qwg1x7/deep_dive_why_your_claude_code_skills_activate_20/)

These sources inform the skill's approach to authoring, discovery, context management, evaluation, and maintenance. Their recommendations are applied according to the target environment rather than treated as universal rules.

## Model behavior

Agent Skills provide instructions and reusable knowledge, not guarantees of model behavior. Different agents, models, versions, and execution environments may interpret instructions or select skills differently.

The skill distinguishes structural validation from behavioral evaluation. A valid `SKILL.md` file does not establish that the skill activates reliably, produces correct results, or improves task performance. Those claims require representative tests in the intended environment.

The package has been structurally checked, but controlled behavioral benchmarks and cross-agent compatibility tests have not been performed. Generated skills should be evaluated against their own acceptance criteria before being relied on for consequential workflows.

## License

A repository license has not yet been specified.
