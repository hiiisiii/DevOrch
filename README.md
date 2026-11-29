# DevOrch

**Adaptive development workflows for AI coding assistants.**

DevOrch is a lightweight Agent Skill that selects the right development skills and tools for each task. It works with ChatGPT and Codex, combining existing tools such as Superpowers and Context7 when they are useful, without requiring a fixed toolchain or a separate agent runtime.

[한국어](README.ko.md) · [MIT License](LICENSE) · [Changelog](CHANGELOG.md)

Version: `0.1.0-alpha.3`

## Features

- **Adaptive skill selection:** Choose planning, debugging, test-driven development, or verification according to the task.
- **Version-aware research:** Consult Context7 for uncertain external APIs and libraries, matching the installed version.
- **Project-aware execution:** Respect existing project instructions, acceptance criteria, and authorization boundaries.
- **Minimal changes:** Reuse existing tools, tests, and execution workflows instead of introducing unnecessary infrastructure.
- **Evidence-based completion:** Reuse valid QA evidence and run outstanding required checks rather than repeating verification without a reason.

## How it works

```mermaid
flowchart TD
    A[Development request] --> B[Understand project requirements]
    B --> C[Select necessary skills and tools]
    C --> D[Use existing execution workflow]
    D --> E[Verify against acceptance criteria]
    E --> F[Report result or blocker]
```

Superpowers provides development methods; Context7 provides version-specific technical references when needed. DevOrch coordinates their use and can also work with existing local tools when either is unavailable.

## Install in Codex

Clone the repository:

```bash
git clone https://github.com/hiiisiii/DevOrch.git
```

From your target project's root, copy the skill (replace the path with the actual clone location):

```bash
SOURCE=/path/to/DevOrch
mkdir -p .agents/skills
if [ ! -e .agents/skills/dev ] && [ ! -L .agents/skills/dev ]; then
  cp -R "$SOURCE/skills/dev" .agents/skills/
else
  printf '%s\n' 'A dev skill already exists. Inspect it before replacing.' >&2
fi
```

Start a new Codex session in that project and invoke `$dev`.

## Use in ChatGPT

Import the skill using the supported skill or plugin creation features available to your account or workspace. The skill source is located in [skills/dev](skills/dev/). Once DevOrch is registered and available, select `@devorch`.

The GitHub repository is not a ChatGPT marketplace listing.

## Examples

| Task | Example request |
| --- | --- |
| Bug fix | Diagnose this failure and implement the smallest sufficient fix. |
| Integration | Check the API against the installed dependency version before changing the integration. |
| Feature development | Implement this feature using the existing architecture and acceptance criteria. |
| QA | Determine whether the current commit's existing QA evidence is sufficient. |
| Project resumption | Read the current project instructions and continue the next required task. |

Prefix a request with `$dev` in Codex or select `@devorch` in a ChatGPT environment where it is registered.

## Requirements

- An environment that supports Agent Skills or equivalent skill registration.
- Superpowers and Context7 are optional integrations and are not bundled. DevOrch uses them when available and relevant.
- DevOrch is a set of instructions, not an execution engine. It uses the host's existing tools and does not grant additional permissions.

## License

[MIT](LICENSE)
