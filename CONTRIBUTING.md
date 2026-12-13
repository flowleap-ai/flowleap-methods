# Contributing

Thanks for helping improve the FlowLeap methods.

## Ways to contribute

- **Improve a method.** A better search strategy, a clearer step, a missing edge case, a fix to a wrong legal reference.
- **Propose a new method.** Open an issue first that describes the patent task, who does it, and which FlowLeap tools it needs, so we can agree on the scope before you write it.
- **Report a problem.** Open an issue with the method, your input, what the agent did and what you expected.
- **Report a security problem.** Don't open an issue. Follow [SECURITY.md](SECURITY.md).

## How a method is built

Each method is a folder `skills/<name>/` with a `SKILL.md` and, where needed, a `references/` folder. A method:

- calls the FlowLeap patent tools by name (`search_patents`, `get_claims`, …), never a command-line tool, the CLI or a skill from outside this repository;
- carries the two fixed paragraphs in [`tests/paragraphs.json`](tests/paragraphs.json);
- needs no registration: the dsh bundle and the Claude Code plugin both publish every folder in `skills/`.

The tests check these rules, and that both publish the same methods.

## Development

You need Node 22 or later.

```bash
npm ci
npm test
```

CI runs the same tests on every pull request.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change, and explain what it changes and why.
3. If you changed how a method searches, describe a case you tried it on and what improved.
4. Make sure `npm test` passes.

## Contributor License Agreement

Before we can merge your first pull request, you need to sign the [FlowLeap Contributor License Agreement](CLA.md). When you open a pull request, the CLA check comments with instructions. You sign by posting the comment it asks for. You only sign once for this repository.

You keep the copyright in your contribution. The CLA gives FlowLeap a licence to use, sublicense and relicense it, so that we can offer the project under other licences as well, for example in a hosted or commercial product. If you contribute on behalf of your employer, check that you're allowed to sign, or open an issue first so we can arrange a corporate agreement.

## License

This repository is under the [MIT License](LICENSE). Your contribution is published under the same license, in addition to the licence you give FlowLeap through the CLA.
