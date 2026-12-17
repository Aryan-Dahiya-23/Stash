<img src = "https://github.com/Aryan-Dahiya-23/Stash/blob/main/public/assets/stash%20image.png?raw=true" />

# Stash Wallet

Stash is a Colosseum Hackathon prototype for creating and importing Solana wallets, looking up wallet names and transferring SOL on **Devnet**. The Next.js app uses Solana Web3.js for balances and transfers and MongoDB for the name directory.

> Use a disposable browser profile and a fresh Devnet-only wallet. The wallet page reads private key material from a browser cookie. Never enter a recovery phrase or key associated with real assets.

## Explore the prototype

- Create a test wallet or import a disposable one, then follow the password verification flow.
- Copy the receiving address, look up a custom name and check the Devnet balance.
- Send test SOL with a password confirmation. The NFT, vault and swap screens illustrate proposed features.

## Prototype Hosting

The Stash Wallet prototype is currently hosted on Vercel. You can try it out using the following link:

[Try out Stash Wallet](https://stashwallet.vercel.app/)

## Getting Started

With Node.js, npm and MongoDB available, create `.env.local` in the project root.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/stash
NEXT_PUBLIC_SERVER_URL=http://localhost:3000
```

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). If the port changes, update the server URL and restart Next.js. Follow [Test a wallet on Devnet](docs/devnet.md) to check the directory and a test transfer.

Use `npm run lint` and `npm run build` to check changes.

## Tech Stack

- **Solana Web3.js:** Used for blockchain interaction and wallet functionalities.
- **React:** Front-end framework for building the user interface.
- **Vercel:** Hosting platform for the prototype.

## Roadmap

In future development, we plan to:
- Fully integrate DEX features for token swapping.
- Enhance NFT support with detailed management capabilities.
- Implement a multi-signature wallet for enhanced security.
- Add support for additional Solana-based assets and tokens.
- Migrate from centralized to decentralized storage using IPFS.
- Open-source Stash Wallet for community contributions.

## Contributing

We welcome contributions to the Stash Wallet project! If you would like to help improve Stash Wallet, feel free to fork the repository and submit a pull request.
