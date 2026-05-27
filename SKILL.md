---
name: pharos-wallet-score
description: >
  Use this skill when the user wants to evaluate or score a wallet's activity on Pharos Network.
  Invoke when the user mentions "wallet score", "activity score", "how active is wallet",
  "rank my wallet", "wallet level", "onchain score", "wallet grade", or wants to know
  how active or valuable a wallet is on Pharos. Returns a comprehensive score with level,
  points, percentage, and breakdown by category.
version: 1.0.0
author: community
requires:
  skills:
    - pharos-skill-engine
  anyBins:
    - cast
    - jq
---

# Pharos Wallet Activity Score

Scores a wallet on Pharos Network across 4 categories (25 pts each, total 100):
1. Transaction count
2. Gas spent in PROS
3. Total token volume
4. Token variety (unique tokens)

## APIs to use (mainnet)
- Transactions: https://api.socialscan.io/pharos-mainnet/v1/explorer/address/{address}/transactions?limit=25&page=1
- Token transfers: https://api.socialscan.io/pharos-mainnet/v1/explorer/address/{address}/token_transfers?limit=25&page=1

## Levels
- 0-19: Newcomer
- 20-39: Bronze
- 40-59: Silver
- 60-79: Gold
- 80-94: Diamond
- 95-100: Legend

## Output format
Show score as: points/100, percentage, and level with emoji badge.
Show breakdown per category.
Show explorer link: https://www.pharosscan.xyz/address/{address}
