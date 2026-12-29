---

applicant: Helixbox
type: Research, Development, Community Building, Security Audit, and Application Coordination
timeline: 2027-Q1
costs: 15,000 USD + 1,500 USD * runtime upgrade + 500 USD * hotfix
payment: 0xa8a0b5bEA167E9cDBaAAB52D9EF745Ea3c9fc73D (Ethereum, Base, Arbitrum, Optimism)

---

# Overview

Helixbox proposes to continue supporting RingDAO in Q1 2027, from January 1 to March 31. Our main priority is to help holders move their RING from Darwinia to Ethereum, including balances that are locked or held through applications. We will also continue developing DeGov and work to reduce operating costs across RingDAO and DeGov.

We request a base budget of **15,000 USD** for the quarter, down from [18,000 USD in Q4 2026](./26Q4-collaboration.md). The additional fees remain **1,500 USD per runtime upgrade** and **500 USD per hotfix**.

# Team Information

## Members and Roles

- [Denny Wang](https://github.com/hackfisher) Architect & Security Specialist
- [Echo Hu](https://github.com/hujw77) Smart Contract Developer & Security Auditor
- [Bear Wang](https://github.com/boundless-forest) Core Developer & Community Coordinator
- [YaLin Cai](https://github.com/fewensa) Core Developer & DevOps
- [Xavier Lau](https://github.com/acgxv) Core Developer

## Contact Information

- Contact name: Bear Wang
- Contact email: bear.wang@helixbox.ai

## Legal Structure

- Company Name: Helixbox Labs

# Completed Work and Recent Progress

1. **KTON migration.** We helped deploy [KtonDAO's governance contracts on Ethereum](https://github.com/ktondao/KtonDAO/pull/58). Holders can now [wrap KTON into gKTON](https://github.com/ringecosystem/degov/pull/1160), delegate their voting power, and vote through [DeGov](https://ktondao.degov.ai/). On December 9, we [distributed approximately 42,198.43 KTON to 531 addresses](https://eth.blockscout.com/tx/0xcc15c54c8c4af3014026a76fee7c162aa88c3a0e402122685332e729132e8add) on Ethereum based on the Darwinia snapshot.
2. **RING migration research.** We reviewed how to account for staked RING, fixed-term deposits, unclaimed rewards, and balances held by bridges, applications, and multisigs. On December 11, we [asked the community for feedback](https://github.com/orgs/ringecosystem/discussions/52) on moving RING to Ethereum and retiring Darwinia.
3. **DeGov.** We added [wallet connection and signing pages](https://github.com/ringecosystem/degov/pull/1150) so users can review and sign governance actions initiated through an AI agent. We also [fixed an indexing issue](https://github.com/ringecosystem/degov/pull/1167) that could delay proposal and voting updates when a contract call reverted.
4. **Darwinia maintenance.** We retired the legacy account migration code in [v7.0.6](https://github.com/darwinia-network/darwinia/releases/tag/v7.0.6). In [v7.0.7](https://github.com/darwinia-network/darwinia/releases/tag/v7.0.7), we updated the dispatch precompile to reject calls from the zero address. On December 28, we released [v7.0.8](https://github.com/darwinia-network/darwinia/releases/tag/v7.0.8) with updated dependencies for both the standard and tracing builds of the Darwinia node.

# Services Planned for the Upcoming Quarter

## RING Migration to Ethereum

In December, we proposed a three-month window ending March 11, 2027, for holders to move RING through [Darwinia Bridge](https://bridge.darwinia.network/). The exact cutoff and the decision to retire Darwinia remain subject to community governance. We will publish instructions for holders who have staked RING, locked it for governance, or made a fixed-term deposit.

We will test how the snapshot accounts for balances that holders cannot move themselves. For example, when a staking contract holds a deposit on a user's behalf, we will trace the deposit to its beneficiary and count the principal only once.

If the community approves the plan, we will record the final snapshot block and reconcile completed and pending bridge transfers to avoid duplicate payments. We will publish the proposed allocations for holders to verify and help resolve discrepancies before coordinating distribution on Ethereum.

## DeGov Development and Support

We will maintain the open-source DeGov framework, DeGov Square, DeGov Atlas, and the DeGov Agent API. Our priorities are to keep proposal status, vote totals, and execution records consistent across these services and to fix issues that DAOs and delegates encounter when creating proposals or voting.

## Infrastructure and Operating Costs

During the transition, we will maintain Darwinia, the bridge, and the applications that holders use to withdraw or migrate their assets. We will monitor transfers and handle security fixes and runtime upgrades as needed.

To reduce recurring expenses, we will review server capacity and RPC usage across RingDAO and DeGov, consolidate underused services, and retire infrastructure once holders and applications no longer depend on it.
