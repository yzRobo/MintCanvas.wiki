# Environment Variables

This page explains all the environment variables (secrets) required for the full functionality of your NFT Gallery & Minting dApp. These secrets must be set up manually and cannot be configured through the wizard for security reasons.

## Where to Set Environment Variables

Depending on your deployment method, you'll set these variables in different locations:

- **Local Development:** In a `.env` file in the root directory of your project
- **GitHub Codespaces:** In your repository's Codespaces Secrets
- **Vercel (or other hosting):** In your hosting provider's Environment Variables section

## Required Environment Variables

### 1. Pinata (for IPFS Image/Metadata Uploads)

The application uses Pinata to upload NFT images and metadata to IPFS.

**Required Variable:**
- `PINATA_JWT`: Your Pinata JWT (JSON Web Token)

**How to Get a Pinata JWT:**
1. Sign up/Log in to [Pinata.cloud](https://pinata.cloud)
2. Navigate to "API Keys" in your Pinata account
3. Create a new API Key with permissions for:
   - `pinFileToIPFS`
   - `pinJSONToIPFS`
4. Choose JWT as the type and copy the generated JWT string

### 2. Vercel KV (for Large File Upload Support)

These variables are needed for the serverless functions that handle chunked (large) file uploads.

**Required Variables:**
- `KV_URL`
- `KV_REST_API_URL`
- `KV_REST_API_TOKEN`
- `KV_REST_API_READ_ONLY_TOKEN`
- `REDIS_URL`

**How to Get Vercel KV Variables:**
1. In your Vercel dashboard, create a KV store
2. The connection details will be available in the store's settings
3. See [Vercel KV Documentation](https://vercel.com/docs/storage/vercel-kv/quickstart) for detailed instructions

### 3. RPC URLs (Blockchain Connection Points)

For reliable and secure blockchain connections, you should set your primary RPC URLs as environment variables, especially those containing private API keys from services like Infura, Alchemy, etc.

**Variable Name Format:**
- `VITE_<NETWORK_KEY>_RPC_URL`

**Examples:**
- `VITE_ETHEREUM_RPC_URL=https://mainnet.infura.io/v3/YOUR_PRIVATE_KEY_HERE`
- `VITE_SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_PRIVATE_KEY_HERE`
- `VITE_POLYGON_RPC_URL=https://polygon-mainnet.g.alchemy.com/v2/YOUR_PRIVATE_KEY_HERE`

**How It Works:**
- The application will *always* use an RPC URL from your environment variables if it's set
- The RPC URL you enter in the wizard will only be used if the corresponding environment variable is NOT set
- This approach keeps your private API keys out of the `projectConfig.json` file

**Services to Get RPC URLs:**
- [Infura](https://infura.io/)
- [Alchemy](https://www.alchemy.com/)
- [QuickNode](https://www.quicknode.com/)
- [Ankr](https://www.ankr.com/)

## Setting Up Environment Variables

### Local Development

1. Create a file named `.env` in the root directory of your project (copy from `.env.template`)
2. Add your variables in this format:
   ```
   VARIABLE_NAME=variable_value
   ```
3. Save the file and restart your development server if it's running

### GitHub Codespaces

1. Go to your repository on GitHub
2. Navigate to Settings > Secrets and variables > Codespaces
3. Click "New repository secret"
4. Enter the name and value for each required secret
5. Rebuild your Codespace for the changes to take effect

### Vercel Deployment

1. Go to your Vercel project dashboard
2. Navigate to Settings > Environment Variables
3. Add each required variable with its name and value
4. Redeploy your project for the changes to take effect

## Troubleshooting

If you encounter issues:

- Verify the variables are set correctly without typos
- Ensure you've restarted your server or rebuilt your environment after setting variables
- Check that the API keys have the correct permissions
- For Vercel KV issues, verify your Vercel account has the appropriate plan

## Related Pages

- [Getting Started Guide](Getting-Started)
- [Deployment Guide](Deployment-Guide)