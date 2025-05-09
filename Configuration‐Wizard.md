# Configuration Wizard

The Configuration Wizard guides you through setting up your NFT Gallery & Minting dApp. This page explains each step of the wizard in detail.

## When Does the Wizard Appear?

The wizard appears automatically when:
- You run the application for the first time
- The configuration file (`public/projectConfig.json`) is missing
- You manually navigate to the configuration route

## Wizard Steps

The wizard takes you through four main steps:

### 1. Project Details

This step collects basic information about your project:

- **Project Name (Required):** The name of your dApp/gallery (e.g., "My Amazing Art"). This appears in the header and footer.
- **Project Description (Optional):** A short description for your project. This may appear in various places throughout the app.

### 2. Network Configuration

This step configures the blockchain networks your dApp will connect to:

- **For common networks** (Ethereum, Sepolia, etc.), key details like Chain ID, Symbol, and public RPC/Explorer URLs are pre-filled with sensible defaults.
- You typically only **need to enter your Smart Contract Address** for each network you plan to use.
- Other fields can be left as is to use the defaults, or you can override them.

For each network, you'll configure:

- **Contract Address (Required for networks you'll use):** The deployed address of your NFT smart contract on that specific network. Enter `UNUSED` or leave blank if you don't have a contract on a particular network.
- **Display Name:** How the network will appear in dropdowns (e.g., "Ethereum Mainnet"). Defaults are provided.
- **Chain ID:** The unique numeric ID for the blockchain (e.g., `1` for Ethereum).
- **RPC URL:** The connection link to the blockchain.
  - **Security Note:** For RPC URLs containing private API keys, it is strongly recommended to set these in your `.env` file (local) or Codespaces/Vercel Secrets rather than entering them here. The application will prioritize these secure settings if they exist.
  - The wizard's RPC field is primarily for public RPC endpoints or as a fallback.
- **Currency Symbol:** The blockchain's native currency (e.g., ETH, MATIC).
- **Block Explorer URL (Optional):** Link to a site like Etherscan for viewing transactions.
- **Owner Only UI:** Restrict visibility of this network in the UI to only the contract owner.

#### Adding Custom Networks

You can also **Add Custom Network Chains** if you use a blockchain not on the default list. For custom networks, you'll need to provide all essential details (Name, Chain ID, RPC URL, Symbol, Contract Address).

### 3. Display Preferences

This step configures how NFTs will be displayed in your gallery:

- **Primary Attribute (Optional):** Specify an attribute `trait_type` from your NFT metadata (e.g., "Edition", "Year Created") that you want to be highlighted on the gallery cards.

### 4. Review & Apply

The final step shows a summary of all your entered settings:

- Review all your configuration choices
- Click "Apply" to save the configuration

Depending on your environment, saving will work in one of these ways:
- **Modern browsers (Chrome, Edge, Brave):** The config file will be saved directly to your project's `public/` folder
- **GitHub Codespaces:** The configuration will be saved to your Codespace workspace
- **Manual download:** You'll be prompted to download `projectConfig.json`, which you'll need to place in the `public/` folder and restart your server

## Configuration File Location

The wizard creates a file named `projectConfig.json` which should be located in the `public/` folder of your project. This file contains all your configuration settings in JSON format.

## Editing Configuration Later

If you need to change your configuration after initial setup:

1. You can access the wizard again by navigating to the `/config` route in your application
2. Alternatively, you can manually edit the `public/projectConfig.json` file with a text editor

## Related Pages

- [Environment Variables](Environment-Variables) - For setting up secure RPC endpoints and API keys
- [Network Configuration](Network-Configuration) - For more details on blockchain network settings