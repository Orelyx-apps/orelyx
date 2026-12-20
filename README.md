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
</p>

</div>

---

Orelyx is a memecoin launchpad on Robinhood Chain. Anyone can launch a coin without code: one transaction deploys the token,
creates its Uniswap v4 pool and puts the whole supply of 1,000,000,000 tokens into it. The liquidity is held by the Orelyx
Launcher, which has no owner and no way to take it out. Orelyx never holds your funds or your keys, and anyone can rebuild
the contracts from source and compare them with the code on chain.

## How Orelyx works

| Part | What it does |
| :--- | :--- |
| Launch | One transaction deploys the token, creates the ETH pool, locks the whole supply as liquidity and can include the creator's first buy of up to 1 ETH |
| Trading fee | 0.9% on every swap in an Orelyx pool: 85% to the creator of the coin, 15% to Orelyx |
| Anti-sniper | For the first 6 seconds after a launch every swap except the creator's first buy pays a 99% fee |
| Locked liquidity | The Launcher owns every position and has no code that removes liquidity or changes a fee |
| Market | Live prices, candles, trades and holders of every Orelyx coin, and of the busiest pools of the network |
| Verification | The Launcher and the token can be rebuilt from source, and any address can be checked against them |

Orelyx runs on Robinhood Chain mainnet (4663).

## Repositories

The app itself is not public. These repositories hold everything that you can read, run and check.

| Repository | What it holds |
| :--- | :--- |
| [contracts](https://github.com/Orelyx-apps/contracts) | The Launcher and token sources, their artifacts and a script that rebuilds the bytecode |
| [api](https://github.com/Orelyx-apps/api) | The public read API: coins, pools, candles, the Launcher and health |
| [docs](https://github.com/Orelyx-apps/docs) | How each part of Orelyx works |
| [interfaces](https://github.com/Orelyx-apps/interfaces) | The ABIs and the contract addresses, as JSON and typed constants |
| [verify](https://github.com/Orelyx-apps/verify) | Checks that an address is the Launcher or a coin it launched |
