# Open Interconnect Protocol (OIP)

> Let rights flow like data, let interests be programmable like money.

English | [中文](./README.md)

---

## Why OIP

### A Unified Market Needs Infrastructure

A unified market is not built by a single administrative decree. Over two thousand years ago, Qin Shi Huang **standardized the script, axle widths, weights, and measures**, relying on the coercive power of a central authority to make the realm "follow one ethic"—this is **top-down unification**. Modern centralized platforms follow the same logic: if you join my platform, you must use my identity system, my permission model, my transaction rules, and my traffic gateway.

The cost of **centralized unification** is the loss of market vitality:

- **Traffic lock-in**: Merchant-customer relationships are intercepted by the platform; market traffic data becomes the platform's private property
- **Rights attached**: Permissions are statically welded into systems via ACLs and role bindings, unable to flow
- **Migration blocked**: Proprietary permission and transaction models make it hard for market participants to choose their own technology
- **Innovation suppressed**: New entrants must adapt to incumbent platforms' proprietary protocols, with high barriers

But the history of the Internet tells us that the unification that truly changed the world was not achieved by coercion, but by **protocols**. TCP/IP forced no one, yet it unified the global network. HTTP forced no one, yet it unified the World Wide Web. SMTP forced no one, yet it unified email. **Protocols are the infrastructure of a unified market**—they command no one, yet everyone can interoperate on them.

**What OIP does is unify the flow of rights through protocol, providing the underlying infrastructure for a unified market.**

### The Open Protocol Way

OIP does not rely on a central authority to issue standards and enforce them. Instead, it is **based on the equal rights of every individual**, leveraging the capabilities of intelligent agents to enable participants to autonomously negotiate and communicate, gradually converging on a globally unified protocol that everyone follows.

```text
Centralized Unification           Open Protocol Unification
┌──────────────┐                 ┌──────────────┐
│ Central Power │                 │  Each Peer    │
│ ↓ Issue std   │                 │  ↕ Negotiate  │
│ ↓ Enforce     │                 │  ↕ Agent comm │
│ ↓ Lock traffic │                │  ↓ Converge   │
│ ↓ Suppress    │                 │  ↓ Unify      │
└──────────────┘                 └──────────────┘
  Script, axle widths              TCP/IP, HTTP, OIP
```

This is no utopia—the Internet itself is the proof. OIP simply extends the Internet's unification of "data transport" to the unification of "rights circulation."

### Emergence of the Optimal Balance

The deep logic of open protocols is consistent with the laws of "finding optimal solutions" in nature and mathematics:

| Domain | Law | Correspondence to Open Protocols |
| --- | --- | --- |
| **Mathematics** | Shortest path theorem | Participants autonomously negotiate to find the shortest path for rights circulation |
| **Physics** | Principle of least action | Systems naturally evolve to the lowest-energy, highest-efficiency state |
| **Biology** | Evolution | Diverse participants evolve optimal collaboration patterns through trial and selection |
| **Optimization** | Gradient descent in high-dimensional space | Local adjustments by all participants converge to a global optimum |

In the OIP network, **humans, human-agent, and agent-agent** communicate openly based on a unified protocol. Every negotiation, transaction, and delegation is a "local gradient update." Without central scheduling, the network gradually converges to the **optimal balance point** of rights circulation—lowest cost, highest efficiency, widest coverage.

```text
       Human ←→ Human
         ↘     ↙
   Agent ←→ Agent
         ↗     ↖
       Human ←→ Agent

  Open communication based on unified protocol
  Local negotiation → Global convergence
  Emergence of optimal balance
```

### Why Now

Three trends make OIP inevitable:

1. **Rights need to flow**: Data element markets, digital asset trading, and cross-organization collaboration all require rights to circulate online like data, not be locked in systems
2. **Agents are ready**: AI Agents can autonomously negotiate, adapt protocols, and orchestrate processes—making the "autonomous negotiation" of open protocols more than just an idea
3. **Decentralized tech is mature**: DID, Verifiable Credentials, and delegation chain verification are standardized, giving open protocols a deployable foundation

---

## What is OIP

The Open Interconnect Protocol (OIP) is a **foundational protocol for rights circulation over networks**. It elevates permissions to first-class citizens, enabling them to be standardized, transmitted, dynamically composed, and programmatically executed—just like data. On this basis, OIP also defines a **decentralized circulation and trading market protocol**, returning market traffic to users and reflecting market conditions objectively and neutrally, without being locked in by any centralized platform.

OIP is not yet another data interoperability protocol. It is a **meta-protocol for interoperability**—it does not care how data is stored or through which channel it is transmitted. It cares about one thing only: **who has the right to do what to what, and where does that right come from**.

---

## Key Features

- **Rights as Assets**: Every permission is an independently existing digital asset with its own identifier, lifecycle, and ownership
- **Traceable Delegation Chain**: Every transfer of permission has a complete chain record that is verifiable and auditable
- **Protocol-Agnostic Execution**: Permission verification and execution do not depend on any specific platform, blockchain, or centralized service
- **No Central Dependency**: Any participant implementing the specification can interoperate without prior agreement
- **Equal for Humans, Agents, and Things**: Humans, AI Agents, and IoT devices use the same identity and permission system
- **Deny by Default**: Any operation not explicitly authorized is denied
- **Market Neutrality**: The protocol favors no market participant; traffic data belongs to participants; markets can interoperate
- **Anti Vendor Lock-in**: The protocol only specifies interoperability requirements, without binding to specific tech stacks, platforms, or vendors
- **Low Adaptation Cost**: Provides low-intrusion adaptation paths for existing applications and systems via agent programming
- **Unified Physical & Virtual**: Physical and virtual assets (software, data, services) use a unified circulation protocol
- **Local-First Routing**: Prioritizes local or LAN paths to improve performance and reduce latency

---

## Protocol Architecture

```text
┌─────────────────────────────────────────┐
│           Application Layer              │
│  Markets, exchanges, sharing platforms,  │
│  internal organizational systems         │
├─────────────────────────────────────────┤
│       Agent Adaptation Layer             │
│  Agent programming, protocol bridging,   │
│  legacy system adaptation                │
├─────────────────────────────────────────┤
│       Market Circulation Layer           │
│  Listing, discovery, matching,           │
│  settlement, traffic metrics             │
├─────────────────────────────────────────┤
│          Enforcement Layer               │
│       PDP / PEP / Policy Decision        │
├─────────────────────────────────────────┤
│           Transfer Layer                 │
│   Issue, Delegate, Revoke, Verify API    │
│   Local/LAN-first routing                │
├─────────────────────────────────────────┤
│          Description Layer               │
│       RDL Rights Modeling                │
├─────────────────────────────────────────┤
│          Identity Layer                  │
│        DID / VC Decentralized ID         │
└─────────────────────────────────────────┘
```

---

## Specification

The complete protocol specification is available at
[docs/OIP.md](docs/OIP.md), including:

- Rights Description Language (RDL) specification and JSON Schema
- Rights Token structure and delegation chain verification algorithm
- Transfer protocol (RESTful API), error codes, and local/LAN-first routing
- Revocation propagation mechanisms (immediate/lazy/TTL cascade)
- **Market circulation and trading protocol** (listing, discovery, matching, settlement, traffic metrics)
- **Agent adaptation layer** (adaptation connectors, agent programming model, low-cost onboarding)
- Security threat model and privacy considerations
- Conformance requirements and interoperability test matrix

---

## Quick Understanding

**Scenario 1**: Alice authorizes Bob to read her sensor data, and Bob can further delegate to Carol.

```text
Alice ──issue token──> Bob ──delegate(narrow)──> Carol
                          │                       │
                          └── chain verifiable ───┘
                              Rights can only narrow
                              never expand
```

**Scenario 2**: A buyer purchases a physical asset across markets.

```text
Buyer ──discover──> Market-X + Market-Y
       ──offer────> Lister
       ──settle───> Settler ──deliver rights token──> Buyer
```

**Scenario 3**: Cross-department resource sharing within an organization.

```text
Dept A ──list──> Internal Circulation Platform ──discover──> Dept B
                                                             └── gets usage token
                                                               (LAN-first routing, zero WAN latency)
```

---

## Neutrality

OIP is a neutral and impartial open protocol:

- **No implementation language prescribed**: Can be implemented in any programming language
- **No technology stack prescribed**: Does not depend on specific frameworks, databases, or blockchains
- **No deployment architecture prescribed**: Centralized, decentralized, or hybrid deployments all work
- **No mutual dependency**: Participants only need to implement the protocol specification to interoperate
- **Traffic belongs to users**: Traffic data is recorded by participants themselves, not locked in by centralized platforms
- **Competitive adaptation**: Adaptation connectors are themselves OIP assets that can be listed and circulated, preventing new lock-in

---

## Who Should Join

OIP's value grows with every participant. If you are one of the following, OIP needs you:

### Market Participants

**Marketplaces, trading platforms, sharing platforms**: Build your market on OIP and gain cross-market interoperability without being locked in by centralized platforms. Your customer relationships and traffic data belong to you.

### Large Organizations

**Enterprise groups, government agencies, industry alliances**: Standardize internal cross-department and cross-subsidiary resource circulation with a unified protocol, replacing inefficient ticket-based approval workflows. LAN-first routing enables zero WAN latency for internal circulation.

### Technology Vendors

**Cloud providers, middleware vendors, SaaS platforms**: Implement the OIP protocol to let your products natively join the decentralized circulation network. Adaptation connectors are your products, listable and tradable.

### Agent Developers

**AI Agent developers, automation platforms**: Build agents that can autonomously negotiate, trade, and orchestrate using OIP's agent programming model. Agents are first-class participants in OIP.

### Data and Asset Owners

**Data providers, device manufacturers, content creators**: Standardize and circulate your asset rights with OIP. You decide who has the right to use, under what conditions—rights flow with you.

### Standards Bodies and Open Source Communities

**Standards organizations, open source foundations, academic research**: Participate in protocol evolution, contribute interoperability test cases, and promote ecosystem neutrality. OIP belongs to all participants, not to any single entity.

---

## How to Join the Ecosystem

### Protocol Evolution Path

OIP is not built overnight. It evolves in phases, each laying the foundation for the next:

```text
Phase 1: Foundation        Phase 2: Market          Phase 3: Agent Emergence
┌──────────────┐           ┌──────────────┐         ┌──────────────┐
│ Core protocol │ ───────> │ Market layer  │ ──────> │ Agent autonomy │
│ ID/Rights/Token│          │ List/Find/Settle│       │ Negotiate/Trade│
└──────────────┘           └──────────────┘         └──────────────┘
  Peer interop              Traffic to users         Optimal balance
```

| Phase | Goal | Milestone |
| --- | --- | --- |
| **Phase 1: Foundation** | Implement core layers (identity, rights description, token, transfer) | Two independent implementations interoperate |
| **Phase 2: Market Connectivity** | Implement market circulation layer, build OIP-based markets | Multiple markets interoperate cross-platform, traffic belongs to participants |
| **Phase 3: Agent Emergence** | Agents autonomously negotiate, trade, and orchestrate based on the protocol | Humans and agents communicate openly, optimal balance emerges |

### Participant Action Guide

**Step 1: Implement the Protocol**

Implement the OIP core layers (identity, rights description, token, transfer) following the [docs/OIP.md](docs/OIP.md) specification. You are free to choose your tech stack, as long as you meet the conformance requirements.

**Step 2: Connect to the Market**

Implement the market circulation layer and build an OIP-based circulation/trading market. Your market automatically gains interoperability with other OIP markets.

**Step 3: Provide Adapters**

Develop adaptation connectors for existing systems—ERP, CRM, e-commerce platforms—enabling legacy systems to join the OIP network with low intrusion. Adaptation connectors are listable and tradable as your assets.

**Step 4: Contribute to the Ecosystem**

Contribute interoperability test cases, reference implementations, and best practices. Participate in protocol evolution discussions. Every contribution makes the network stronger.

```text
Implement ──> Connect ──> Adapt ──> Contribute
    │            │           │           │
    ▼            ▼           ▼           ▼
Interoperability  Traffic    Adapter     Influence
                  Sovereignty  Assets
```

---

## Contributing

1. Fork this repository
2. Create a feature branch (`feat/xxx`)
3. Commit your changes
4. Create a Pull Request

---

## License

This project is licensed under the **GNU Affero General Public License v3 (AGPLv3)**.

[![AGPLv3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

AGPLv3 ensures that the protocol and its derivative implementations remain open—any network service based on OIP must disclose its source code, preventing the protocol from being privatized into a new lock-in via fork.
