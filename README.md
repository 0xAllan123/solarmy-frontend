# 🎮 Solarmy NFT Collection Game

Front-end application for the **Solarmy NFT Collection Game**, built with **Next.js** and **TypeScript**.  
The app connects to the **Solana** blockchain, integrates popular Solana wallets, and provides an interactive UI
for viewing and interacting with the Solarmy NFT collection.

## ✨ Features

- **Solana wallet integration** using `@solana/wallet-adapter` (Phantom, Solflare, and more)
- **NFT collection views** powered by `@metaplex/js` and `@nfteyez/sol-rayz`
- **Real-time updates** via `socket.io-client`
- **Modern UI** built with `MUI` and `Emotion` for styling
- **Responsive design** optimized for desktop and mobile
- **SEO-friendly** using `next-seo`

## 🛠 Tech Stack

- **Framework**: Next.js 12, React 17, TypeScript
- **UI**: MUI (`@mui/material`), Emotion (`@emotion/react`, `@emotion/styled`), SCSS (`sass`)
- **Blockchain / Web3**: `@solana/web3.js`, `@project-serum/anchor`, `@solana/wallet-adapter-*`, `@metaplex/js`
- **Data & Utilities**: `axios`, `moment`, `firebase`, `react-toastify`, `socket.io-client`

## 🚀 Getting Started

### Prerequisites

- **Node.js** 14+ (LTS recommended)
- **Yarn** or **npm**
- Access to the required **Solana RPC endpoint** and any project-specific API keys / Firebase config.

### Installation

Clone the repository and install dependencies:

```bash
git clone <your-repo-url>
cd Solarmy-FE
yarn install   # or: npm install
```

### Running the App (Development)

```bash
yarn dev       # or: npm run dev
```

The app will be available at `http://localhost:3000`.

### Production Build

```bash
yarn build
yarn start
```

This builds the optimized production bundle and starts the Next.js server.

## 📁 Project Scripts

From `package.json`:

- **`yarn dev`** – start the development server
- **`yarn build`** – create an optimized production build
- **`yarn start`** – run the production server
- **`yarn lint`** – run ESLint checks

## 🔐 Environment Configuration

Create a `.env.local` file at the project root for local development. Typical variables may include:

```bash
NEXT_PUBLIC_SOLANA_RPC_ENDPOINT=...
NEXT_PUBLIC_NETWORK=...
NEXT_PUBLIC_FIREBASE_API_KEY=...
# any other project-specific variables
```

> The exact variable names depend on your backend and infrastructure setup.  
> Keep secrets **out of version control**.

## 📦 Project Structure (High-Level)

Common Next.js structure (may vary slightly in this project):

- `src/pages` – Next.js pages and routes
- `src/components` – Reusable UI components
- `src/styles` – Global and modular styles (SCSS / CSS)
- `public` – Static assets

## 🧪 Testing & Quality

- Linting is configured via **ESLint** and `eslint-config-next`.
- Run `yarn lint` before committing to keep the codebase consistent.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.  
Feel free to open a pull request or create an issue with suggestions and improvements.

## 📄 License

This project is licensed under the terms specified by the project owner.  
If you intend to open source it, consider adding an explicit `LICENSE` file (e.g., MIT, Apache 2.0).

