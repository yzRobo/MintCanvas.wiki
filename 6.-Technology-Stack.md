# Technology Stack

This page provides an overview of the technologies used in the NFT Gallery & Minting dApp Template. Understanding these technologies can help you customize and extend the template for your specific needs.

## Frontend

The frontend of the application is built with modern web technologies:

- **[React](https://reactjs.org/)**: A JavaScript library for building user interfaces
  - Uses functional components with hooks for state management
  - Component-based architecture for reusability

- **[Vite](https://vitejs.dev/)**: A build tool that provides:
  - Fast development server with hot module replacement
  - Optimized production builds
  - Easy configuration and plugin system

- **[React Router DOM](https://reactrouter.com/)**: Handles routing within the application
  - Client-side routing for single-page application experience
  - Support for dynamic routes and nested layouts

## Styling

- **[Tailwind CSS](https://tailwindcss.com/)**: A utility-first CSS framework
  - Provides low-level utility classes for building custom designs
  - Reduces the need for custom CSS
  - Consistent design system with responsive utilities

- **[shadcn/ui](https://ui.shadcn.com/)**: Built on Radix UI
  - Accessible, customizable UI components
  - Integrates seamlessly with Tailwind CSS
  - Provides common components like buttons, forms, modals, etc.

## Blockchain Integration

- **[Ethers.js v5](https://docs.ethers.io/v5/)**: Library for interacting with Ethereum and compatible blockchains
  - Wallet connection and authentication
  - Smart contract interaction
  - Transaction management
  - Event listening

- **Multi-chain support**: Configuration for various networks
  - Ethereum (mainnet and testnets)
  - Polygon
  - Base
  - Other EVM-compatible chains

## Backend Services

- **[Vercel Serverless Functions](https://vercel.com/docs/functions)**: Server-side code for secure operations
  - API endpoints for IPFS uploads
  - Authentication for protected routes
  - Environment variable management

- **[Vercel KV (Redis)](https://vercel.com/docs/storage/vercel-kv)**: For large file upload support
  - Chunked file upload processing
  - Temporary storage during multi-part uploads

- **[Vercel Blob](https://vercel.com/docs/storage/vercel-blob)**: For temporary storage during uploads

## IPFS Integration

- **[Pinata](https://pinata.cloud/)**: IPFS pinning service
  - Securely uploads and pins files to IPFS
  - Handles NFT image and metadata storage
  - Provides persistent IPFS links for NFT content

## Development Tools

- **[GitHub Codespaces](https://github.com/features/codespaces)**: Cloud-based development environment
  - One-click setup
  - Full VS Code experience in the browser
  - Pre-configured with all necessary dependencies

## Configuration System

- **Configuration Wizard**: Browser-based setup tool
  - Step-by-step guided setup
  - Project details configuration
  - Network settings management
  - Display preferences customization

- **File System Access API**: For modern browsers
  - Allows saving configuration directly to project folder
  - Fallback to manual download for unsupported browsers

## How These Technologies Work Together

1. **User Interface**: React components styled with Tailwind CSS and shadcn/ui provide the interface
2. **Blockchain Interaction**: Ethers.js connects to configured networks via RPC URLs
3. **Data Management**: React state and context manage application data
4. **Routing**: React Router handles navigation between different sections
5. **File Uploads**: Large files are handled by chunking via Vercel KV and Blob
6. **IPFS Storage**: Files are uploaded to IPFS via Pinata for permanent decentralized storage
7. **Configuration**: The wizard creates a JSON file that configures all aspects of the dApp

## Extending the Technology Stack

You can extend this template with additional technologies:

- Add state management like Redux or Zustand for more complex state needs
- Integrate additional blockchain tools like The Graph for indexed data
- Add authentication services for gated content
- Implement testing frameworks like Jest or Cypress
- Add analytics tracking for user interactions

## Related Pages

- [Getting Started Guide](Getting-Started) 
- [Contributing](Contributing)