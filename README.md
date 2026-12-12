<p align="center">
  <a href="https://mopsy.family"><img src="https://raw.githubusercontent.com/mopsyfamily/mopsy-fairlaunch/main/docs/assets/mopsy-banner.png" width="100%" alt="MOPSY: fair launches on Elysium, liquidity locked for good"></a>
</p>

<p align="center">
  <a href="https://mopsy.family"><b>mopsy.family</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/mopsyfamily/mopsy-docs">Docs</a>
  &nbsp;·&nbsp;
  <a href="https://x.com/mopsyfamily">X</a>
  &nbsp;·&nbsp;
  <a href="https://t.me/mopsyfamily">Telegram</a>
</p>

MOPSY is a token launchpad on Elysium (chain 99901). A launch is one transaction: it deploys a fixed-supply token and
puts the supply into a Uniswap v4 pool, or onto a bonding curve that graduates into one. Pool liquidity is locked
permanently, and the contracts have no upgrade path.

| Repository | |
|---|---|
| [mopsy-fairlaunch](https://github.com/mopsyfamily/mopsy-fairlaunch) | The contracts, the mopsy.family app and the keeper |
| [mopsy-docs](https://github.com/mopsyfamily/mopsy-docs) | Documentation for creators, traders and developers, with every stated figure checked on chain |
| [mopsy-sdk](https://github.com/mopsyfamily/mopsy-sdk) | TypeScript SDK on viem: discovery, launches, quotes, transactions, bonding progress and token locks |
| [mopsy-indexer](https://github.com/mopsyfamily/mopsy-indexer) | Event indexer: launches, trades, graduations, locks and releases in SQLite, with a JSON API |
| [mopsy-integrations](https://github.com/mopsyfamily/mopsy-integrations) | Verified ABIs, addresses and event topics, with guides for trackers, aggregators, bots and wallets |

FairLaunchFactory on Elysium: `0xfB8DE533F6cc442803ff9C37187fc03cB15e07FF`. Every contract address is in
[the docs](https://github.com/mopsyfamily/mopsy-docs/blob/main/docs/developers/addresses.md). To report a
vulnerability, see [SECURITY.md](https://github.com/mopsyfamily/mopsy-fairlaunch/blob/main/SECURITY.md).
