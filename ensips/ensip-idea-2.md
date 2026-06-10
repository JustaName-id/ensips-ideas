---
title: Agent Permission Declarations
description: A text record by which an AI agent declares the permissions a user should grant for it to act on their behalf, independent of any specific permission system
contributors: justghadi.eth (@Ghadi8), leofranklin.eth (@LeoFranklin015)
ensip:
  created: '2026-06-04'
  status: draft
requires: 5, 9, 11, 26
---

## Abstract

This ENSIP defines a single ENS text record, `agent-permissions`, through which an AI agent declares the permissions a user should grant for the agent to operate on the user's behalf. The record holds a JSON document describing a set of requested permissions in a **canonical, permission-system-agnostic** vocabulary. Because the declaration is neutral, a client can translate it into the request format of any permission system — for example ERC-7715 `wallet_requestExecutionPermissions`, Porto/JAW `wallet_grantPermissions`, Rhinestone Smart Sessions, or ZeroDev permissions — and present it to the user for approval on first interaction.

This ENSIP standardizes only the **declaration** (the record and its schema). It deliberately does not standardize the grant flow itself or the per-system translation; those are left to wallets and clients.

## Motivation

ENSIP-26 lets an agent publish a discoverable, multichain identity (`agent-context`, `agent-endpoint[<protocol>]`), and ENSIP-25 lets an ENS name attest to an on-chain agent registration. What is still missing is a way for an agent to tell a user, ahead of time, **what authority it needs** to act for them.

Today this is negotiated ad hoc and per-wallet. The same agent must be configured separately against each permission system, and the user only discovers what the agent wants after a back-and-forth. Meanwhile a growing set of permission systems already exist — Porto, MetaMask, JAW.id, Rhinestone, ZeroDev — and while their wire formats differ, they share the same underlying primitives: spending limits, contract-call scopes, expiries, and rate limits.

If the agent publishes its required permissions as part of its ENS identity, then:

1. A user (via their wallet) can resolve the declaration during the **first interaction** and grant the needed permissions in one step, rather than discovering them incrementally.
2. The declaration is written once, in a neutral form, and works with **any** permission system the user's wallet supports.
3. The permission set travels with the agent's existing ENS identity, alongside `agent-context` and `agent-endpoint`.

## Specification

### Record key

Agents declare their required permissions through a single text record, set via `text(bytes32,string)` per [ENSIP-5](https://docs.ens.domains/ensip/5):

```
agent-permissions
```

The value is **either**:

- an inline JSON object (the document defined below), **or**
- a URI referencing the JSON document, using the `https://` or `ipfs://` scheme.

A client distinguishes the two by inspecting the first non-whitespace character: `{` indicates an inline JSON document; any other leading character MUST be treated as a URI to be fetched and then parsed. A client MUST support the `https://` and `ipfs://` schemes; it MUST ignore a value whose scheme is neither (and, if such a value is the only declaration, treat the agent as having declared no interpretable permissions). The inline-or-referenced form lets small declarations live entirely in the record while larger or content-addressed documents are referenced; it composes with the agent's other identity records under [ENSIP-26](https://docs.ens.domains/ensip/26) (`agent-context`, `agent-endpoint`) without depending on their format.

### Document structure

The JSON document has the following top-level shape:

```json
{
  "version": "1",
  "permissions": [ /* array of permission entries */ ]
}
```

- `version` (string, REQUIRED): the schema version. This ENSIP defines `"1"`.
- `permissions` (array, REQUIRED): zero or more permission entries.

The declaration describes a single, agent-wide permission set. It is not parameterized per protocol or endpoint. Each entry is independent; a client MUST NOT silently merge two entries that share the same `type` and `chainId` into one request, and SHOULD present each declared entry to the user on its own.

Numeric limits that can exceed `2^53` — token and native-token allowances — are encoded as decimal **strings** so they survive JSON parsing without precision loss. Counters and durations that are safely within range (`rate-limit` `count`, `expiry` `duration`/`timestamp`) are JSON **numbers**.

### Permission entry

Each entry in `permissions` has the following envelope:

```json
{
  "type": "<canonical-type>",
  "required": true,
  "data": { /* type-specific fields */ },
  "rules": [ /* optional constraints */ ],
  "chainId": "eip155:8453"
}
```

- `type` (string, REQUIRED): one of the canonical permission types defined below, or a custom type (see *Extensions*).
- `required` (boolean, REQUIRED): `true` if the agent cannot operate without this permission; `false` if it is optional and merely enhances capability. This is a **UX hint only**: it MUST NOT cause any permission to be granted automatically. The user always approves the actual grant.
- `data` (object, REQUIRED): the type-specific request. Values in `data` are the concrete limits the agent is requesting, not suggestions; the wallet MAY allow the user to adjust them at grant time.
- `rules` (array, OPTIONAL): zero or more constraints that further restrict the permission. Multiple rules are combined with logical AND.
- `chainId` (string, REQUIRED): a [CAIP-2](https://chainagnostic.org/CAIPs/caip-2) chain identifier scoping this permission to a specific chain. Every permission is chain-specific — a token address, contract target, or native-token allowance is meaningful only against a known chain — so an agent operating on multiple chains declares one entry per chain. In version `"1"`, `chainId` MUST use the `eip155` namespace (e.g. `eip155:8453`); the integer chain reference is the part following `eip155:`. The canonical permission types and the grantee derivation below are defined only for EVM chains, so non-`eip155` namespaces are reserved for a future version, and a client MUST drop any entry whose `chainId` is not `eip155` (applying the unknown-required handling in *Extensions* if it is marked `required`).

The human-readable explanation of *why* the agent needs a permission is intentionally not part of the entry; it belongs in the agent's `agent-context` record (ENSIP-26).

### Canonical permission types

This ENSIP defines a small, closed set of permission types chosen as the common denominator that every known permission system can express.

#### `native-token-spend`

Authority to spend the chain's native token (e.g. ETH) up to a recurring allowance.

| Field | Type | Description |
| --- | --- | --- |
| `allowance` | string | Maximum amount, in wei, per period. |
| `period` | string | One of the period units defined below. |

#### `erc20-token-spend`

Authority to spend a specific ERC-20 token up to a recurring allowance.

| Field | Type | Description |
| --- | --- | --- |
| `token` | string | ERC-20 contract address (`0x`-prefixed). |
| `allowance` | string | Maximum amount, in the token's smallest unit, per period. |
| `period` | string | One of the period units defined below. |

#### `contract-call`

Authority to call specific functions on a specific contract.

| Field | Type | Description |
| --- | --- | --- |
| `target` | string | Contract address (`0x`-prefixed). |
| `functions` | array of strings | Function signatures (e.g. `"transfer(address,uint256)"`) or 4-byte selectors (e.g. `"0xa9059cbb"`). An empty array means any function on `target`. |

### Rules

Rules are optional constraints attached to a permission entry. All rules on an entry MUST be satisfied (logical AND).

#### `expiry`

| Field | Type | Description |
| --- | --- | --- |
| `duration` | number | Validity window in seconds, measured from the moment the user grants the permission. MUST be a positive integer. |
| `timestamp` | number | Absolute Unix timestamp, in seconds, after which the permission is no longer valid regardless of grant time. |

At least one of `duration` or `timestamp` MUST be present; `duration` is RECOMMENDED. When both are present, the effective expiry is the **earlier** of `grantTime + duration` and `timestamp`. At grant time the client computes the absolute expiry and passes it to the permission system (e.g. ERC-7715's expiry rule, `wallet_grantPermissions` `expiry`). If `timestamp` is in the past when the declaration is resolved, the client MUST NOT grant the entry and, if it is marked `required`, SHOULD surface this to the user.

#### `rate-limit`

| Field | Type | Description |
| --- | --- | --- |
| `count` | number | Maximum number of uses per period. |
| `period` | string | One of the period units defined below. |

### Period units

Wherever a `period` field appears, its value MUST be one of:

```
minute, hour, day, week, month, year, forever
```

### Extensions

A `type` (for permissions) or a rule `type` beginning with `x-` is a custom extension. A client that does not recognize an `x-` type MUST ignore that entry or rule. If an ignored entry is marked `"required": true`, the client SHOULD surface to the user that the agent declares a required permission the client cannot interpret, rather than silently proceeding.

### Grantee

The **grantee** of a permission entry — the account that receives the grant — is the address obtained by resolving the agent's ENS name for the entry's chain via [ENSIP-9](https://docs.ens.domains/ensip/9) `addr(node, coinType)`. The coinType is derived from the integer chain reference of the entry's `chainId` — the part following `eip155:` (e.g. `8453` from `eip155:8453`): for Ethereum mainnet it is `60` (SLIP-44 ETH); for every other chain it is `0x80000000 | chainId` per [ENSIP-11](https://docs.ens.domains/ensip/11). This ENSIP defines no grantee field of its own.

- **Bound at grant time.** The client resolves the address once, presents it to the user, and grants to that address.
- **No re-resolution per use.** Clients MUST NOT re-resolve the name to re-target an existing grant; a record change affects only future grants.
- **Fail closed.** If resolution yields no address for the entry's chain, the entry MUST NOT be granted; if it is marked `required`, the client SHOULD surface this to the user.

### Resolution

A client consuming an agent's permission declaration:

1. Resolves the `agent-permissions` text record on the agent's ENS name (ENSIP-5).
2. If the value is inline JSON, parses it; if it is a URI, fetches the resource and parses it.
3. Validates `version`. If the version is unrecognized, the client SHOULD NOT attempt to grant any permission.
4. Drops permission entries and rules whose non-`x-` `type` is unknown, applying the extension handling above.
5. For each surviving entry, determines the grantee per the *Grantee* section.
6. Hands the resulting permission set, with each entry's resolved grantee, to the wallet, which translates each entry into its own permission request (e.g. ERC-7715 `wallet_requestExecutionPermissions`, `wallet_grantPermissions`...) and presents it to the user for approval.

This ENSIP standardizes steps 1–5. Step 6 — the translation and the grant — is intentionally left to wallets and clients.

## Rationale

**Why a neutral vocabulary rather than an existing format?** ERC-7715, Porto, JAW.id, Rhinestone, and ZeroDev all express the same primitives — spending limits, call scopes, expiries, rate limits — in different shapes. Declaring permissions in any one system's format would couple the agent's identity to that system. A small canonical vocabulary that maps cleanly onto all of them keeps the declaration usable by any wallet, which is the explicit goal.

**Why a closed type set with an `x-` escape hatch?** A purely open `{type, data}` envelope provides no interoperability guarantee, because agents and wallets would not agree on type names. A closed set guarantees that a compliant wallet can interpret a compliant agent's core declaration, while `x-` types allow experimentation without breaking that guarantee.

**Why declaration only?** Standardizing the grant flow or the per-system translation would make the proposal much larger and slower to converge, and would duplicate work the permission systems already do. The declaration is the missing, system-independent piece; the grant is already well served per wallet.

**Why does `required` not grant anything?** The record is published by the agent and is unsigned from the user's perspective. Treating it as authority would let an agent escalate by editing its own record. `required` is therefore only a hint to help the wallet build a sensible request and to inform the user.

**Why no grantee field?** ENSIP-26 already establishes the ENS name as the agent's single, multichain identity, and ENSIP-9/ENSIP-11 already standardize how that identity resolves to an address per chain. Declaring a grantee inside the permission document would create a second binding that could disagree with the name's address records — redundant surface that a compromised record could exploit. Deriving the grantee from standard multichain resolution keeps the name as the single root of identity, and lets an agent expose a session-key or stealth-address grantee through an offchain resolver (CCIP-Read) without any change to this record.

**Why duration-based, with an optional absolute timestamp?** The declaration is a long-lived published document, while permission systems take absolute expiries constructed at grant time. A relative `duration` lets the wallet derive a fresh expiry at each grant without the agent re-publishing as time passes, which is why it is the default. An absolute `timestamp` covers what `duration` cannot: a fixed calendar deadline shared by every grant (e.g. a time-boxed campaign or key rotation). When both are present the earlier applies, so neither can widen the other.

## Backwards Compatibility

This ENSIP introduces a new, optional text record and does not change the meaning of any existing record. Agents that do not publish `agent-permissions` are unaffected, and clients that do not understand it simply ignore it. It composes with ENSIP-26 (`agent-context`, `agent-endpoint[<protocol>]`) and ENSIP-25 (`agent-registration[<registry>][<agentId>]`) on the same name.

## Reference Implementation

Example declaration (inline) for an agent that pays for API usage in USDC on Base, may settle small amounts of native ETH, and is optionally allowed to wrap/unwrap ETH via WETH on mainnet within a bounded budget:

```json
{
  "version": "1",
  "permissions": [
    {
      "type": "erc20-token-spend",
      "required": true,
      "data": {
        "token": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
        "allowance": "50000000",
        "period": "day"
      },
      "rules": [
        { "type": "expiry", "data": { "duration": 2592000 } },
        { "type": "rate-limit", "data": { "count": 100, "period": "day" } }
      ],
      "chainId": "eip155:8453"
    },
    {
      "type": "native-token-spend",
      "required": false,
      "data": { "allowance": "1000000000000000", "period": "week" },
      "chainId": "eip155:8453"
    },
    {
      "type": "contract-call",
      "required": false,
      "data": {
        "target": "0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2",
        "functions": ["deposit()", "withdraw(uint256)"]
      },
      "rules": [
        { "type": "expiry", "data": { "duration": 2592000 } },
        { "type": "rate-limit", "data": { "count": 10, "period": "day" } }
      ],
      "chainId": "eip155:1"
    }
  ]
}
```

## Security Considerations

1. **The declaration is not authority.** `agent-permissions` is published by the agent and conveys no grant by itself. A malicious or compromised record can only cause the agent to *request* more than it should, which remains visible to the user at approval time. Wallets MUST require explicit user approval for every grant and MUST NOT auto-grant based on `required`.
2. **Referenced documents add trust surface.** When the record value is a URI, the fetched document is only as trustworthy as the host. Agents SHOULD prefer content-addressed `ipfs://` references, and clients SHOULD apply the same scrutiny they apply to other off-chain ENS data.
3. **Chain mismatch.** A permission's `chainId` may not match the chain the user is transacting on; clients MUST surface any mismatch rather than silently retargeting a token address to the wrong chain.
4. **Over-broad requests.** Entries such as `contract-call` with an empty `functions` array, or large allowances with `period: forever`, request broad authority. Wallets SHOULD highlight broad or unbounded requests and SHOULD allow the user to narrow `data` values before granting. Note that `contract-call` carries no value limit of its own: a `contract-call` granting a value-moving function on a token (e.g. `transfer`/`approve` on an ERC-20) confers transfer authority that the `native-token-spend` / `erc20-token-spend` allowances would otherwise bound. Wallets SHOULD treat such grants as value-moving — surfacing them with at least the scrutiny of a spend permission and encouraging an `expiry` and `rate-limit` — rather than as a generic call scope.
5. **Unknown required permissions.** If a `required` entry uses an unrecognized type, clients SHOULD inform the user rather than proceed as though the agent's needs were fully met.
6. **Record updates do not move existing grants.** The grantee is resolved from the agent's address records, so a compromised record can redirect *future* grants. Grants bind to the resolved address at grant time and MUST NOT be re-resolved, so existing authority cannot be silently transferred. Clients SHOULD surface the resolved grantee at approval time, and MUST resolve it via ENSIP-9/ENSIP-11 for the entry's chain rather than substituting the mainnet address.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
