<picture>
  <source media="(prefers-color-scheme: dark)" srcset="deputyos-banner-dark.png">
  <img src="deputyos-banner-light.png" alt="deputyOS: cutting-edge AI, running on your own devices. The deputyOS app showing your agents on this computer." width="100%">
</picture>

<p align="center">
  deputyOS sets up the best open AI models your computer can run, in one click, and puts capable agents to work beside them,<br>
  on your files, even offline. Windows, macOS and Linux. Reach it from your phone, the web or the command line.
</p>

<p align="center">
  <a href="https://www.deputyos.com/download/"><b>Download</b></a> ·
  <a href="https://docs.deputyos.com/"><b>Documentation</b></a> ·
  <a href="https://web.deputyos.com/"><b>Your account</b></a> ·
  <a href="https://www.deputyos.com/pricing/"><b>Pricing</b></a> ·
  <a href="https://www.deputyos.com/contact/"><b>Contact</b></a>
</p>

---

## Why deputyOS

| | |
|---|---|
| 🧠 **Intelligence on your hardware** | One click picks the strongest open AI model that fits your computer, downloads it, checks it and starts it. The engine is built in, and the default models are kept current through a signed model list. |
| 🤝 **Agents that do the work** | Ready-made open-source agents answer messages, research, write, keep routines and write code, working on your files where they are. |
| 🔒 **Private by design** | Each agent runs sealed in its own virtual machine. It only reaches the folders, apps and commands you allow, and asks before it acts where you want it to. With local AI, nothing leaves your computer. |
| 💻 **Every desktop** | The same app, local AI and command line on Windows (including Windows on Arm), macOS (Apple silicon) and Linux. |
| 📱 **Everywhere you are** | Reach your agents from the phone app, from any browser at web.deputyos.com, or from the `deputyos` command line. |
| ☁️ **Online AI and the cloud when you want them** | Add an online AI per agent for the hardest jobs, or run an agent on a cloud machine when it needs to stay on. Both are optional. |

## Local AI, picked for your computer

deputyOS chooses by how much memory your computer has (on a Mac, the memory it shares with the graphics; on a PC with a graphics card, its video memory too):

| Memory | Model deputyOS sets up |
|---|---|
| 32 GB or more | **Inkling 2 Mini** (Thinking Machines) |
| 16 to 31 GB | **LFM2.5 8B** (Liquid AI) |
| 8 to 15 GB | **LFM2.5 2.6B** |
| Under 8 GB | **LFM2.5 1.2B** |

It runs on [mullama](https://github.com/local-llm-net/mullama), with Apple's Metal on Macs and Vulkan or CUDA on PCs, falling back to the processor when a graphics card can't help. Already use Ollama, LM Studio, Jan, llama.cpp or vLLM? deputyOS finds it and offers it to your agents instead. Each model's own licence is shown before it downloads.

## The agents

| Agent | What it's good at |
|---|---|
| **OpenClaw** | A personal assistant in the chat apps you already use, for messages, research, reminders, email and the web. |
| **Hermes Agent** | A self-improving assistant that remembers preferences, turns routines into skills and runs scheduled tasks. |
| **Khoj** | A second brain: ask questions of your notes and documents, and summarise and compare reports and contracts. |
| **nanobot** | A small, fast assistant with its own workbench that chats in Telegram, Discord, Slack, WhatsApp and email. |
| **ZeroClaw** | A tiny assistant that asks before it acts and runs in about 1 GB of memory. |
| **OpenHands** | An AI software engineer that writes, runs and fixes code, and can open pull requests. |
| **Agent Zero** | A general-purpose agent with a whole Linux computer of its own, for research, documents and data work. |

Each one is open source under its own licence; deputyOS installs it, keeps it updated and keeps it contained. See the [agent guides](https://docs.deputyos.com/guide/platforms/).

## Install

**Download the app** for Windows, macOS or Linux from [deputyos.com/download](https://www.deputyos.com/download/), or install from a terminal:

```sh
# macOS and Linux
curl -fsSL https://www.deputyos.com/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://www.deputyos.com/install.ps1 | iex
```

Options for servers and set-up in one go:

```sh
curl -fsSL https://www.deputyos.com/install.sh | sh -s -- --cli --with-ai
```

```powershell
& ([scriptblock]::Create((irm https://www.deputyos.com/install.ps1))) -Cli -WithAI
```

Every download is checked against published checksums. Homebrew, apt and winget packages are coming. See [Install from the command line](https://docs.deputyos.com/get-started/install-command-line/).

## The command line

Everything the app does, from a terminal: tables for people, `--json` for scripts.

```sh
deputyos local-ai setup                 # the best model for this computer
deputyos agent create helper --profile hermes
deputyos chat helper                    # talk to it, with streamed replies
deputyos routine list helper
deputyos access approvals               # what your agents are waiting for you to allow
deputyos backup now helper
deputyos doctor                         # check this computer
```

Full reference: [docs.deputyos.com/reference/cli](https://docs.deputyos.com/reference/cli/).

## Pricing

deputyOS is **free on your own computers**: unlimited agents, built-in local AI, the command line and local backups, with no account needed. You pay only for what deputyOS runs for you: managed remote access and backups per agent, and cloud machines by the hour. See [pricing](https://www.deputyos.com/pricing/).

## Learn more

- [What deputyOS is](https://docs.deputyos.com/) and [getting started](https://docs.deputyos.com/guide/getting-started/)
- [Local AI](https://docs.deputyos.com/guide/local-ai/) and [choosing an AI](https://docs.deputyos.com/get-started/choose-ai/)
- [Platform support](https://docs.deputyos.com/get-started/platform-support/)
- [Security overview](https://docs.deputyos.com/security/overview/), [computer access](https://docs.deputyos.com/security/computer-access/) and [what deputyOS sends](https://docs.deputyos.com/security/what-deputyos-sends/)
- [The phone app](https://docs.deputyos.com/phone/app/) and [cloud agents](https://docs.deputyos.com/cloud/agents/)

## Open-source projects

We also look after a few open-source projects, each under the MIT licence:

| Project | What it is |
|---|---|
| [**openclawOS**](https://github.com/deputyos/openclawOS) · [site](https://openclawos.neullabs.com) | An OS-like architecture for AI assistants, with a kernel and process-isolated applications. |
| [**openclawMU**](https://github.com/deputyos/openclawMU) · [site](https://openclawmu.neullabs.com) | A multi-tenant fork of OpenClaw. Tenant isolation is still being hardened, so run only tenants you trust. |
| [**openclaw-rs**](https://github.com/deputyos/openclaw-rs) · [site](https://openclaw-rs.neullabs.com) | A community Rust implementation of OpenClaw. |

## Contribute

The open-source projects above, and [deputyos-ce](https://github.com/deputyos/deputyos-ce) (the open-source core that runs an agent in its own virtual machine), take contributions. Comment on an issue to claim it.

**Pick a track:**

- **Rust** (openclaw-rs, deputyos-ce): [good first issues](https://github.com/search?q=repo:deputyos/openclaw-rs+repo:deputyos/deputyos-ce+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **TypeScript** (openclawMU, openclawOS): [good first issues](https://github.com/search?q=repo:deputyos/openclawMU+repo:deputyos/openclawOS+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **Working with a coding agent**: [agent-ready issues](https://github.com/search?q=org:deputyos+is:issue+is:open+label:agent-ready&type=issues) name the files involved and say when the work is done.
- **No code: docs and awesome lists**: [documentation issues](https://github.com/search?q=org:deputyos+is:issue+is:open+label:documentation&type=issues) · [list entries](https://github.com/search?q=repo:deputyos/awesome-self-hosted-agents+repo:deputyos/awesome-openclaw-runtimes+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **Integrations** (MCP, Agent Client Protocol, ClawHub, OpenTelemetry, local AI engines): [integration issues](https://github.com/search?q=org:deputyos+is:issue+is:open+label:integration&type=issues)

**Finished one? Try a second project:**

- **openclaw-rs + openclawMU or openclawOS:** all three are built around OpenClaw (a Rust implementation, a multi-tenant fork, an OS-like architecture), so what you learn about its agents, sessions and tools in one helps you read the others.
- **deputyos-ce + openclawMU:** deputyos-ce runs OpenClaw as one of its agents inside a virtual machine; openclawMU is a fork of OpenClaw you can read and change.
- **any project + [awesome-openclaw-runtimes](https://github.com/deputyos/awesome-openclaw-runtimes):** after working on one OpenClaw runtime, you can judge entries for the list.

Merged a pull request? Add yourself to **[deputyOS talent](https://github.com/deputyos/talent)**, where your page links your merged work ([how to join](https://github.com/deputyos/talent/blob/main/JOINING.md)). More in the [contributing guide](https://github.com/deputyos/.github/blob/main/CONTRIBUTING.md) and [standing out as a contributor](https://github.com/deputyos/.github/blob/main/STANDING-OUT.md).

## Security

Found a vulnerability? Please report it privately: see [reporting vulnerabilities](https://docs.deputyos.com/security/reporting-vulnerabilities/).

<sub>deputyOS is proprietary software: <a href="https://docs.deputyos.com/legal/terms/">terms</a> · <a href="https://docs.deputyos.com/legal/privacy/">privacy</a>. The agent platforms, the local AI engine and the AI models it sets up keep their own licences.</sub>

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/iannini25"><img src="https://github.com/iannini25.png?size=96" width="48" height="48" alt="iannini25" title="iannini25"></a>
<a href="https://github.com/jeffmarket12"><img src="https://github.com/jeffmarket12.png?size=96" width="48" height="48" alt="jeffmarket12" title="jeffmarket12"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/search?q=org%3Adeputyos+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues) or say hello in [Discussions](https://github.com/orgs/deputyos/discussions).

<!-- contributors:end -->
