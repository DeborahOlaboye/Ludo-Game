# Ludo Game Smart Contracts

A blockchain-based Ludo game implementation with staking mechanics using ERC20 tokens.

## Contracts Overview

### LudoToken (ERC20)
- **Symbol**: LUDO
- **Purpose**: Game currency for staking and rewards
- Standard ERC20 token with initial supply minted to deployer

### LudoGame
- **Max Players**: 4
- **Stake Amount**: 5 LUDO tokens per registration + per dice roll
- **Win Condition**: First player to reach 100 points
- **Colors**: Red, Green, Blue, Yellow (one per player)

## Game Mechanics

1. **Registration**: Players stake 5 LUDO tokens and choose a unique color
2. **Dice Rolling**: Each roll costs 5 LUDO tokens, generates random 1-6 result
3. **Movement**: Players move around a 40-position board, accumulating score
4. **Winning**: First to get 100 points wins all staked tokens

## Deployed Addresses (Lisk Sepolia)

- **LudoToken**: `0xD66b62949c4F1C1B30a7deA2eBA2c77634de3EeA`
- **LudoGame**: `0xaDd44781cdB49a06b96814F49d73d4D21C8D9e88`

## Verification Links

- [LudoToken Contract](https://sepolia-blockscout.lisk.com/address/0xD66b62949c4F1C1B30a7deA2eBA2c77634de3EeA#code)
- [LudoGame Contract](https://sepolia-blockscout.lisk.com/address/0xaDd44781cdB49a06b96814F49d73d4D21C8D9e88#code)