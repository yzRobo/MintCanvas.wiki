# Getting Started Guide

This guide explains how to set up your NFT Gallery & Minting dApp. There are two main ways to set up your development environment:

## GitHub Codespaces (Recommended)

This is the quickest way to get a fully working development environment without installing anything on your computer.

### Step 1: Launch Codespace

Click the "Open in GitHub Codespaces" badge at the top of the README. GitHub will prepare a development environment for you in the cloud.

### Step 2: Automatic Setup

The Codespace will automatically:
- Clone the repository
- Install all necessary dependencies (`npm install`)
- Start the development server (`npm run dev`)

### Step 3: Configure Secrets (Required)

Once the Codespace is running, you **MUST** add your essential API keys:

1. Go to your repository's page on GitHub
2. Navigate to `Settings` > `Secrets and variables` (in the left sidebar) > `Codespaces`
3. Click "New repository secret" for each required secret:
   - `PINATA_JWT` (for IPFS uploads)
   - `KV_URL`, `KV_REST_API_URL`, `KV_REST_API_TOKEN`, `KV_REST_API_READ_ONLY_TOKEN`, `REDIS_URL` (for large file uploads)
   - Any private RPC URLs with API keys (e.g., `VITE_ETHEREUM_RPC_URL`)
4. After adding secrets, **rebuild your Codespace** for the changes to take effect (Click the Codespaces icon in VS Code bottom-left > "Rebuild Container")

See the [Environment Variables](Environment-Variables) page for details on obtaining these values.

### Step 4: Access the Wizard

Open the application in the browser preview within Codespaces. The Setup Wizard will appear to guide you through the configuration.

### Step 5: Apply Configuration

The wizard will save your settings directly within the Codespace environment. The page will reload, and your dApp will be ready!

## Local Development (Your Computer)

### Prerequisites

Before you begin, ensure you have:
- [Node.js](https://nodejs.org/) (v18 or newer recommended)
- npm (comes with Node.js) or [Yarn](https://yarnpkg.com/) or [pnpm](https://pnpm.io/)
- [Git](https://git-scm.com/)

### Step 1: Get the Code

1. Click "Use this template" on GitHub to create your own repository from this template
2. Clone your new repository: 
   ```
   git clone https://github.com/<YOUR_USERNAME>/<YOUR_NEW_REPO_NAME>.git
   ```
3. Navigate into the project folder: 
   ```
   cd <YOUR_NEW_REPO_NAME>
   ```

### Step 2: Install Dependencies

```
npm install
```
(or `yarn install` / `pnpm install`)

### Step 3: Configure Secrets in `.env` File

1. Find the file named `.env.template` in the main project folder
2. Make a copy of this file and rename the copy to `.env`
3. Open your new `.env` file with a text editor
4. Fill in the required values for `PINATA_JWT`, `KV_URL`, etc.
5. If you have private RPC URLs with API keys, add them here as well

See the [Environment Variables](Environment-Variables) page for details on obtaining these values.

### Step 4: Run the Development Server

```
npm run dev
```

### Step 5: Configuration Wizard

Open your browser to `http://localhost:8080` (or the port shown in your terminal). The Setup Wizard will guide you.

### Step 6: Apply Configuration

- **If your browser supports it (Chrome, Edge, Brave):** The wizard may prompt you to "Save to Project Folder." Select the **root directory** of your local project. The config file will be saved to `public/projectConfig.json`, and the app will reload.
- **Otherwise:** The wizard will prompt you to "Download Config File." Download `projectConfig.json`, manually move it into the `public/` folder inside your project, and then **restart your development server** (`Ctrl+C` in the terminal, then `npm run dev`).

## Next Steps

Once your environment is set up, proceed to:
1. Complete the [Configuration Wizard](Configuration-Wizard)
2. Learn about [Network Configuration](Network-Configuration)
3. Follow the [Deployment Guide](Deployment-Guide) to make your dApp public