## Behavior

- **Schedule:** daily at 01:00 UTC, set in `.github/workflows/hub-proposal-tracker.yml`. Daily is enough because voting lasts 7 days 
  and expedited voting lasts 3 days. Also, can run manually.
- **What is posted:** one message per proposal in `VOTING_PERIOD` or `DEPOSIT_PERIOD`, with voting proposals first. 
  A proposal is posted every day it stays active, so it acts as a daily reminder until voting ends.
- **No active proposals:** nothing is posted.
- **Endpoint failover:** the endpoints are tried in order. Before an endpoint is used, its chain-id is checked to be `cosmoshub-4`.
  - If an endpoint fails and a later one works, a ⚠️ warning is posted to Telegram. Set `NOTIFY_ON_FAILOVER=false` to turn this off.
  - If all endpoints fail, a ❌ error listing each failure is posted and the run is marked failed.
- **Telegram failures:** each send is retried and Telegram's rate limits are respected. 
  If an HTML message is rejected, it is resent as plain text. If it still fails, a ❌ error notice is posted. 
  If the script crashes, or a workflow step fails before the script can report it, 
  the last workflow step sends a ❌ notice with a link to the run. If Telegram is unreachable altogether, 
  the run is marked failed and GitHub emails the repo owner.

## Header icons

| Icon  | Meaning                                                                                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 📝    | `Text` proposal. Nothing runs on-chain                                                                                                                          |
| ⚠️    | Runs on-chain messages. Check that they match the description                                                                                                   |
| 🚨    | Runs a high-risk message: CosmWasm admin or code changes, fund transfers, community pool spends, upgrades, IBC client changes, any `MsgUpdateParams`, or authz  |

## Extra 🚩 flags:
- The title or summary says "signaling", "text proposal", "no on-chain" and similar, but the proposal runs messages.
- The proposal uses `authz MsgExec`, so it acts on behalf of another account.

Wrapper messages are expanded to show what really runs. 
For example, `MsgExec → /cosmos.bank.v1beta1.MsgSend` or `MsgExecLegacyContent → /cosmos.gov.v1beta1.TextProposal`.

> [!IMPORTANT]
> **60-day inactivity rule:** GitHub turns off scheduled workflows in public repos after 60 days with
> no repository activity, such as commits. Before it does, GitHub emails the repo owner.
