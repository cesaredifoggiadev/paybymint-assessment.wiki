
# Project Documentation: PayByMint Assessment

## Overview
This repository contains the **PayByMint Assessment** project, designed to demonstrate a decentralized application (dApp) architecture. The project integrates smart contracts, a local blockchain environment, and a frontend application. Below is a technical breakdown of the current architecture and setup.

---

## Architecture

### 1. Smart Contracts
- **Framework**: The project uses **Hardhat** as the development environment for compiling, deploying, and testing smart contracts.
- **Deployment**: Smart contracts are deployed to a local blockchain network using Hardhat's built-in node.
- **Scripts**: Deployment scripts are located in the `scripts` directory.
  - `deploy.js`: Handles the deployment of the smart contracts to the local blockchain.

### 2. Frontend
- **Framework**: The frontend is built using **Next.js**, a React-based framework for server-side rendering and static site generation.
- **Integration**: The frontend interacts with the deployed smart contracts via the **ethers.js** library, which communicates with the blockchain network.
- **Environment Variables**: The frontend dynamically retrieves the blockchain URL using Gitpod's environment (`gp url`).

### 3. Local Blockchain
- **Hardhat Node**: A local Ethereum blockchain is spun up using Hardhat, used for testing and development.
- **Port Exposure**: The blockchain runs on port `8545`, which is exposed publicly for frontend interaction.

---

## Gitpod Configuration

The project is pre-configured to run in a Gitpod environment for a seamless development experience. Below is a breakdown of the `.gitpod.yml` configuration:

### Tasks

#### Task 1: Install Dependencies and Start Node
```bash
yarn
npx hardhat node
```

#### Task 2: Deploy Contracts and Start Frontend
```bash
export BLOCKCHAIN_URL=$(gp url 8545)
gp await-port 8545
npx hardhat run scripts/deploy.js --network localhost
npm run dev
```

### Ports
- **3000** – Frontend
- **8545** – Blockchain node  
Both ports are exposed publicly for external access.

---

## Current Features

### ✅ Smart Contract Deployment
- Automatically deploys contracts to the local blockchain during initialization.
- Uses Hardhat's scripting capabilities for deployment.

### ✅ Frontend Integration
- Connects to the blockchain using the dynamically generated Gitpod URL.
- Provides a UI to interact with deployed smart contracts.

### ✅ Gitpod Automation
- Fully automated setup for development:
  - Dependency installation
  - Blockchain initialization
  - Contract deployment
  - Frontend startup

---

## Future Improvements

- **Dockerization**  
  - Containerize the app for consistent deployment.  
  - Include both blockchain and frontend in a single Docker Compose setup.

- **AWS EC2 Deployment**  
  - Deploy to an EC2 instance for production testing.  
  - Add CI/CD pipelines for automated deployment.

- **Technical Wiki**  
  - Create detailed documentation on:
    - Smart contract design
    - Frontend-backend interaction
    - Deployment strategies

- **Testing**  
  - Add unit tests for smart contracts using Hardhat.  
  - Add end-to-end tests for the frontend using tools like Cypress.

---

## How to Run Locally

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Install Dependencies
```bash
yarn
```

### 3. Start Local Blockchain
```bash
npx hardhat node
```

### 4. Deploy Smart Contracts
```bash
npx hardhat run scripts/deploy.js --network localhost
```

### 5. Start the Frontend
```bash
npm run dev
```

### 6. Access the Application
- Frontend: [http://localhost:3000](http://localhost:3000)  
- Blockchain Node: [http://localhost:8545](http://localhost:8545)

---

## Repository Links
- **Project Board**: [GitHub Project](#)
- **Repository**: [GitHub Repository](#)

