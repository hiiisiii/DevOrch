# DevOrch

**The right development skills for the task at hand.**

DevOrch is an Agent Skill for ChatGPT and Codex that adapts the development workflow to each task. It combines the capabilities of Superpowers, Context7, and existing project tools when needed, from a small bug fix to a complex integration.

[한국어](README.ko.md) · [Changelog](CHANGELOG.md) · [MIT License](LICENSE)

## Why DevOrch?

Superpowers provides development methods such as debugging and test-driven development. Context7 supplies technical documentation for external libraries and APIs. DevOrch helps decide **which capabilities to use, when to use them, and when the work is complete**.

- Select skills and tools according to the problem.
- Follow the project's requirements and acceptance criteria.
- Reuse existing tests, tools, and execution workflows.
- Consult documentation for the installed dependency version.
- Reuse valid verification evidence and perform outstanding required checks.

## How it works

```mermaid
flowchart TD
    A[Development request] --> B[Understand project and acceptance criteria]
    B --> C[Select relevant skills and tools]
    C --> D[Investigate or implement]
    D --> E[Verify results]
    E --> F{Acceptance criteria met?}
    F -->|Yes| G[Report completion]
    F -->|Further work is authorized| C
    F -->|Missing evidence or permission| H[Report blocker]
```

### Adaptive skill selection

| Development task | Example skill and tool selection |
| --- | --- |
| Small code fix | TDD + existing test runner |
| Unexplained failure | Systematic Debugging |
| Library integration bug | Systematic Debugging + version-matched Context7 + TDD |
| New feature design | Brainstorming + Writing Plans |
| Evaluate existing QA | Verification Before Completion + existing QA records |

These are illustrative combinations. DevOrch adapts the selection as the task evolves and follows the project's required verification.

## Installation

### Codex

Clone DevOrch:

```bash
git clone --depth 1 https://github.com/hiiisiii/DevOrch.git
```

In your target project, install the `dev` skill. Set `SOURCE` to the directory you cloned:

```bash
SOURCE=/path/to/DevOrch
mkdir -p .agents/skills
if [ ! -e .agents/skills/dev ] && [ ! -L .agents/skills/dev ]; then
  cp -R "$SOURCE/skills/dev" .agents/skills/
else
  printf '%s\n' 'A dev skill already exists. Review it before updating.' >&2
fi
```

Open a new Codex session in the project and invoke `$dev`.

### ChatGPT

On accounts with skill creation enabled:

1. Open **Plugins → Skills → Create**.
2. Choose **Create with chat** and provide [SKILL.md](skills/dev/SKILL.md) and [decision-rules.md](skills/dev/references/decision-rules.md). Ask ChatGPT to register the `dev` skill, preserving both files and the `references/` directory.
3. Review and install the skill, then ask ChatGPT to use the `dev` skill.

If DevOrch is registered as a plugin, select `@devorch` instead.

See the [ChatGPT Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) for available installation methods.

## Usage examples

Start a request with `$dev` in Codex, or use the registered skill in ChatGPT.

- **Bug fix:** Diagnose this regression and make the smallest fix using the existing tests.
- **Integration:** Check the API signature against the installed library version, then resolve the failure.
- **Feature:** Implement this feature within the existing architecture and acceptance criteria.
- **QA:** Determine whether the current commit's QA evidence satisfies the acceptance criteria.
- **Resume:** Read the current project instructions and continue the next required development task.

## Requirements

An Agent Skills-compatible environment. Superpowers and Context7 are optional integrations; install them separately if you want to use their capabilities. DevOrch works with the development tools available in your environment.

## License

[MIT](LICENSE)
