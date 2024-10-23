# White Paper: iM (Internet Messaging)
version #0.1

## Introduction

iM (Internet Messaging) is a platform that combines blockchain technology with traditional communication channels. By integrating the capabilities of Internet Computer (IC) and other blockchains with familiar interfaces like Telegram and email, iM helps Telegram users easily engage with unique web3 ecosystems.

## Key Features

1. **Based on Telegram**: Users can create and manage mailboxes through a Telegram bot using their Telegram account.
2. **Personal Canisters**: Each user is allocated a dedicated canister on the Internet Computer platform for data storage and event processing.
3. **IC Event Subscription**: Users can subscribe to various events in the Internet Computer ecosystem via a namespace system.
4. **Email Integration**: Notifications about events can be forwarded to email, and events in IC can be triggered via email messages.
5. **Decentralized Management**: The platform is governed by Attention DAO, where all paying users automatically become participants.
6. **aVa Reputation System**: Active participants of Attention DAO receive decentralized reputation, which influences their decision-making power.
7. **Cross-Chain Notifications**: Future expansion is planned for notifications from/to other blockchain networks.

## Technical Architecture

```mermaid
graph TB
    User((User))
    TelegramBot[Telegram Bot]
    APIGateway[API Gateway]
    IdentityService[Identity Service]
    CanisterManagementService[Canister Management Service]
    UserCanisters[User Canisters]
    EventHubCanister[Event Hub Canister]
    EmailServer[Email Server]
    ReputationCanister[Reputation Canister]
    AttentionDAOCanister[Attention DAO Canister]
    ExternalBlockchains[External Blockchain Networks]

    User --> TelegramBot
    TelegramBot --> APIGateway
    EmailServer --> APIGateway
    APIGateway --> IdentityService
    APIGateway --> CanisterManagementService
    CanisterManagementService --> UserCanisters
    UserCanisters --> EventHubCanister
    EventHubCanister --> ExternalBlockchains
    EventHubCanister --> ReputationCanister
    EventHubCanister --> AttentionDAOCanister
    AttentionDAOCanister --> APIGateway
    AttentionDAOCanister --> EmailServer
```

### System Components

1. **Telegram Bot**: The main user interface for interacting with the system.
2. **API Gateway**: A central component processing requests from the Telegram Bot and Email Server.
3. **Identity Service**: Manages user authentication and authorization.
4. **Canister Management Service**: Manages the creation and maintenance of personal user canisters.
5. **User Canisters**: Individual canisters for storing user data and processing events.
6. **Event Hub Canister**: A central hub for routing events between different components.
7. **Reputation Canister**: Manages the aVa reputation system.
8. **Attention DAO Canister**: Governs the platform and community decision-making, registered as a legal entity.
9. **Email Server**: Handles incoming and outgoing email messages.
10. **External Blockchain Networks**: Integrates with external blockchain networks for event exchange.

## Tokenomics and Incentives

### $FOCUS Tokens
- Used to pay for platform services
- Distributed among active users for contributions to the ecosystem
- Utilized for voting within Attention DAO

### aVa Reputation System
- Reflects user activity and contribution to the ecosystem
- Affects voting power in DAO decisions
- Provides additional platform privileges

## Use Cases for iM

1. **Blockchain Event Monitoring**: Sending and receiving notifications in Telegram and via email about significant events in the Internet Computer network and other blockchains.
2. **Crypto Asset Management**: Tracking transactions and balance changes.
3. **DAO Participation**: Voting and decision-making in Attention DAO through a convenient Telegram interface.
4. **Cross-Chain Communication**: Information exchange between different blockchain networks.
5. **Decentralized Applications**: Integration of dApps with iM's notification system.

## Roadmap

1. **Q3 2024**: Launch of the basic version of iM with Telegram integration, email, and Internet Computer event support.
2. **Q4 2024**: Registration of a legal entity for Attention DAO. Integration with aVa Reputation.
3. **Q1 2025**: Integration with TON and other popular blockchain networks.
4. **Q1-Q4 2025**: Ecosystem development, partnerships with dApps, and user base expansion.

## Conclusion

iM bridges the blockchain world with familiar communication channels. Through integration with Telegram and email, the platform significantly simplifies user interaction with blockchain ecosystems. Decentralized management via Attention DAO and the aVa reputation system creates a fair and transparent environment for project growth.

iM not only lowers the barrier to entry for blockchain technology but also provides a powerful tool for developers and enterprises looking to integrate blockchain events into their processes. With the development of cross-chain functionality, iM will become a universal bridge between different blockchain networks, opening new opportunities for innovation and collaboration in the decentralized space.


