# Speedrun Ethereum Challenges 0–5

This repository contains local implementations of Speedrun Ethereum Challenges 0 through 5. Each challenge is an independent Scaffold-ETH 2 project with its own dependencies, smart contracts, deployment scripts, tests, and frontend. Challenge 6 is under development and is intentionally excluded.

## Challenges

| Challenge | Project | What it covers |
| --- | --- | --- |
| 0 | `Challenge 0/challenge-tokenization` | Minting and transferring NFTs with an ERC-721 contract and a web app. |
| 1 | `Challenge 1/challenge-crowdfunding` | A group funding flow with conditional release or refunds. |
| 2 | `Challenge 2/challenge-token-vendor` | An ERC-20 token and a vendor for exchanging tokens and ETH. |
| 3 | `Challenge 3/challenge-dice-game` | A dice game and an example contract that exploits predictable block-hash randomness. |
| 4 | `Challenge 4/challenge-dex` | An ETH/token exchange with liquidity provision and a constant-product pricing model. |
| 5 | `Challenge 5/challenge-oracles` | Whitelist, staking, and optimistic oracle designs for bringing data on-chain. |

## Requirements

Install Node.js (the project READMEs specify Node 20.18.3 or newer), Yarn, and Git. Each challenge has its own `package.json` and lockfile; install and run commands from that challenge's project directory.

## Run a challenge locally

For example, to run Challenge 1 in PowerShell:

```powershell
Set-Location 'Challenge 1/challenge-crowdfunding'
yarn install
```

Copy the relevant `packages/hardhat/.env.example` to `packages/hardhat/.env` and fill in local values only when deploying to a public network. Never commit `.env` files or private credentials. For the local chain, no public deployment credentials should be needed:

```powershell
yarn chain
```

In another terminal, from the same challenge directory:

```powershell
yarn deploy
yarn start
```

`yarn chain` starts the local Hardhat network, `yarn deploy` runs the project's deployment scripts against the configured network, and `yarn start` launches the Next.js frontend. The package scripts also provide `yarn test` for the challenge's contract tests. Consult that challenge's own README and package scripts for network-specific setup and any challenge-specific steps.

To run another challenge, change to its project directory in the table above and repeat the install and run steps. Deployment addresses and artifacts are kept only where they are public project data; secrets and local environment files are excluded.
