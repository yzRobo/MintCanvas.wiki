# Deployment Guide

This guide explains how to deploy your NFT Gallery & Minting dApp to make it accessible on the internet. We recommend using Vercel for the simplest deployment process, but you can use any hosting provider that supports modern JavaScript applications.

## Deploying to Vercel (Recommended)

[Vercel](https://vercel.com) provides the easiest deployment process for this template, with excellent support for Vite projects and serverless functions.

### Prerequisites

Before deploying:
1. Ensure your project is configured correctly with the Configuration Wizard
2. Make sure your `projectConfig.json` file is in the `public/` folder
3. Have your GitHub repository ready with your latest code pushed
4. Have your environment variables (API keys, etc.) ready to add during deployment

### Deployment Steps

#### Option 1: One-Click Deployment

1. Click the "Deploy with Vercel" button at the top of the project README
2. Follow the Vercel prompts to connect your GitHub account
3. Select the repository containing your NFT Gallery project
4. Configure your project:
   - Vercel should automatically detect it as a Vite project
   - Framework preset: Vite
   - Root directory: Leave as the default (project root)
   - Build command: Leave as the default (`npm run build`)
   - Output directory: Leave as the default (`dist`)

#### Option 2: Manual Deployment

1. Log in to your [Vercel dashboard](https://vercel.com/dashboard)
2. Click "Add New..." > "Project"
3. Import your GitHub repository
4. Configure the project settings (same as in Option 1)
5. Click "Deploy"

### Setting Environment Variables in Vercel

After initiating deployment, you **MUST** set up your environment variables:

1. Go to your Vercel project settings
2. Navigate to "Environment Variables"
3. Add all required variables:
   - `PINATA_JWT`
   - `KV_URL`
   - `KV_REST_API_URL`
   - `KV_REST_API_TOKEN`
   - `KV_REST_API_READ_ONLY_TOKEN`
   - `REDIS_URL`
   - Any private RPC URLs with API keys (e.g., `VITE_ETHEREUM_RPC_URL`)
4. Set the "Environment" scope appropriately (production, preview, or development)
5. Click "Save"
6. Redeploy your application for the changes to take effect

### Setting Up Vercel KV

For large file uploads to work, you need to set up Vercel KV:

1. In your Vercel dashboard, go to "Storage"
2. Click "Create" and select "KV"
3. Follow the setup steps
4. Connect the KV database to your project
5. Copy the connection details to your environment variables

## Alternative Deployment Options

### Deploying to Netlify

Netlify is another excellent option for hosting this template:

1. Sign up for [Netlify](https://www.netlify.com/)
2. Click "Add new site" > "Import an existing project"
3. Connect to your GitHub repository
4. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Add your environment variables in the Netlify site settings
6. Deploy the site

### Deploying to GitHub Pages

For GitHub Pages deployment:

1. Modify your `vite.config.js` to include the base path:
   ```js
   export default defineConfig({
     base: '/your-repo-name/',
     // other config options...
   })
   ```
2. Add a GitHub workflow file for deployment (see [Vite GitHub Pages deployment](https://vitejs.dev/guide/static-deploy.html#github-pages))
3. Add your environment variables as GitHub Secrets
4. Push your changes to trigger deployment

### Self-Hosting

You can also deploy the built application to any web server:

1. Run `npm run build` to create the production build
2. Copy the contents of the `dist` folder to your web server
3. Configure your web server to handle client-side routing
4. Set up environment variables on your server

## Post-Deployment Steps

After deployment:

1. Test all the functionality of your dApp:
   - Connect wallet
   - Browse NFTs
   - Mint NFTs (if you're the authorized minter)
   - Upload metadata and images
2. Verify that your environment variables are working correctly
3. Check mobile responsiveness
4. Consider setting up a custom domain in your hosting provider's settings

## Troubleshooting Deployment Issues

If you encounter problems:

- Check that all environment variables are set correctly
- Verify your `projectConfig.json` is properly configured
- Look at the build logs for any errors
- Ensure your smart contract addresses are correct for each network
- Test RPC connections to each blockchain network

## Related Pages

- [Environment Variables](Environment-Variables)
- [Configuration Wizard](Configuration-Wizard)