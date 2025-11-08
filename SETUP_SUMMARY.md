# Hedera Stablecoin Studio Setup Summary

**Date:** November 7, 2025  
**Network:** Hedera Testnet  
**Status:** ✅ Successfully Deployed

---

## 🎯 Project Overview

Successfully installed, configured, and deployed Hedera Stablecoin Studio web UI on testnet with a fully functional stablecoin named **"delta stablecore" (usdD)**.

### Deployed Stablecoin Details

- **Token Name:** delta stablecore
- **Symbol:** usdD
- **Token ID (Hedera format):** 0.0.7214748
- **EVM Address:** 0x00000000000000000000000000000000006e169c
- **Decimals:** 6
- **Type:** FUNGIBLE_COMMON
- **Network:** Hedera Testnet

### Account Information

- **Hedera Account:** 0.0.7145005
- **Initial Balance:** ~995 HBAR (testnet)
- **Remaining Balance:** ~986 HBAR (after deployment)
- **Deployment Cost:** ~9.3 HBAR

---

## 🛠️ Technical Setup

### Environment Configuration

- **Node.js Version:** v20.19.2
- **React Version:** 18
- **TypeScript Version:** 5.8.3
- **Build System:** Create React App + react-app-rewired v5.0.1
- **Server Port:** 3001 (avoided port 3000 conflict with VS Code)
- **Web UI URL:** http://localhost:3001

### Hedera Network Configuration

- **Mirror Node:** https://testnet.mirrornode.hedera.com/api/v1/
- **JSON-RPC Endpoint:** https://testnet.hashio.io/api
- **Factory Contract:** 0.0.6176922
- **Resolver Contract:** 0.0.6176887
- **Consensus Nodes:**
  - 0.0.3 (34.94.106.61:50211)
  - 0.0.4 (35.237.200.180:50211)
  - 0.0.5 (35.245.27.193:50211)

### Wallet Configuration

- **Primary Wallet:** HashPack (native Hedera wallet)
- **WalletConnect Project ID:** 7b118f40add6a9af88107e03921831ce
- **Secondary Wallet:** MetaMask (requires EVM address format)

---

## 📦 Installation Steps Completed

### 1. Repository Setup

```bash
cd ~
git clone https://github.com/hashgraph/stablecoin-studio.git
cd stablecoin-studio
```

### 2. Dependencies Installation

```bash
# Root dependencies (monorepo setup)
npm install

# SDK dependencies
cd sdk
npm install
cd ..

# Contracts dependencies
cd contracts
npm install
cd ..

# Web app dependencies
cd web
npm install
cd ..
```

### 3. Build SDK and Contracts

```bash
# Build SDK (TypeScript → JavaScript)
cd sdk
npx tsc
cd ..

# Build Contracts (Hardhat compilation)
cd contracts
npm run build
cd ..
```

### 4. Create Symlinks for Workspace Dependencies

Due to monorepo structure, manual symlinks were required:

```bash
# Link SDK to web app
ln -s ~/stablecoin-studio/sdk ~/stablecoin-studio/web/node_modules/@hashgraph/stablecoin-npm-sdk

# Link contracts to SDK
ln -s ~/stablecoin-studio/contracts ~/stablecoin-studio/sdk/node_modules/@hashgraph/stablecoin-npm-contracts
```

### 5. Install Missing Peer Dependency

```bash
cd sdk
npm install @reown/walletkit
cd ..
```

### 6. Environment Configuration

Created `.env` file in `~/stablecoin-studio/web/` with testnet configuration.

---

## ⚙️ Final .env Configuration

```bash
# Log level
REACT_APP_LOG_LEVEL=ERROR

# Factory contract (testnet)
REACT_APP_FACTORIES='[{"Environment":"testnet","STABLE_COIN_FACTORY_ADDRESS":"0.0.6176922"}]'

# Resolver contract (testnet)
REACT_APP_RESOLVERS='[{"Environment":"testnet","STABLE_COIN_RESOLVER_ADDRESS":"0.0.6176887"}]'

# Mirror node - CRITICAL: Must include /api/v1/ and trailing slash
REACT_APP_MIRROR_NODE='[{"Environment":"testnet","BASE_URL":"https://testnet.mirrornode.hedera.com/api/v1/", "API_KEY": "", "HEADER": ""}]'

# JSON-RPC endpoint
REACT_APP_RPC_NODE='[{"Environment":"testnet","BASE_URL":"https://testnet.hashio.io/api", "API_KEY": "", "HEADER": ""}]'

# Consensus nodes configuration
REACT_APP_CONSENSUS_NODES='[{"Environment":"testnet","CONSENSUS_NODES":[{"ID":"0.0.3","ADDRESS":"34.94.106.61:50211"},{"ID":"0.0.4","ADDRESS":"35.237.200.180:50211"},{"ID":"0.0.5","ADDRESS":"35.245.27.193:50211"}]}]'

# WalletConnect configuration
REACT_APP_PROJECT_ID='7b118f40add6a9af88107e03921831ce'
REACT_APP_DAPP_NAME='Hedera Stablecoin'
REACT_APP_DAPP_DESCRIPTION='StableCoin is a decentralized stablecoin platform built on Hedera Hashgraph.'
REACT_APP_DAPP_URL='https://wc.hgraph.app/'
REACT_APP_DAPP_ICONS='["https://portal.hedera.com/assets/hedera-logo-black-a0b1bd4f.svg","https://stablecoinstudio.com/static/media/hedera-hbar-logo.4fd73fb360de0fc15d378e0c3ebe6c80.svg"]'

# React configuration
GENERATE_SOURCEMAP=false
REACT_APP_SHOW_CONFIG=true
```

### 7. Start Application

```bash
cd ~/stablecoin-studio/web
PORT=3001 npm start
```

---

## 🚨 Problems, Errors & Solutions

### Problem 1: Module Not Found - SDK and Contracts

**Error:**

```
Module not found: Error: Can't resolve '@hashgraph/stablecoin-npm-sdk'
Module not found: Error: Can't resolve '@hashgraph/stablecoin-npm-contracts'
```

**Root Cause:**  
Monorepo packages (sdk, contracts) are not published to npm and workspace dependencies don't auto-link.

**Solution:**

1. Build packages from source:
   ```bash
   cd sdk && npx tsc && cd ..
   cd contracts && npm run build && cd ..
   ```
2. Create manual symlinks:
   ```bash
   ln -s ~/stablecoin-studio/sdk ~/stablecoin-studio/web/node_modules/@hashgraph/stablecoin-npm-sdk
   ln -s ~/stablecoin-studio/contracts ~/stablecoin-studio/sdk/node_modules/@hashgraph/stablecoin-npm-contracts
   ```

---

### Problem 2: Missing Peer Dependency

**Error:**

```
npm WARN @hashgraph/hedera-wallet-connect@1.3.8 requires a peer of @reown/walletkit@^1.0.3
```

**Solution:**

```bash
cd sdk
npm install @reown/walletkit
```

---

### Problem 3: Port 3000 Conflict

**Error:**

```
Something is already running on port 3000
```

**Root Cause:**  
VS Code or another service was using port 3000.

**Solution:**  
Use custom port:

```bash
PORT=3001 npm start
```

---

### Problem 4: "Not a Hedera Account in this network"

**Error:**  
Application displayed "Not a Hedera Account in this network" message.

**Root Cause:**  
No wallet connected to the application.

**Solution:**

1. Installed HashPack browser extension
2. Imported Hedera testnet account (0.0.7145005)
3. Connected HashPack wallet to application

---

### Problem 5: MetaMask Wallet Incompatibility

**Error:**  
MetaMask couldn't connect - showed "Provider is not connected" errors.

**Root Cause:**  
MetaMask doesn't natively support Hedera account format (0.0.xxxxx). Requires Hedera Snap or EVM address format.

**Solution:**  
Switched to **HashPack wallet** - the native Hedera wallet that fully supports Hedera account IDs.

---

### Problem 6: WalletConnect Connection Errors

**Error:**

```
WebSocket connection failed
Invalid project ID
```

**Root Cause:**  
Using placeholder WalletConnect Project ID instead of real one.

**Solution:**

1. Created project at https://cloud.walletconnect.com/
2. Obtained real Project ID: `7b118f40add6a9af88107e03921831ce`
3. Updated `.env` with real Project ID

---

### Problem 7: Mirror Node 404 Errors (CRITICAL)

**Error:**

```
GET https://testnet.mirrornode.hedera.com/contracts/0x000000000000000000000000000000000005e3aa 404
```

**Root Cause:**  
Multiple issues:

1. Missing `/api/v1/` path in mirror node URL
2. Missing trailing slash causing URL concatenation bug in SDK
3. SDK MirrorNodeAdapter.js line 244: `` `${this.mirrorNodeConfig.baseUrl}contracts/${contractEvmAddress}` ``
   - Without trailing slash: `https://testnet.mirrornode.hedera.comcontracts/0x...` ❌
   - With trailing slash: `https://testnet.mirrornode.hedera.com/api/v1/contracts/0x...` ✅

**Solution:**  
Updated mirror node URL in `.env` to include **both** `/api/v1/` **and** trailing slash:

```bash
REACT_APP_MIRROR_NODE='[{"Environment":"testnet","BASE_URL":"https://testnet.mirrornode.hedera.com/api/v1/", "API_KEY": "", "HEADER": ""}]'
```

---

### Problem 8: Browser Cache Issues

**Error:**  
After fixing `.env`, browser still showed "undefined" for factory/resolver addresses.

**Root Cause:**  
React environment variables are baked into the build at compile time. Browser was serving cached old build.

**Solution:**

1. Used incognito/private browsing mode
2. Alternative: Hard refresh (Ctrl+Shift+R) or clear browser cache
3. Rebuild application after `.env` changes

---

### Problem 9: Consensus Nodes Warning

**Error:**

```
Warning: CONSENSUS_NODES configuration may be incorrect
```

**Root Cause:**  
Extra quotes or formatting issues in JSON array values in `.env` file.

**Solution:**  
Ensured clean JSON formatting without extra quotes or line breaks:

```bash
REACT_APP_CONSENSUS_NODES='[{"Environment":"testnet","CONSENSUS_NODES":[{"ID":"0.0.3","ADDRESS":"34.94.106.61:50211"},...]}]'
```

---

## ✅ Validation & Testing

### Application Health Checks

- ✅ Server running on http://localhost:3001
- ✅ No console errors in browser
- ✅ Factory contract loaded: 0.0.6176922
- ✅ Resolver contract loaded: 0.0.6176887
- ✅ Consensus nodes configured correctly
- ✅ Mirror node API responding (200 OK)
- ✅ HashPack wallet connected successfully

### Stablecoin Deployment Test

- ✅ Created stablecoin "delta stablecore" (usdD)
- ✅ Token ID assigned: 0.0.7214748
- ✅ Transaction successful (~9.3 HBAR cost)
- ✅ Token details confirmed via mirror node API
- ✅ All operations available: Cash in, Burn, Rescue, Wipe, Freeze, etc.

### Token Details Verification

```bash
curl -s "https://testnet.mirrornode.hedera.com/api/v1/tokens/0.0.7214748"
```

Response confirmed:

- Token ID: 0.0.7214748
- Name: delta stablecore
- Symbol: usdD
- Decimals: 6
- Type: FUNGIBLE_COMMON

---

## 🔄 Hedera Token ID to EVM Address Conversion

For MetaMask import, converted Hedera token ID to EVM address format:

### Conversion Formula

```python
token_id = 7214748
evm_address = f"0x{token_id:040x}"
# Result: 0x00000000000000000000000000000000006e169c
```

### MetaMask Import Instructions

1. Open MetaMask
2. Switch to Hedera Testnet network
3. Click "Import tokens"
4. Enter details:
   - **Token Contract Address:** `0x00000000000000000000000000000000006e169c`
   - **Token Symbol:** `usdD`
   - **Token Decimals:** `6`

---

## 📁 Project Structure

```
~/stablecoin-studio/
├── sdk/                          # SDK package
│   ├── build/esm/               # Compiled TypeScript output
│   └── node_modules/
│       └── @hashgraph/
│           └── stablecoin-npm-contracts → ~/stablecoin-studio/contracts (symlink)
├── contracts/                    # Smart contracts package
│   └── artifacts/               # Hardhat compiled contracts
├── web/                         # React web application
│   ├── .env                     # Environment configuration (testnet)
│   └── node_modules/
│       └── @hashgraph/
│           └── stablecoin-npm-sdk → ~/stablecoin-studio/sdk (symlink)
├── cli/                         # CLI tools
└── backend/                     # Backend services (not used)
```

---

## 🎓 Key Lessons Learned

### 1. Monorepo Dependency Management

- Workspace packages don't auto-link unless published to npm
- Manual symlinks required for local development
- Must build dependencies before linking

### 2. Environment Variable Handling

- React bakes environment variables at build time
- Changes to `.env` require rebuild or hard refresh
- Use incognito mode to test clean builds

### 3. Mirror Node URL Configuration

- **CRITICAL:** Must include `/api/v1/` path
- **CRITICAL:** Must include trailing slash
- SDK concatenates URLs without validation
- Missing slash breaks contract queries

### 4. Wallet Compatibility

- HashPack: Native Hedera wallet, supports 0.0.xxxxx format
- MetaMask: Requires EVM address format (0x...) or Hedera Snap
- WalletConnect requires real Project ID for production use

### 5. Hedera Token Format Conversion

- Hedera uses account ID format: 0.0.xxxxx
- EVM uses hexadecimal: 0x...
- Conversion: Pad token ID to 40 hex characters with leading zeros
- Both formats reference the same token on-chain

---

### Problem 10: "Cannot read properties of undefined (reading 'toString')" During Cash In Operation

**Error:**

```
Cannot read properties of undefined (reading 'toString')
```

**Root Cause:**  
Browser was serving old cached build that didn't have the corrected mirror node URL configuration. The error occurred when attempting Cash In (mint) operation because the SDK couldn't properly fetch contract data.

**Solution:**

1. Clear build cache:
   ```bash
   cd ~/stablecoin-studio/web
   rm -rf build node_modules/.cache .env.local
   ```
2. Kill any running server processes:
   ```bash
   lsof -ti:3001 | xargs kill -9
   ```
3. Restart development server:
   ```bash
   PORT=3001 npm start
   ```
4. **CRITICAL:** Open application in NEW incognito/private browser window or clear browser cache completely
5. Reconnect HashPack wallet and retry Cash In operation

**Note:** This issue reinforces the importance of clearing browser cache after `.env` configuration changes, as React bakes environment variables at build time.

---

## 🚀 Available Operations

Your deployed stablecoin now supports:

- **Cash In:** Mint new tokens to specified account
- **Burn:** Destroy tokens from supply
- **Get Balance:** Check token balances
- **Rescue:** Recover tokens from contract
- **Wipe:** Remove tokens from specific account
- **Freeze:** Freeze/unfreeze accounts
- **Pause:** Pause/unpause token operations
- **Delete:** Delete token (owner only)
- **Transfer:** Send tokens between accounts
- **Grant/Revoke Roles:** Manage permissions (KYC, Supply, etc.)

### Initial Token Distribution

**Important:** When deploying a stablecoin with initial supply (e.g., 1000 tokens), the tokens are **NOT** automatically distributed to your account. The initial supply is held by the stablecoin contract itself. To receive tokens in your account, you must perform a **Cash In** operation after deployment.

---

## 📊 Transaction Costs (Testnet)

- **Stablecoin Deployment:** ~9.3 HBAR
- **Smart Contract Call:** ~0.5-2 HBAR (varies by operation)
- **Token Association:** ~0.05 HBAR
- **Token Transfer:** ~0.001 HBAR

---

## 🔗 Important URLs

- **Web UI:** http://localhost:3001
- **Hedera Testnet Portal:** https://portal.hedera.com/
- **Mirror Node API:** https://testnet.mirrornode.hedera.com/api/v1/
- **JSON-RPC Endpoint:** https://testnet.hashio.io/api
- **HashPack Wallet:** https://www.hashpack.app/
- **WalletConnect Cloud:** https://cloud.walletconnect.com/
- **Stablecoin Studio Docs:** https://docs.hedera.com/hedera/open-source-solutions/stablecoin-studio

---

## 📝 Next Steps

1. **Import Token to MetaMask** (Optional)

   - Use EVM address: `0x00000000000000000000000000000000006e169c`

2. **Test Stablecoin Operations**

   - Cash in (mint) tokens
   - Transfer between accounts
   - Burn tokens
   - Test freeze/unfreeze functionality

3. **Explore Advanced Features**

   - Multi-signature operations (requires backend setup)
   - Role-based access control
   - Custom fee schedules
   - Token pause/delete operations

4. **Production Deployment** (Future)
   - Switch to mainnet endpoints
   - Update factory/resolver contracts for mainnet
   - Obtain production HBAR for transactions
   - Set up secure key management

---

## ⚠️ Important Notes

- **This is a testnet deployment** - Use testnet HBAR only (no real value)
- **Keep your private keys secure** - Never share account private keys
- **Environment variables are public** - Build artifacts contain .env values
- **Browser cache issues** - Use incognito mode after .env changes
- **Transaction costs** - Each operation costs HBAR (network fees)
- **Wallet compatibility** - HashPack recommended for native Hedera support

---

## 🆘 Troubleshooting Quick Reference

| Issue                   | Solution                                               |
| ----------------------- | ------------------------------------------------------ |
| Module not found errors | Build SDK/contracts, create symlinks                   |
| Port 3000 in use        | Use `PORT=3001 npm start`                              |
| Wallet won't connect    | Use HashPack, ensure WalletConnect Project ID is valid |
| Mirror node 404 errors  | Verify URL includes `/api/v1/` and trailing slash      |
| "undefined" in UI       | Clear browser cache or use incognito mode              |
| Transaction fails       | Check HBAR balance, ensure wallet connected            |
| Console errors          | Check browser console, verify .env configuration       |

---

**Setup completed successfully!** 🎉

Your Hedera Stablecoin Studio is now fully operational on testnet with deployed stablecoin "delta stablecore" (usdD).
