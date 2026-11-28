# Agent Passport System

<p align="center"><img src="banner.png" alt="Agent Passport System banner. Governance infrastructure for the agent economy." width="100%"></p>

An open protocol and tools for verifiable agent authority. APS combines cryptographic identity, scoped delegation and signed evidence for agents acting on behalf of people and organizations. Enforcement applies at the boundaries where APS checks are integrated.

[![npm](https://img.shields.io/npm/v/agent-passport-system?label=npm)](https://www.npmjs.com/package/agent-passport-system)
[![PyPI](https://img.shields.io/pypi/v/agent-passport-system?label=PyPI)](https://pypi.org/project/agent-passport-system/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/agent-passport-system/agent-passport-system/blob/main/LICENSE)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13536/badge)](https://www.bestpractices.dev/projects/13536)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/agent-passport-system/agent-passport-system/badge)](https://scorecard.dev/viewer/?uri=github.com/agent-passport-system/agent-passport-system)

npm, license and OpenSSF badges refer to the TypeScript SDK. PyPI refers to the Python SDK.

[Website](https://agent-passport.org) · [Individual IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-pidlisnyi-aps/) · [TypeScript quickstart](https://github.com/agent-passport-system/agent-passport-system#readme)

## Choose a starting point

| Your task | Start here |
|---|---|
| Build with APS in TypeScript | [TypeScript SDK](https://github.com/agent-passport-system/agent-passport-system) · `npm install agent-passport-system` |
| Build with APS in Python | [Python SDK](https://github.com/agent-passport-system/agent-passport-python) · `pip install agent-passport-system` |
| Use APS through MCP | [MCP server](https://github.com/agent-passport-system/agent-passport-mcp) · `npx agent-passport-system-mcp` |
| Evaluate requested agent actions | [Gateway](https://github.com/agent-passport-system/agent-passport-gateway), returning permit or deny with optional signed evidence |
| Build with APS in Go | [Go SDK](https://github.com/agent-passport-system/agent-passport-go) |
| Verify APS artifacts in Rust | [Rust verifiers](https://github.com/agent-passport-system/agent-passport-rust) |
| Study changes to agent authority | [Authority lifecycle research](https://github.com/agent-passport-system/agent-authority-lifecycle) |

## Ask and discuss

[Discussions](https://github.com/agent-passport-system/agent-passport-system/discussions) are for questions about using APS, integration ideas and showing what you built. [Start here](https://github.com/agent-passport-system/agent-passport-system/discussions/287) says where to post.

## Reference implementations and demos

| System | Work in this organization |
|---|---|
| NVIDIA OpenShell | [Reference middleware](https://github.com/agent-passport-system/aps-openshell-reference-middleware) exercising ancestor revocation checks before upstream HTTP dispatch on the tested relay path |
| 1Password | [Demo](https://github.com/agent-passport-system/aps-1password-demo) combining a runtime key held in 1Password with APS authority checks at the integrated execution boundary |
| ClickHouse | [Signed receipts](https://github.com/agent-passport-system/aps-clickhouse-receipts) and [MCP delegation](https://github.com/agent-passport-system/aps-clickhouse-mcp-delegation) |
| x402 | [Reference composition](https://github.com/agent-passport-system/aps-x402-composition) combining delegation, payment and receipts |
| OpenClaw | [APS trust verification plugin](https://github.com/agent-passport-system/openclaw-plugin-aps), with a known registration issue on current OpenClaw described in its README |
| SINT | [Interoperability specification](https://github.com/agent-passport-system/aps-sint-interop) |

These entries describe work in the linked repositories. Their READMEs define the implemented boundaries and limitations.

## Related work outside this organization

[Agent Governance Vocabulary](https://github.com/aeoess/agent-governance-vocabulary) develops shared terms across independent agent governance projects.

[Agent Authority Conformance](https://github.com/Agent-Authority-Conformance/aps-conformance-suite) is a conformance lab approved by LF Decentralized Trust, with test vectors, verifier adapters and run records.

## Contribute

Choose a repository and read its contribution instructions where provided. Bug reports with a reproducible example, documentation improvements and verifier work are welcome.

Issues labeled [help wanted](https://github.com/search?q=org%3Aagent-passport-system+is%3Aopen+is%3Aissue+label%3A%22help+wanted%22&type=issues) are scoped tasks open for anyone to take. [CONTRIBUTING.md](https://github.com/agent-passport-system/.github/blob/main/CONTRIBUTING.md) lists what a pull request needs.

The protocol and core SDKs use Apache-2.0. Each repository states its own license.

APS records claimed authority and check results. A signed receipt authenticates its contents, and does not by itself establish that an action occurred.

Maintained by Tymofii Pidlisnyi ([@aeoess](https://github.com/aeoess)).
