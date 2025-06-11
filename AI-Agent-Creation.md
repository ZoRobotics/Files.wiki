# 🤖 AI Agent Creation — Deploy Stateful Intelligence with ZoRo

ZoRo enables the creation of persistent, composable AI agents through a standardized API interface backed by the native ZoRobotics LLM stack. These agents are not stateless chatbots — they operate as **wallet-bound, memory-rich digital entities**, capable of evolving over time, accessing user-specific data, syncing inference across sessions, and interacting with verified training inputs from decentralized sources.

Any developer, team, or product can create and run an AI Agent on top of the ZoRo infrastructure using authenticated API calls and paying in **ZORO tokens** for each invocation. Agents inherit structured memory from the chain, gain access to Web3 primitives, and benefit from real-time retrieval of on-chain and project-trained datasets — all within a zk-validated execution environment.

---

## ⚙ How Agent Creation Works

Agents are instantiated via the **ZoRo Inference API**, using:

- A unique wallet address (or contract-bound identity)
- A ZORO token balance (to activate agent access and pay for API usage)
- Optional memory initialization (context, vector embeddings, prior sessions)
- Defined access scope (private, public, permissioned to specific projects)

Each API call to the agent layer can include:

- A prompt, instruction, or session context  
- A task type (chat, retrieval, classification, etc.)  
- References to user meta-profile memory slots  
- Realtime biometric or behavioral input from Physical AI devices  
- Web3 transaction state or contract-linked metadata

Agents can be run as:
- Frontend assistants (via app, browser, CLI, Telegram)
- Embedded microservices (backend agents for dApps)
- Delegated actors (wallet-bound bots reacting to on-chain events)
- Multi-user copilots (trained on DAO/project-specific data)

---

## 🔑 Why It Matters

ZoRo Agents don’t operate in isolation. They:
- Inherit **encrypted memory** from every interaction  
- Operate across **wallet sessions** and devices  
- Query structured data from **ZK-verified** annotation pipelines  
- Access models **trained in the ZoRo ecosystem** on real-world project data  
- React to **Web3 events**, role permissions, DAO logic, and signature proofs

This enables the creation of highly contextual, permissioned, and evolving intelligence — far beyond what traditional APIs or isolated LLM instances allow.

---

## 🪙 Agent Access & Token Logic

Each agent invocation requires a payment in the native **ZORO token**, covering:

- Inference costs  
- Memory sync operations  
- Profile access lookups  
- API bandwidth and compute allocation

A **subscription tier (20 ZORO/month)** unlocks persistent access, while advanced usage tiers allow expanded memory limits, agent customization, and delegated inference execution.

→ Full breakdown in [ZORO Token Utility](./ZORO-Token)

---

## 🧬 What You Can Build

- Wallet-native assistants for DeFi, NFTs, governance, or trading  
- Data agents trained on your project’s own taskflows inside ZoRo  
- AI bots that auto-sync across multiple users and adapt based on on-chain behavior  
- Interfaces that blend Web3 logic, real-time signals, and dynamic AI reasoning

→ To integrate with inference tools and SDKs, continue to [SDK and API](./SDK-and-API)  
→ To understand the memory sync system, see [AI-on-Chain](./AI-on-Chain)
