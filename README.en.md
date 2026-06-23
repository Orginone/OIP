# Open Interconnect Protocol (OIP)

> Let rights flow like data, let interests be programmable like money.

English | [中文](./README.md)

## What is OIP

The Open Interconnect Protocol (OIP) is a **foundational protocol for rights
circulation over networks**. It elevates permissions to first-class citizens,
enabling them to be standardized, transmitted, dynamically composed, and
programmatically executed—just like data.

OIP is not yet another data interoperability protocol. It is a **meta-protocol
for interoperability**—it does not care how data is stored or through which
channel it is transmitted. It cares about one thing only: **who has the right
to do what to what, and where does that right come from**.

## Key Features

- **Rights as Assets**: Every permission is an independently existing digital
  asset with its own identifier, lifecycle, and ownership
- **Traceable Delegation Chain**: Every transfer of permission has a complete
  chain record that is verifiable and auditable
- **Protocol-Agnostic Execution**: Permission verification and execution do not
  depend on any specific platform, blockchain, or centralized service
- **No Central Dependency**: Any participant implementing the specification can
  interoperate without prior agreement
- **Equal for Humans, Agents, and Things**: Humans, AI Agents, and IoT devices
  use the same identity and permission system
- **Deny by Default**: Any operation not explicitly authorized is denied

## Protocol Architecture

```text
┌─────────────────────────────────────────┐
│           Application Layer              │
├─────────────────────────────────────────┤
│          Enforcement Layer               │
│       PDP / PEP / Policy Decision        │
├─────────────────────────────────────────┤
│           Transfer Layer                 │
│   Issue, Delegate, Revoke, Verify API    │
├─────────────────────────────────────────┤
│          Description Layer               │
│       RDL Rights Modeling                │
├─────────────────────────────────────────┤
│          Identity Layer                  │
│        DID / VC Decentralized ID         │
└─────────────────────────────────────────┘
```

## Specification

The complete protocol specification is available at
[docs/OIP.md](docs/OIP.md), including:

- Rights Description Language (RDL) specification and JSON Schema
- Rights Token structure and delegation chain verification algorithm
- Transfer protocol (RESTful API) and error code definitions
- Revocation propagation mechanisms (immediate/lazy/TTL cascade)
- Security threat model and privacy considerations
- Conformance requirements and interoperability test matrix

## Quick Understanding

**Scenario**: Alice authorizes Bob to read her sensor data, and Bob can
further delegate to Carol.

```text
Alice ──issue token──> Bob ──delegate(narrow)──> Carol
                          │                       │
                          └── chain verifiable ───┘
                              Rights can only narrow
                              never expand
```

**Token example** (JWT format):

```json
{
  "iss": "did:oip:alice",
  "sub": "did:oip:bob",
  "cap": ["read", "query"],
  "exp": 1798761599,
  "ddepth": 0
}
```

## Neutrality

OIP is a neutral and impartial open protocol:

- **No implementation language prescribed**: Can be implemented in any
  programming language
- **No technology stack prescribed**: Does not depend on specific frameworks,
  databases, or blockchains
- **No deployment architecture prescribed**: Centralized, decentralized, or
  hybrid deployments all work
- **No mutual dependency**: Participants only need to implement the protocol
  specification to interoperate

## Contributing

1. Fork this repository
2. Create a feature branch (`feat/xxx`)
3. Commit your changes
4. Create a Pull Request

## License

This project is licensed under the **GNU Affero General Public License v3
(AGPLv3)**.

[![AGPLv3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
