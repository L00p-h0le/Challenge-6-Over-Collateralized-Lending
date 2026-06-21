# Challenge 6: Over-Collateralized Lending

Welcome to Challenge 6 of Speedrun Ethereum!

In this challenge, you will build an over-collateralized lending protocol. Lending is one of the largest sectors in DeFi. This protocol will allow users to deposit ETH as collateral and borrow an ERC-20 token (Corn) against it, enforcing a minimum 120% collateral ratio.

## Objectives
- Build an over-collateralized lending system.
- Enforce collateral-to-debt ratios and manage positions.
- Allow users to deposit ETH, borrow Corn, and repay their debt to retrieve their collateral.
- Implement liquidation mechanics with a liquidator reward to maintain protocol solvency.

## Structure
- `packages/hardhat`: Smart contracts (Solidity, deployments, and testing)
- `packages/nextjs`: Frontend dashboard (React/Next.js)

## Quick Start
1. `yarn install`
2. `yarn chain` (in terminal 1)
3. `yarn deploy` (in terminal 2)
4. `yarn start` (in terminal 3)

Good luck building your own decentralized lending platform!