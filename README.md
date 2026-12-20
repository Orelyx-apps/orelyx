<div align="center">

<img src="banner.png" alt="Orelyx" width="100%">

**Raw memes, refined on-chain.**

Launch a memecoin on Robinhood Chain in one transaction. The whole supply goes into a locked Uniswap v4 pool.

<p>
  <a href="https://orelyx.vercel.app"><img src="https://img.shields.io/badge/Site-orelyx.vercel.app-3dffa2?style=flat-square&labelColor=05080a" alt="Site"></a>
  <a href="https://robinhoodchain.blockscout.com"><img src="https://img.shields.io/badge/Robinhood_Chain-4663-3dffa2?style=flat-square&labelColor=05080a" alt="Robinhood Chain 4663"></a>
  <a href="https://github.com/Orelyx-apps/contracts#reproduce-the-build"><img src="https://img.shields.io/badge/bytecode-reproducible-3dffa2?style=flat-square&labelColor=05080a&logo=ethereum&logoColor=white" alt="Reproducible bytecode"></a>
  <a href="https://github.com/Orelyx-apps/api"><img src="https://img.shields.io/badge/API-public-3dffa2?style=flat-square&labelColor=05080a" alt="Public API"></a>
  <img src="https://img.shields.io/badge/non--custodial-yes-3dffa2?style=flat-square&labelColor=05080a" alt="Non-custodial">
  <img src="https://img.shields.io/badge/license-MIT-3dffa2?style=flat-square&labelColor=05080a" alt="MIT">
</p>

</div>

---

Orelyx runs on Robinhood Chain. Anyone can launch a coin without code: one transaction deploys the token, creates its
Uniswap v4 pool and puts the whole supply of 1,000,000,000 tokens into it. The liquidity is held by the Orelyx Launcher,
which has no owner and no way to take it out. Orelyx never holds your funds or your keys, and anyone can rebuild the
contracts from source and compare them with the code on chain.

## How Orelyx works

| Part | What Orelyx does |
| :--- | :--- |
| Launch | One transaction deploys the token, creates the ETH pool, locks the whole supply as liquidity and can include the creator's first buy of up to 1 ETH |
| Trading fee | 0.9% on every swap in an Orelyx pool: 85% to the creator of the coin, 15% to Orelyx |
| Anti-sniper | For the first 6 seconds after a launch every swap except the creator's first buy pays a 99% fee |
| Locked liquidity | The Launcher owns every position and has no code that removes liquidity or changes a fee |
| Market | Live prices, candles, trades and holders of every Orelyx coin, and of the busiest pools of the network |
| Verification | The Launcher and the token can be rebuilt from source, and any address can be checked against them |

Orelyx runs on Robinhood Chain mainnet (4663). On the development network (46630) the Launcher is not deployed.

## The Launcher

| Parameter | Value |
| :--- | ---: |
| Supply of every coin | 1,000,000,000 with 18 decimals |
| Trading fee | 0.9% |
| Launch window fee | 99% for 6 seconds |
| Creator share of the fees | 85% |
| Treasury share of the fees | 15% |
| First buy of the creator | 1 ETH at most |

| Limit | What it means |
| :--- | :--- |
| No owner | The Launcher has no owner, no admin function and no upgrade path |
| No removal | No code decreases a position's liquidity, transfers it or changes the fee, the split or the treasury |
| Plain coins | Every coin is the same ERC-20: no owner, no mint, no burn, no tax, no blacklist, no pause |

[How each part works](https://github.com/Orelyx-apps/docs)

## Repositories

| Repository | What it holds |
| :--- | :--- |
| [contracts](https://github.com/Orelyx-apps/contracts) | The Launcher and token sources, their artifacts and a script that rebuilds the bytecode |
| [api](https://github.com/Orelyx-apps/api) | The public read API: coins, pools, candles, the Launcher and health |
| [docs](https://github.com/Orelyx-apps/docs) | How each part of Orelyx works |
| [interfaces](https://github.com/Orelyx-apps/interfaces) | The ABIs and the contract addresses, as JSON and typed constants |
| [verify](https://github.com/Orelyx-apps/verify) | Checks that an address is the Launcher or a coin it launched |

## Contracts on Robinhood Chain

| Contract | Address |
| --- | --- |
| OrelyxLauncher, launches coins and holds their liquidity | [`0xc443BE67e2DAfCf19b9Cdbbf41B65e9C5930A080`](https://robinhoodchain.blockscout.com/address/0xc443BE67e2DAfCf19b9Cdbbf41B65e9C5930A080) |
| Treasury (15% of the fees) | [`0x979B295977ee405b58870b401a47EF66C5e79F29`](https://robinhoodchain.blockscout.com/address/0x979B295977ee405b58870b401a47EF66C5e79F29) |
| Uniswap v4 PoolManager | [`0x8366a39CC670B4001A1121B8F6A443A643e40951`](https://robinhoodchain.blockscout.com/address/0x8366a39CC670B4001A1121B8F6A443A643e40951) |
| Uniswap v4 PositionManager | [`0x58daec3116aae6D93017bAAea7749052E8a04fA7`](https://robinhoodchain.blockscout.com/address/0x58daec3116aae6D93017bAAea7749052E8a04fA7) |

All addresses: [Robinhood Chain](https://github.com/Orelyx-apps/interfaces/blob/main/deployments/4663.json) · `git clone https://github.com/Orelyx-apps/contracts && cd contracts && npm ci && npm run reproduce:onchain` rebuilds the Launcher and compares it with its chain.
