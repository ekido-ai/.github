# Contributing to Ekido

Thanks for your interest. Ekido is a small project, so a clear issue or a focused pull request helps most.

Ekido is not open source: all rights are reserved, as each repository's `LICENSE` says. Contributions are by invitation. By contributing, you agree that your contribution becomes part of the project under that license.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the approach.
- Read the README of the repository you're changing. It says how to run it and how to test it.
- [How the pieces fit](https://github.com/ekido-ai/ekido-core/blob/main/docs/system-design.md)

## Ground rules

- **Test networks only.** Never commit `.env` files, keys, or the address of a wallet that holds real funds.
- **Evidence over claims.** Any number in the docs or on the site must trace to a raw file in [`ekido-core/experiments/results`](https://github.com/ekido-ai/ekido-core/tree/main/experiments/results). Say when a result is simulated, synthetic or from a CPU.
- **No pickle in checkpoints.** Checkpoints are safetensors and JSON only.

## Making a change

1. Create a branch and make the change, with tests next to it.
2. Run that repository's tests.
3. Open a pull request and fill in the report template. Say what changed, why, how you tested it and what you didn't run. The Gate check needs the report.
4. It merges when every check is green.

## A change in two repos

Ekido has one repo per part. When a change needs pull requests in two repos, each one names the other in its description, on a line of its own:

```
Goes with ekido-ai/ekido-platform#92
```

A release is refused until both are merged, so the two halves always go live together.

## Style

Use plain words, sentence case and active voice in anything a user reads. Follow the style of the code around your change.
