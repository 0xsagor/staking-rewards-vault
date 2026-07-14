# Staking Rewards Vault

An expert-level, gas-optimized staking vault designed to distribute rewards to token depositors proportional to their share of the total pool liquidity. This mechanism uses an algorithmic distribution model to calculate updates lazily on every interaction, avoiding loop iterations over staker registries.

## Features
- **Algorithmic Rewards Allocation:** Scale distribution across thousands of users efficiently.
- **Dynamic Lock/Unlock Flow:** Instantly stake and withdraw principal tokens.
- **Accurate Reward Accounting:** Uses high-precision math variables to mitigate rounding losses.

## Getting Started

1. Install project dependencies:
   ```bash
   npm install
