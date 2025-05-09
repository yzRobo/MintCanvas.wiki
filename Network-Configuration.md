# Network Configuration

This page provides detailed information about configuring blockchain networks for your NFT Gallery & Minting dApp.

## Supported Networks

The template comes preconfigured with support for several popular Ethereum-compatible networks:

- **Ethereum Mainnet** (Chain ID: 1)
- **Ethereum Sepolia Testnet** (Chain ID: 11155111)
- **Polygon Mainnet** (Chain ID: 137)
- **Polygon Mumbai Testnet** (Chain ID: 80001)
- **Base Mainnet** (Chain ID: 8453) 
- **Base Sepolia Testnet** (Chain ID: 84532)
- **Optimism Mainnet** (Chain ID: 10)
- **Arbitrum Mainnet** (Chain ID: 42161)

## Configuration Parameters

For each network, you need to configure these parameters:

### Essential Parameters

- **Contract Address:** The deployed address of your NFT smart contract on that specific network.
  - This is the most critical field as it tells the dApp where to find your NFTs.
  - Enter `UNUSED` or leave blank if you don't have a contract on a particular network.

- **RPC URL:** The endpoint used to connect to the blockchain network.
  - For better security, set private RPC URLs as environment variables (see below).
  - The wizard's RPC field is best used for public endpoints or as a fallback.

### Additional Parameters

- **Display Name:** How the network will appear in the UI dropdowns.
- **Chain ID:** The unique numeric identifier for the blockchain.
- **Currency Symbol:** The network's native currency (e.g., ETH, MATIC).
- **Block Explorer URL:** Link to a blockchain explorer for that network.
- **Owner Only UI:** When enabled, this network will only be visible to the contract owner.

## Secure RPC URL Configuration

For enhanced security, follow these practices for RPC URLs:

1. **Environment Variables:** Set your primary RPC URLs (especially those with API keys) as environment variables:
   ```
   VITE_ETHEREUM_RPC_URL=https://mainnet.infura.io/v3/YOUR_KEY
   VITE_SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_KEY
   ```

2. **Wizard Configuration:**
   - Use the wizard's RPC field for public/fallback URLs
   - The app will prioritize URLs from environment variables if they exist

3. **Why This Matters:**
   - Keeps your private API keys out of the `projectConfig.json` file
   - Prevents accidental exposure if you share your configuration
   - Allows different RPC endpoints in development and production

## Adding Custom Networks

You can add custom EVM-compatible networks if your preferred network isn't pre-configured:

1. In the Configuration Wizard, click "Add Custom Network"
2. Provide all required details:
   - Display Name
   - Chain ID
   - RPC URL
   - Currency Symbol
   - Contract Address
   - Block Explorer URL (optional)

## Configuring Network Visibility

Use the "Owner Only UI" setting to control which networks are visible in the UI:

- **Enabled:** The network will only be visible to the wallet address that owns the smart contract
- **Disabled:** The network will be visible to all users

This is useful for:
- Hiding testnet contracts from regular users
- Creating admin-only views for certain networks
- Preventing users from viewing incomplete or development networks

## Testing Your Network Configuration

After configuring your networks:

1. Launch the application
2. Use the network dropdown to switch between networks
3. Verify that your NFTs appear correctly on each configured network
4. Test connecting different wallets to ensure the contract interactions work

## Troubleshooting Network Issues

If you encounter issues with a network:

- Verify the Contract Address is correct
- Check that the RPC URL is functioning (try an alternative provider if needed)
- Ensure the Chain ID matches the network you're connecting to
- Confirm your wallet can connect to the specified network
- Verify that your contract on that network has minted NFTs to display

## Related Pages

- [Configuration Wizard](Configuration-Wizard)
- [Environment Variables](Environment-Variables)