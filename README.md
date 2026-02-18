Blockchain-Based Carbon Footprint Tracking (BCFT)

A decentralized application (DApp) that tracks individual carbon emissions from daily transportation using Ethereum smart contracts.
The system ensures transparent, tamper-proof, and real-time CO₂ tracking on the blockchain.

🚀 Features

🔐 Wallet-based authentication (MetaMask)

📊 Daily, Weekly, Monthly & Yearly emission tracking

🚗 Personal & Commercial transport support

🧮 On-chain CO₂ calculation using smart contracts

⚡ Gas-optimized contract design

🔍 Immutable & publicly verifiable records

🧮 Emission Calculation
CO2 (grams) = (Distance in meters / 1000) × Emission Factor

Emission factors are predefined constants inside the smart contract.

🛠️ Tech Stack

Solidity (0.8.x)

Ethereum

Hardhat

HTML, CSS, JavaScript

Ethers.js

🏗️ Project Structure
contracts/        → Smart contracts  
scripts/          → Deployment scripts  
frontend/         → UI (HTML, CSS, JS)  
test/             → Contract testing  
⚙️ How It Works

User connects wallet

Selects transport type

Enters trip details (distance, fuel type)

Smart contract:

Validates inputs

Calculates CO₂

Stores trip data on-chain

User views emissions by time filter

🔒 Security & Optimization

Input validation using require()

Enum-based transport types

Solidity overflow protection (0.8.x)

View functions for gas-free queries

Event-based logging to reduce storage cost

🌍 Impact

Encourages personal carbon accountability

Supports transparent ESG reporting

Foundation for future carbon credit integration

📄 Based On

Research paper:
“Blockchain-Powered Individual Carbon Footprint Tracking: A Daily Transportation Perspective” 

Blockchain_Powered_Individual_C…

👨‍💻 Author

Amit Yadav B.Tech cse 
