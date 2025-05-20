---
title: Event-Based Indexing Standard for Offchain Subnames
description: A standardized mechanism for exposing events related to offchain subname operations
ensip:
   created: '2025-05-20'
   status: draft
---

## Abstract

This ENSIP proposes a standardized approach for exposing events related to offchain subnames. While ENSIP-16 established a framework for fetching offchain data, it did not address the challenge of efficiently indexing these names. This proposal introduces a consistent event format and API endpoint for providers to expose state changes in offchain subnames, enabling indexers to efficiently track and update offchain subname records without continuous polling.

## Motivation

Offchain subnames represent a scalable approach to ENS name resolution, but present unique challenges for indexers:

1. Unlike L1 and L2 names that emit blockchain events, offchain subnames lack a standardized mechanism for real-time state change notifications
2. Without event-based notifications, indexers are forced to continuously poll provider endpoints, leading to inefficiencies and delayed updates
3. Current implementations vary across providers, making it difficult to build consistent indexing services for the ENS ecosystem

By standardizing how providers expose events for offchain subnames, this ENSIP aims to improve indexing efficiency, enable real-time updates, and create a more reliable infrastructure for tracking offchain subname state changes at scale.

## Specification

### Event Types

Events are categorized into three primary types that represent the key states of a subname's lifecycle:

1. `SUBDOMAIN_CREATED`: Emitted when a subname is initially created
2. `SUBDOMAIN_UPDATED`: Emitted when a subname's records or other properties are modified
3. `SUBDOMAIN_DELETED`: Emitted when a subname is deleted

### Event Data Structure

Events MUST use the following standardized structure regardless of where they are published:

```json
{
  "chainId": 1,
  "payload": {
    "ensName": "[parent domain]",
    "subdomainName": "[subname]",
    "metadata": {
      "contentHash": "",
      "addresses": [{
        "address": "[ethereum address]",
        "coinType": 60
      }],
      "textRecords": [
        {
          "key": "[record key]",
          "value": "[record value]"
        }
      ]
    }
  },
  "createdAt": "[timestamp]",
  "blockNumber": "[eth_blockNumber]",
  "eventType": "[SUBDOMAIN_CREATED|SUBDOMAIN_UPDATED|SUBDOMAIN_DELETED]"
}
```

The `chainId` field represents where the 2nd-level domains are hosted (e.g., 1 for mainnet, 11155111 for Sepolia). For `SUBDOMAIN_DELETED` events, only the `ensName` and `subdomainName` fields are required in the payload.

### Standard Events Endpoint

Each gateway implementing this standard MUST provide a standardized endpoint for accessing these events:

```
GET /ens/events?from={timestamp}&blockNumber={number}&limit={number}&type={event_type}&chainId={chainId}
```

#### Parameters:

- `from`: Optional timestamp to start retrieving events from
- `blockNumber`: Optional block number to associate events with on-chain context
- `limit`: Optional maximum number of events to return
- `type`: Optional filter by event type
- `chainId`: Optional filter by chain ID

The endpoint MUST return events in the standardized format described above.

### Contract Interface

This standard proposes a dedicated interface for discovering the events endpoint:

```solidity
interface IOffChainResolver {
    function getEventsUrl() external view returns (string memory);
    
    event EventsUrlChanged(
        string previousEventsUrl,
        string newEventsUrl
    );
}
```

This interface allows resolvers to expose their events endpoint URL and provides an event to be emitted when the URL changes. Clients can use the `getEventsUrl()` method to discover the standardized events endpoint for event-based indexing.

## Migration Path for Existing Providers

Existing providers can adopt this standard through the following process:

1. **Data Mapping**: Map current database schemas to the standardized event format:
    - Identify existing subname records in the provider's database
    - Create a translation layer that converts proprietary data structures to the standardized JSON format

2. **Historical Snapshot**: For existing subnames, generate `SUBDOMAIN_CREATED` events:
    - Create a single `SUBDOMAIN_CREATED` event for each existing subname
    - Populate these events with the latest known records
    - Set the `createdAt` timestamp to the actual creation time if available, or use a default timestamp indicating the migration date

3. **Real-time Updates**: Implement processes to capture new state changes:
    - Modify existing state update workflows to generate all three event types
    - Implement the standardized API endpoint for exposing these events
    - Add the contract interface for event URL discovery

## Implementation Flexibility

This specification provides flexibility for providers in their backend implementation. Providers may host event data in any database system of their choice, provided they:

1. Implement the standardized API endpoint for event retrieval
2. Support the specified discovery mechanism
3. Store and expose event data according to the standardized JSON format described in this specification

This approach maintains consistency for clients and indexers while giving providers technical freedom in their infrastructure choices, ensuring that all events follow a uniform structure regardless of the underlying storage solution.

## Backwards Compatibility

This ENSIP is designed to be compatible with existing offchain name resolution systems. Providers may continue to use their current data storage and resolution mechanisms while implementing this standard as an additional API layer. Existing clients that do not support this event-based approach can continue to use the current resolution mechanisms.

## Security Considerations

1. **Rate Limiting**: Implementations should consider rate limiting for the events endpoint to prevent potential DoS attacks
2. **Data Validation**: Providers should validate event data to ensure it conforms to the specified format
3. **Authentication**: For sensitive or high-volume endpoints, providers may implement authentication mechanisms

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).