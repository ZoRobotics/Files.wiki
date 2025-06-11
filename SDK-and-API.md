# 💬 Inference API & SDK — Gateway to ZORO Intelligence

The ZoRo Inference API allows developers to interact with wallet-bound AI agents, query the ZoRobotics LLM, and retrieve contextual, memory-linked responses across Web3 applications. It exposes a ChatGPT-style interface with structured endpoints, permission logic, and token-based access control — all powered by the native ZoRo infrastructure.

**API access is currently in private testing.** Public endpoints will become available after protocol-level integration with agent memory and token-based authentication is finalized.

API Base URL (testnet preview):  
```
https://gateway.zoro.org/v1
```

Authorization:  
All requests must include a valid bearer token derived from a wallet signature or API key. ZORO tokens are consumed per request unless a subscription is active.

---

## 🔐 Authentication

```http
POST /auth
```

### Request Body

```json
{
  "wallet": "0xYourWalletAddress",
  "signature": "signed_message_hash"
}
```

### Response

```json
{
  "access_token": "zoro-api-token",
  "expires_in": 86400
}
```

Use this token as a Bearer in all subsequent requests.

---

## 🧠 Chat Completion

```http
POST /chat
```

### Request Body

```json
{
  "agent_id": "wallet_or_agent_identifier",
  "messages": [
    { "role": "user", "content": "How can I connect my wallet?" }
  ],
  "context": ["profile", "memory", "project"],
  "stream": false
}
```

### Response

```json
{
  "reply": "You can connect your wallet via Web3Modal on zoro.org or using a signature in the API.",
  "agent_state": {
    "memory_token_used": true,
    "context_score": 0.91
  }
}
```

---

## ⚙ Memory Retrieval

```http
POST /agent/memory
```

### Request Body

```json
{
  "agent_id": "0xYourWallet",
  "query": "latest inference session",
  "filters": {
    "type": "chat",
    "since": "2024-01-01"
  }
}
```

### Response

```json
{
  "matches": [
    {
      "id": "session_xyz",
      "content": "You last asked about zkSync integration...",
      "timestamp": "2024-03-19T18:23:10Z"
    }
  ]
}
```

---

## 🛰️ Run Inference (Custom Model)

```http
POST /inference
```

### Request Body

```json
{
  "model": "zoro-llm-v1",
  "prompt": "Summarize latest DAO proposal",
  "context": {
    "wallet": "0xYourWallet",
    "access_level": "premium"
  }
}
```

### Response

```json
{
  "result": "The latest DAO proposal requests validator rewards adjustment to 15%...",
  "tokens_used": 85,
  "zoro_cost": 0.0085
}
```

---

## 📡 Web3 Context Injection

```http
POST /context/web3
```

### Purpose

Inject on-chain events, roles, balances, or transaction state into the current agent context.

### Example

```json
{
  "wallet": "0xYourWallet",
  "chain": "zoro-mainnet",
  "events": ["nft_mint", "dao_vote"],
  "balance": "241.3 ZORO"
}
```

---

## 🪙 Billing & Token Usage

Each API call consumes **ZORO tokens** based on the type of request, memory depth, and compute weight.  
The default cost per unit is:  
```
1 API request = 0.0001 ZORO per token generated
```

For example:
- Short response (~50 tokens) ≈ 0.005 ZORO  
- Long memory-linked session (~300 tokens) ≈ 0.03 ZORO

### Subscription Option  
You can unlock persistent agent access, memory sync, and reduced costs via a flat subscription:

**20 ZORO / month** → includes base API access, session memory, and agent continuity.

→ [View Pricing Details](./Pricing)  
→ [See Token Logic](./ZORO-Token)

---

## 📦 SDK Access

SDKs are currently in closed alpha. Public release will follow stabilization of agent routing, memory layers, and role-based access control.

Planned SDKs:
- TypeScript (`@zoro-ai/sdk`)
- Python (`zoro_sdk`)
- Node.js

SDKs will provide:
- Wallet signature auth  
- Memory-enhanced prompts  
- Persistent session and agent interfaces

→ Continue to [AI Agent Creation](./AI-Agent-Creation)  
→ Learn how memory is stored via [AI-on-Chain](./AI-on-Chain)
