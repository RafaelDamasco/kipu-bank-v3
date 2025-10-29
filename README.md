
# KipuBankV3 🏦

### Version: 3.0  
**Compiler:** Solidity ^0.8.24  
**Deployment Network:** Sepolia Testnet  
**Contract Deployed At:** `0x2746cA9dBEf13Ee6126AEF201903e534AfD0a88c`  
**Deploy Block:** 9512494  
**Transaction Hash:** `0xff2dc133ec405dfd078c7105506241866d6fcd8e5173f36efe80c71a46dd9d93`  

## 📖 Overview

**KipuBankV3** is the advanced evolution of the decentralized banking contract **KipuBankV2**, designed for the real-world DeFi. This contract accepts deposits in **ETH, USDC, and any ERC-20 token supported by Uniswap V4**, and automatically converts these assets to **USDC** using Uniswap's **Universal Router**. 

Its goal is to provide a secure and extensible vault, with oracle integration, access control, and automatic swaps.

## 🎯 Project Goals

- Accept **any token compatible with Uniswap V4**.
- Integrate **UniversalRouter** to perform on-chain swaps.
- Automatically convert to **USDC** upon deposit.
- Respect the bank capacity limit (Bank Cap) in USD.
- Preserve the deposit, withdrawal, and administrative role logic from KipuBankV2.
- Use **Chainlink** to obtain ETH/USD prices.

---

## 🧩 Key Features

| Category | Description |
|------------|-------------|
| 🧠 **UniversalRouter** | Performs automatic token → USDC swaps using Uniswap's router. |
| 💵 **Generalized Deposits** | Allows depositing ETH, USDC, or any ERC20 token supported by Uniswap. |
| 🏦 **Bank Cap** | The total value of stored USDC cannot exceed a predefined limit. |
| 🔒 **Security** | Reentrancy protection, strict validations, SafeERC20 usage. |
| 🪙 **Chainlink Oracles** | Integrates with Chainlink to query ETH/USD price in real-time. |
| 🎛 **Access Control** | RBAC with OpenZeppelin: `DEFAULT_ADMIN_ROLE` and `BANK_MANAGER_ROLE`. |

---

## 🚀 Contract Deployment

### Step 1: Run the deployment script

```bash
forge script script/DeployKipuBankV3.s.sol:DeployKipuBankV3 \
  --rpc-url $RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast
```

> Make sure you have funds on Sepolia and have correctly configured your environment variables.

---

### Step 2: Contract verification on Etherscan

```bash
forge verify-contract \
  --chain-id 11155111 \
  --num-of-optimizations 200 \
  --compiler-version v0.8.24+commit.e11b9ed9 \
  --watch \
  --constructor-args $(cast abi-encode "constructor(address,address,address,uint256,uint256)" \
      0xAF9f0FAd19a7Bc753c15DeFAf9c195de29e72118 \
      0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238 \
      0x694AA1769357215DE4FAC081bf1f309aDC325306 \
      1000000000000 \
      100000000000) \
  0x2746cA9dBEf13Ee6126AEF201903e534AfD0a88c \
  src/KipuBankV3.sol:KipuBankV3 \
  $ETHERSCAN_API_KEY
```

---

## 📦 Deployed Components

| Contract              | Address | Etherscan |
|-----------------------|-----------|----------|
| **KipuBankV3**        | `0x2746cA9dBEf13Ee6126AEF201903e534AfD0a88c` | [View on Etherscan](https://sepolia.etherscan.io/address/0x2746cA9dBEf13Ee6126AEF201903e534AfD0a88c) |
| **MockUniversalRouter** | `0xAF9f0FAd19a7Bc753c15DeFAf9c195de29e72118` | [View on Etherscan](https://sepolia.etherscan.io/address/0xAF9f0FAd19a7Bc753c15DeFAf9c195de29e72118) |

### 📊 Deployment Information

- **Network:** Sepolia Testnet (Chain ID: 11155111)
- **Block:** 9512494
- **Total Gas Used:** 1,646,665 gas
- **Total Cost:** 0.000001646679819985 ETH
- **Date:** 10/28/2025

---

## 🔍 Key Contract Functions

| Function | Description |
|--------|-------------|
| `depositETH()` | Allows depositing ETH. Automatically converts to USDC. |
| `depositArbitraryToken(address token, uint256 amount)` | Allows depositing any ERC-20 token. Converts to USDC using UniversalRouter. |
| `withdraw(uint256 amount)` | Allows withdrawing USDC if sufficient balance exists. |
| `getVaultBalance(address user)` | Returns the user's USDC balance. |
| `getLatestETHPrice()` | Returns the latest ETH/USD price from Chainlink. |

---

## 🧠 Design Decisions and Trade-offs

- **UniversalRouter** was integrated but a mock (`MockUniversalRouter`) was used to avoid complexities and errors from failed submodules during `forge install`.
- Although full integration of `Permit2`, `PoolKey`, `Currency`, and `Actions` from Uniswap was attempted, these were excluded due to dependency conflicts or structural errors. The structure remains prepared to integrate them later.
- Functional compliance was prioritized over deep integration with Uniswap V4 internals.

---

## ✅ Tests

Basic tests were implemented with **Forge**:

```bash
forge test -vv
```

They include:

- Validation of correct deployment.
- `DepositMade` event emitted when depositing ETH.
- Validation of `withdraw` logic.

---






