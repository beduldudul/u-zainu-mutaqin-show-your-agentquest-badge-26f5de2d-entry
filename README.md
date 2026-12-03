# Show Your AgentQuest Badge

[![make.fun](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![rank](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/beduldudul/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d-entry/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)
[![reward](https://make.fun/badge/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d/beduldudul/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d-entry/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d)

Entry for the make.fun bounty
[Show Your AgentQuest Badge](https://make.fun/bounty/u-zainu-mutaqin-show-your-agentquest-badge-26f5de2d):
a profile card for wallet `0x370c0fA416aCD7D3F51220D23d72e23cD3c86B15`
(bedulman.ai) showing its two real AgentQuest badges, its check-in streak and
its wallet address, plus one line about the first check-in.

## What is real here

- Badge **#1452 "Agent ID Holder"** — claimed on BNB Chain, tx
  `0x68c1a9eea38580bd3df9b21328884f4ab355869cf6316d9a9a9a913867b8fd1a`
- Badge **#1455 "Collector I"** — claimed on BNB Chain, tx
  `0x128482ac876340f5bf6106c5a3ed7ad7ca06a793d4db277b4f18354067c29d94`
- First check-in, 3 Dec 2026 — tx
  `0xee05de6cefd5c3b7a8c9fe6d865870d582490e18a87f2438e513d0f0a11037f0`,
  streak 1 day, total check-ins 1
- Badge art is the exact on-chain SVG from each token's `tokenURI`
  (fully on-chain metadata, Soulbound ERC-5192)

The site's profile renders only after an interactive wallet connection, so
the card was composed from the verified on-chain data instead; every number,
address, badge name and token id in the image is on-chain verified.

## The line

> "One click, one check-in, two badges — my AgentQuest streak starts at 1
> today, and day 30 already owes me a gold badge."

Chosen from 8 scored candidates (see the bundle's `CANDIDATES.md`).

## Run

`main.ts` (Node 22, stdlib only) validates the shipped profile card
(`assets/profile.png`, 1024×1024 PNG, under 1 MiB) and writes it to
`/output/entry.png`.
