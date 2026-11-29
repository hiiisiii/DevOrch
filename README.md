# DevOrch

**Minimum work. Sufficient evidence. Verified results.**

DevOrch is a lightweight, portable Agent Skill for ChatGPT and Codex. Its internal skill name is `dev`. It chooses development skills, technical references and existing execution tools according to the task, instead of forcing a fixed toolchain or creating another agent runtime.

[한국어](README.ko.md) · [MIT license](LICENSE) · [Changelog](CHANGELOG.md)

**Version:** 0.1.0-alpha.3 (public alpha). This package is instructional Markdown, not an execution engine or security enforcement layer. It contains no executable scripts, MCP server, credentials, hooks, paid-service integration or automatic installation.

## What it does

- Reads canonical project instructions before resuming implementation.
- Selects available Superpowers skills for debugging, planning, TDD and verification only as needed.
- Uses Context7 when version-specific external technical contracts matter; otherwise prefers existing evidence and tools.
- Honors the project's acceptance criteria and authorization; uses the full project test command by default for code changes unless the governing contract explicitly permits narrower sufficient verification.
- Reuses exact, valid QA evidence instead of running redundant tests or reviews.
- Treats untrusted output as data; stops at missing approval, evidence or required instructions.

## Install in Codex

Extract this archive, then run from an authorized project root (replace the path with the actual extracted package directory):

```bash
PACKAGE_DIR=/path/to/extracted/devorch
mkdir -p .agents/skills
if [ -e .agents/skills/dev ] || [ -L .agents/skills/dev ]; then
  printf '%s\n' 'Existing dev skill: inspect it before replacing.' >&2
else
  cp -R "$PACKAGE_DIR/skills/dev" .agents/skills/
fi
```

Start a new Codex session in that project, check the available skills and invoke `$dev` explicitly. The project-local layout and skill reading were exercised with Codex CLI 0.172.0. Do not overwrite an existing skill or install globally without approval. No additional model invocation is needed to copy the files; ordinary Codex usage limits still apply when you run a session.

## Use in ChatGPT

A private DevOrch plugin containing the same skill was registered and exercised in ChatGPT. In an environment where the plugin is available, select `@devorch`. For other accounts, use a supported skill/plugin import or distribution mechanism if available. Availability depends on the product and workspace; this GitHub package is not itself a ChatGPT marketplace listing. Public marketplace installation is not verified. The root `plugin.json` is retained from the tested package; the standalone Codex path does not depend on a marketplace manifest.

## Example requests

- `$dev` / `@devorch`: Fix this internal string with the existing regression test and project acceptance criteria. Do not expand scope.
- Diagnose an integration failure using the installed dependency version and existing tests.
- Determine whether existing independent QA evidence already satisfies the exact current target. Do not rerun it unnecessarily.

## Optional execution integrations

Use local tools or the existing approved GitHub Runner when sufficient. For an existing READY [hiiisiii-ops](https://github.com/hiiisiii/hiiisiii-ops) target, follow its [execution contract](https://github.com/hiiisiii/hiiisiii-ops/blob/main/CHAT_AI_EXECUTION.md) and the target's installed workflow/schema. Choose inspect, apply or verify only when needed. Existing autonomous development harnesses may be used through their own approved task and execution contracts; their approvals, isolation, model budget, independent QA and recovery remain authoritative. Neither integration is required. DevOrch does not grant permissions, install dependencies, replace QA, or start a worker.

## Validation and limitations

The original alpha.3 skill files were exercised in ChatGPT and Codex decision-plan probes. The Codex local files matched the verified source hashes; available Superpowers instructions were read and Context7 tools were listed. A bounded existing-project repair supplied practical-use evidence. These are not guarantees of universal compatibility, mandatory skill activation, external API availability, security enforcement, or measured cost/time savings. The source is publicly available on GitHub. A fresh clone and project-local copy on Codex CLI 0.172.0 were verified against the original two skill-file SHA-256 hashes on 2026-11-30; this installation check did not invoke a model. External skills/tools are not bundled; their licenses, availability, permissions and usage costs remain separate.

The two skill files in this public alpha are byte-identical to the previously tested alpha.3; documentation only has been updated. See [LICENSE](LICENSE).
