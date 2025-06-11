# 💬 Inference API & SDK — Gateway to ZORO Intelligence

The ZoRo Inference API allows developers to interact with wallet-bound AI agents, query the ZoRobotics LLM, and retrieve contextual, memory-linked responses across Web3 applications. It exposes a ChatGPT-style interface with structured endpoints, permission logic, and token-based access control — all powered by the native ZoRo infrastructure.

> ⚠️ **API access is currently in private testing.** Public endpoints will become available after protocol-level integration with agent memory and token-based authentication is finalized.

---

## 🌐 API Access

**Base URL (Testnet Preview):**
```
https://gateway.zoro.org/v1
```

**Authentication:**  
All requests must include a bearer token derived from a wallet signature or API key. Token-based metering is enforced per call.

---

## 🔐 Authentication Flow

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

Use this token as a Bearer header in all subsequent requests.

---

## 🧠 Chat Completion Endpoint

```http
POST /chat
```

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

Returns:
- AI-generated reply  
- Context weight and memory trace metadata  
- Billed ZORO cost and token usage per call

---

## 🛰️ Run Inference (Standalone Model Call)

```http
POST /inference
```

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

Returns:
- Generated result  
- Tokens consumed  
- ZORO fee for execution

---

## ⚙ Memory Retrieval (Agent History)

```http
POST /agent/memory
```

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

Returns memory entries from agent profile (encrypted unless public).

---

## 📡 Web3 Context Injection

```http
POST /context/web3
```

Used to dynamically inject on-chain state into agent behavior.

```json
{
  "wallet": "0xYourWallet",
  "chain": "zoro-mainnet",
  "events": ["nft_mint", "dao_vote"],
  "balance": "241.3 ZORO"
}
```

---

## 🪙 Token Billing Model

All API calls are priced using the **ZORO token**, based on the amount of compute used (measured in generated tokens):

| Call Type          | Billing Formula                        |
|--------------------|-----------------------------------------|
| Chat Completion     | `0.0001 ZORO × tokens_generated`        |
| Memory Fetch        | Flat rate or context-weighted (TBD)     |
| Custom Inference    | Same as above (token-count basis)       |
| Context Injection   | No cost (metadata only)                 |

### Examples:

- 50-token response ≈ 0.005 ZORO  
- 300-token session ≈ 0.03 ZORO

---

## 💼 API Subscription Option

To reduce operational costs and unlock memory persistence:

**20 ZORO / month subscription** includes:
- Unlimited basic chat agent access  
- Persistent session memory and history  
- Reduced per-token billing rate  
- Access to advanced context modes

---

## 📦 SDK Support

SDKs are currently in closed alpha. Public packages will be available upon mainnet launch.

**Planned SDKs:**
- TypeScript (`@zoro-ai/sdk`)  
- Python (`zoro_sdk`)  
- Node.js (Native wrapper)

Features:
- Wallet signature auth  
- Agent session management  
- Memory fetch and context replay  
- Auto-billing and ZORO tracking

---

## 🔗 Related

→ [AI Agent Creation](./AI-Agent-Creation)  
→ [AI-on-Chain](./AI-on-Chain)  
→ [ZORO Token](./ZORO-Token)  
→ [Run a Node](./Run-a-Node)
