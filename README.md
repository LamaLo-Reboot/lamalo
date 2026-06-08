# Lamalo

**the Lamalo interface to the future**

This repository is the **public distribution home for the Lamalo CLI** — one command-line
tool to call a wide array of AI models, across providers and use-cases, through the Lamalo
engine. It is **releases only**: no source lives here. Each release is the self-contained
CLI binary, mirrored out from the (private) engine repository so anyone can download and
install it without an account, a token, or a Python environment.

## Install

On Ubuntu, install (and later upgrade) with a single line, then run it:

```bash
curl -fsSL https://github.com/LamaLo-Reboot/lamalo/releases/latest/download/install-cli.sh | sh && lamalo
```

`latest` always resolves to the newest release, so re-running the same line upgrades you.
The first `lamalo` run prompts once for the engine URL + API key (saved to `~/.lamalo/.env`);
every run after that is just `lamalo`. See [`INSTALL.md`](https://github.com/LamaLo-Reboot/lamalo/releases/latest/download/INSTALL.md)
(published with each release) for the step-by-step, non-technical guide.

## What you get

The CLI is an arrow-navigable terminal menu for the Lamalo engine:

- **Use AI** — have a conversation or run a web search against the model pool (streamed,
  with token-usage and sources).
- **Manage models / pricing / use-cases / providers** — browse and curate the AI-models
  catalog: per-use-case enablement and tier ratings, versioned pricing, and online
  field verification.

The distributed binary targets the production engine by default and is self-contained —
no Python, no checkout, no flags.

## What's in this repo

- **GitHub Releases** — the CLI binary (`lamalo`), the one-line installer
  (`install-cli.sh`), and the consumer install guide (`INSTALL.md`), one set per version.
- This `README.md`.

That's it. The engine and CLI **source** are developed privately; only the compiled,
secret-free artifacts are published here so the install one-liner stays open. Each release
is cut automatically by pushing a version tag in the engine repo.
