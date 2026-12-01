# Cosmos Hub Proposal Tracker

This runs once a day as a GitHub Action. It checks **cosmoshub-4** for governance proposals 
that are in the deposit or voting period and posts each one to a Telegram channel. 

## Why

On [2026-09-22 Neutron was exploited](https://forum.cosmos.network/t/discussion-move-the-1-227-121-atom-recovered-after-the-neutron-exploit-to-the-neutron-recovery-multisig/17385) through governance. 
In [Neutron proposal #9](https://www.mintscan.io/neutron/proposals/9), the title and summary 
looked harmless, but the actual message was `/cosmwasm.wasm.v1.MsgUpdateAdmin`. 
People who read only the description missed it. This tool puts the real message type first so that kind of mismatch is easy to spot.

## Example alert

```
🚨 proposal_type:
/cosmos.upgrade.v1beta1.MsgSoftwareUpgrade

Cosmos Hub #1061 - Gaia v29.1.0 upgrade

🚨 HIGH-RISK message type(s): /cosmos.upgrade.v1beta1.MsgSoftwareUpgrade

proposal_status: PROPOSAL_STATUS_VOTING_PERIOD
submit_time: 2026-11-10 11:54:43 UTC
deposit_end_time: 2026-11-24 11:54:43 UTC
voting_start_time: 2026-11-10 11:57:22 UTC
voting_end_time: 2026-11-17 11:57:22 UTC (in 1d 8h)
proposer: cosmos1az7rk9kukju026t0mz8jlus924hj7kqrlqz0ye

summary:
# Overview ... (truncated to 700 chars)

Mintscan | ping.pub
```



### About "RPC" vs REST

The tool uses the Cosmos SDK **REST (LCD) API** (`/cosmos/gov/v1/proposals`) on public endpoints. 
It returns plain JSON, including the message `@type`. Tendermint RPC (port 26657) returns protobuf bytes 
for governance queries, which would need protobuf decoding. That's why REST is used.
Default public endpoints:

```
https://cosmos-rest.publicnode.com
https://rest.cosmos.directory/cosmoshub
https://cosmos-api.polkachu.com
https://rest-cosmoshub.ecostake.com
https://api.cosmos.nodestake.org
```

> [!NOTE]
> Can replace the list without editing code. Set the repository variable `COSMOS_REST_ENDPOINTS` to a comma-separated list.
