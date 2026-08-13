<p align="center">
  <a href="https://glyphq.org">
    <img src="https://raw.githubusercontent.com/glyphq/.github/main/profile/glyph-mark.png" width="72" height="72" alt="Glyph" />
  </a>
</p>

<h1 align="center">Glyph</h1>

<p align="center">
  Open-source tools for building and using Qubic.
</p>

<p align="center">
  <a href="https://glyphq.org">Website</a> ·
  <a href="https://docs.glyphq.org">Docs</a> ·
  <a href="https://explorer.glyphq.org">Explorer</a> ·
  <a href="https://starter.glyphq.org">Starter</a>
</p>

Glyph is an independent Qubic-focused organization. We build practical software for users and developers: a desktop wallet, a signed dApp connection stack, developer documentation, and a network explorer.

## What we build

| Project | Purpose | Links |
| --- | --- | --- |
| **Glyph Wallet** | A native desktop wallet for Windows, macOS, and Linux. It keeps vault data local, supports Qubic accounts and requests from compatible apps. | [Repository](https://github.com/glyphq/wallet) · [Download](https://glyphq.org/download) |
| **Connect** | A typed TypeScript SDK for Qubic dApps to request connections, signatures, transfers, and smart-contract calls from Glyph Wallet. | [Repository](https://github.com/glyphq/connect) · [npm](https://www.npmjs.com/package/@glyph-oss/connect) |
| **Relay** | The capability-based transport used by Connect and Wallet for signed request results. | [Repository](https://github.com/glyphq/relay) |
| **Explorer** | A data-first view of the Qubic network, identities, ticks, transactions, tokens, contracts, and rich list. | [Repository](https://github.com/glyphq/explorer) · [Open Explorer](https://explorer.glyphq.org) |
| **Docs** | Integration guides, protocol reference, API documentation, and release notes. | [Repository](https://github.com/glyphq/docs) · [Read Docs](https://docs.glyphq.org) |
| **Starter** | A compact reference dApp showing Connect, signed messages, and a Qubic smart-contract request. | [Repository](https://github.com/glyphq/starter-dapp) · [Open Starter](https://starter.glyphq.org) |

## The connection path

```mermaid
graph LR
  App["Qubic dApp"] --> Connect["Connect SDK"]
  Connect --> Relay["Glyph Relay"]
  Connect --> Wallet["Glyph Wallet"]
  Wallet -->|signed result| Relay
  Relay --> Connect
  Connect --> App
```

A dApp builds a typed request. Glyph Wallet presents it for the user to approve or reject locally. The dApp receives a signed, bound result that it must verify before acting on it. The Relay transports results, while the request and result checks remain in the application and wallet.

## Start here

- **Using Qubic?** Download [Glyph Wallet](https://glyphq.org/download).
- **Building a dApp?** Begin with the [Connect overview](https://docs.glyphq.org/docs/connect-sdk/overview) and the [Starter](https://starter.glyphq.org).
- **Exploring the network?** Visit [Glyph Explorer](https://explorer.glyphq.org).
- **Contributing?** Read the repository-specific contribution and security guidance before opening an issue or pull request.

## Principles

- **Qubic-native.** Clear request types, mainnet binding, and Qubic-focused developer tools.
- **Local user approval.** Wallet actions are reviewed and approved in the desktop application.
- **Verifiable results.** Integrations validate request and callback bindings instead of trusting a transport response alone.
- **Open development.** Source, issues, and release work happen in the open. License terms are defined by each repository.

## Security

Please use the [security policy](https://glyphq.org/security/) for responsible vulnerability reporting. Do not include secrets, seed phrases, private keys, session capabilities, or signed callback payloads in public issues.
