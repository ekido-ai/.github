<img src="banner.svg" alt="Ekido: train on spare GPUs, pay only for what works" width="100%">

# Ekido

Ekido trains small AI models on spare devices and checks each result before payout. When a device drops out, the job moves to another device from its last checked checkpoint.

*From the Japanese* ekiden*, a relay where runners pass a sash without stopping.*

## How a job works

1. **Ask.** You bring examples of the task, get a fixed price and pay. The money is held, not spent.
2. **Train.** Spare GPUs do the work. If one drops out, another carries on from the last checked checkpoint.
3. **Check.** Independent runs of our verifier test the finished model on examples it never saw.
4. **Settle.** If it passes, the providers are paid and you get your model. If it fails, you get your money back.

## Repositories

### Core and contracts

| Repository | Purpose |
| --- | --- |
| [ekido-core](https://github.com/ekido-ai/ekido-core) | The shared library, API contract and evidence behind Ekido, which trains small AI models on spare GPUs. |
| [ekido-contracts](https://github.com/ekido-ai/ekido-contracts) | The escrow that pays for a training job only when it passes, and the contract that anchors its proofs. |

### Services

| Repository | Purpose |
| --- | --- |
| [ekido-coordinator](https://github.com/ekido-ai/ekido-coordinator) | Runs each training job: picks devices, moves work when one drops out, checks the result and settles. |
| [ekido-platform](https://github.com/ekido-ai/ekido-platform) | The customer API: accounts, teams, datasets, quotes, test-mode payments, API keys and model access. |
| [ekido-inference](https://github.com/ekido-ai/ekido-inference) | Serves finished models behind API keys, with limits per key. Written in Rust on top of llama.cpp. |

### Clients and providers

| Repository | Purpose |
| --- | --- |
| [ekido-web](https://github.com/ekido-ai/ekido-web) | The Ekido website and app, with a personal-data remover that runs inside the browser. |
| [ekido-workers](https://github.com/ekido-ai/ekido-workers) | What runs on a provider's device: the agent, the training runtime, the quality verifier and the setup kit. |
| [ekido-devices](https://github.com/ekido-ai/ekido-devices) | Lets phones and gaming PCs do small pieces of AI work while idle: the service, the Android app and the Windows app. Early stage. |
| [ekido-models](https://github.com/ekido-ai/ekido-models) | Ekido's own base model for Hindi and Hinglish, fine-tuned from an open-weight model. Research stage: data sources, tests and results. |

### Operations

| Repository | Purpose |
| --- | --- |
| [ekido-infra](https://github.com/ekido-ai/ekido-infra) | How Ekido is set up, released, backed up and tested: server scripts, end-to-end tests and the runbook. |

## Links

- Site: [https://ekido.xyz](https://ekido.xyz)
- LinkedIn: [linkedin.com/company/ekido-ai](https://www.linkedin.com/company/ekido-ai)
- Docs and API specs: [ekido-core/docs](https://github.com/ekido-ai/ekido-core/tree/main/docs)
- Earn with a device: [https://ekido.xyz/provide](https://ekido.xyz/provide) and [provider kit](https://github.com/ekido-ai/ekido-workers/tree/main/provider-kit)
- Found a security problem? [Tell us privately](https://github.com/ekido-ai/ekido-core/security/advisories/new)

## Status

Prototype. Payments run in Razorpay test mode and the chain is Base Sepolia (testnet). Smart contracts are unaudited. Verifiers are run by the team, so verification is permissioned.
