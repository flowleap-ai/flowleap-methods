# Security policy

## Reporting a vulnerability

Please don't report security problems in public issues, pull requests or discussions. Report them privately through GitHub instead:

1. Open the **Security** tab of this repository.
2. Click **Report a vulnerability**.
3. Describe the problem, how to reproduce it, and the impact you expect.

Only the maintainers can see your report. We'll confirm that we received it, keep you posted while we investigate, and credit you in the published advisory if you'd like.

Please give us a reasonable amount of time to fix the problem before you disclose it.

## What's in scope

The methods are instructions that an AI agent follows. Report problems in:

- **Method text** (`skills/*/SKILL.md` and `references/`) that can make an agent leak confidential data, act outside its task, run commands, or follow instructions planted in patent documents or tool results.
- **Code in this repository**: the dsh bundle (`dsh/`), the Claude Code plugin manifest (`.claude-plugin/`), the dashboard templates, the tests and the CI workflows.

## What's out of scope

- The FlowLeap patent tools and the hosted MCP server. Report those through the Security tab of [flowleap-ai/flowleap-mcp](https://github.com/flowleap-ai/flowleap-mcp).
- The behaviour of AI models in general, and agent hosts such as Claude Code or the FlowLeap app.
- A method that gives a weak or wrong search result. Open a normal issue for that.
- Reports from automated scanners with no demonstrated impact.

## Supported versions

We fix security problems on the `main` branch. If you pin a commit, update to the latest `main` to get fixes.
