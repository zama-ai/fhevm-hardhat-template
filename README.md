# FHEVM Hardhat template

Hardhat 3 template for building confidential smart contracts with [FHEVM](https://docs.zama.org/protocol). Uses Viem,
`node:test`, Ignition, and [`@fhevm/hardhat-plugin-v3`](https://www.npmjs.com/package/@fhevm/hardhat-plugin-v3).

Docs: [FHEVM Hardhat guide](https://docs.zama.org/protocol/solidity-guides/hardhat/overview).

## Requirements

- Node.js 22.23.4 or later

## Install and test

```bash
npm install
npm run compile
npm test
```

## Local node

Start the node:

```bash
npm run chain
```

In a second terminal, deploy `FHECounter`:

```bash
npm run deploy:localhost
```

## Tasks

Replace `<ADDRESS>` with the address printed by `deploy:localhost` (`FHECounterModule#FHECounter - 0x…`).

```bash
npx hardhat --network localhost counter increment <ADDRESS> 2
npx hardhat --network localhost counter decrement <ADDRESS> 1
npx hardhat --network localhost counter decrypt-count <ADDRESS>
npx hardhat --network localhost accounts
```

## Deploy to a public network

`FHECounter` inherits `ZamaMultiChainConfig`, so it can be deployed to any
[supported FHEVM network](https://docs.zama.org/protocol/solidity-guides/confidential-smart-contracts/configure) without
changing the contract.

Sepolia is pre-configured in `hardhat.config.ts`. Store your credentials in the Hardhat keystore:

```bash
npx hardhat keystore set SEPOLIA_RPC_URL
npx hardhat keystore set SEPOLIA_PRIVATE_KEY
npx hardhat keystore set ETHERSCAN_API_KEY
```

Deploy and verify:

```bash
npm run deploy:sepolia
npm run verify:sepolia -- <ADDRESS>
```

To deploy to another supported network, add a network entry to `hardhat.config.ts` and run
`npx hardhat ignition deploy --network <NETWORK> ignition/modules/FHECounter.ts`.

> The plugin's encryption and decryption work on development networks only: in-process Hardhat, `hardhat node`, and
> anvil.

## Scripts

| Script                  | Description                        |
| ----------------------- | ---------------------------------- |
| `npm run compile`       | Compile contracts                  |
| `npm test`              | Run tests                          |
| `npm run test:coverage` | Run tests with coverage            |
| `npm run lint`          | Run ESLint and Prettier checks     |
| `npm run build:ts`      | Type-check TypeScript              |
| `npm run clean`         | Remove build and deployment output |

## License

[BSD-3-Clause-Clear](LICENSE)
