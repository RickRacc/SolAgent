# SolAgent — Solana AI Agent PRD

## Overview

SolAgent is an AI-powered Solana assistant that lets users perform real blockchain actions through natural language.

A user can type commands like:

- "Create a token called HackTexas with 100k supply"
- "Send 0.1 SOL to this wallet"
- "What happened in my last transaction?"
- "Check my wallet balance"

The agent retrieves relevant Solana documentation before acting, then uses tools to execute real transactions on Solana devnet. This is not a generic chatbot — it is a crypto operations dashboard built for speed, clarity, and on-chain execution.

## Why This Project

Solana is fast, developer-friendly, and ideal for an AI agent that can create tokens, send transactions, and explain what happened in plain English.

This project fits the Solana track because it demonstrates:
- Real devnet transactions.
- Useful blockchain automation.
- Grounded answers from Solana documentation.
- A polished product experience, not just a backend demo.

## Core Experience

The UI should feel like a power tool for crypto users:
- Dark terminal-inspired dashboard.
- Live wallet state.
- Transaction history.
- Asset gallery for created tokens and NFTs.
- Chat is one part of the interface, not the whole app.

## MVP

The MVP should focus on the most reliable, demoable flows:

1. Check wallet balance.
2. Transfer SOL on devnet.
3. Create an SPL token.
4. Look up and explain a transaction.
5. Answer Solana questions using RAG-grounded documentation.

Build and test agent tools in this exact order. Each builds on the previous:
1. Balance Check (simplest RPC call, validates connection works)
2. Transfer SOL (first write transaction, proves signing works)
3. Create Token (complex multi-instruction transaction)
4. Transaction Lookup (read-only, parses on-chain data)
5. Knowledge Q&A (pure RAG, no tools needed)

Get the first three working perfectly before moving to anything else.

## Stretch Goals

- Transfer SPL tokens.
- Wallet activity summary.
- Mint an NFT.
- Visual asset gallery with token cards.
- Suggested action chips for fast demo interactions.

## Tech Stack

### Backend
- FastAPI.
- LangChain for orchestration.
- Google Gemini for tool calling.
- Sentence-transformers embeddings.
- FAISS vector store.
- solana-py and solders for transactions.

### Frontend
- React + Vite.
- Tailwind CSS.
- Custom components only.

### Infrastructure
- Solana devnet only.
- In-memory session state.
- No auth.
- No database.
- Local-first for hackathon speed.

## Project Structure

```
solagent/
├── backend/
│   ├── main.py              # FastAPI app, CORS, routes
│   ├── agent.py             # LangChain agent setup, tool definitions
│   ├── rag.py               # RAG pipeline: load, chunk, embed, retrieve
│   ├── solana_tools.py      # Individual Solana action implementations
│   ├── state.py             # In-memory session state
│   └── config.py            # API keys, RPC URL, model config
├── frontend/
│   ├── src/
│   │   ├── App.jsx          # Main layout
│   │   ├── components/
│   │   │   ├── Chat.jsx         # Chat area with message rendering
│   │   │   ├── MessageCard.jsx  # Individual message/response rendering
│   │   │   ├── WalletPanel.jsx  # Wallet balance display
│   │   │   ├── TxFeed.jsx       # Transaction history feed
│   │   │   ├── AssetGallery.jsx # Created tokens/NFTs grid
│   │   │   ├── ActionChips.jsx  # Suggested action buttons
│   │   │   └── Header.jsx       # Top bar with wallet info
│   │   ├── hooks/
│   │   │   └── useAgent.js      # API calls, state management
│   │   └── styles/
│   │       └── index.css        # Tailwind + custom styles
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── solana_docs/              # Pre-scraped documentation (markdown files)
├── requirements.txt
└── README.md
```

## Design System

### Visual Direction
- Dark theme only.
- Accent color: electric cyan or bright green.
- Monospace font for addresses, hashes, and balances.
- Clean sans-serif for UI labels and chat text.
- Subtle borders, minimal shadows.
- No emojis in the UI chrome.

### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Header: SolAgent logo/name | Wallet address | SOL balance  │
├───────────────────────────────────┬─────────────────────────┤
│                                   │                         │
│         CHAT AREA                 │   RIGHT PANEL           │
│                                   │                         │
│  Agent responses render as        │   Tab 1: Wallet         │
│  rich cards, not plain text.      │   - SOL balance         │
│  Transaction results show         │   - Token balances      │
│  inline with explorer links.      │   - Wallet address      │
│                                   │                         │
│                                   │   Tab 2: Transactions   │
│                                   │   - Live feed of all    │
│                                   │     executed txns       │
│                                   │   - Status, sig, link   │
│                                   │                         │
│                                   │   Tab 3: Assets         │
│                                   │   - Tokens created      │
│                                   │   - NFTs minted         │
│                                   │   - Visual grid cards   │
│                                   │                         │
├───────────────────────────────────┤                         │
│  Input bar with suggested         │                         │
│  action chips above it            │                         │
└───────────────────────────────────┴─────────────────────────┘
```

## Agent Capabilities

### 1. Check Wallet Balance
Input: wallet address, or default to the agent wallet.

Action:
- Fetch SOL balance.
- Fetch SPL token balances.

Output:
- SOL amount.
- Token list.
- Clean, readable balance card.

### 2. Transfer SOL
Input: destination address and amount.

Action:
- Build and send a devnet SOL transfer.

Output:
- Transaction signature.
- Explorer link.
- Confirmation status.

### 3. Create SPL Token
Input: token name, symbol, decimals, and initial supply.

Action:
- Create mint.
- Create associated token account.
- Mint initial supply.

Output:
- Mint address.
- Token account.
- Amount minted.
- Explorer link.

### 4. Transaction Lookup
Input: transaction signature.

Action:
- Fetch and parse transaction details.

Output:
- Human-readable explanation of what happened.
- Programs involved.
- Fees paid.
- Sender and recipient details when available.

### 5. Wallet Activity
Input: wallet address.

Action:
- Fetch recent signatures.
- Parse recent actions.

Output:
- Recent transaction summary.

### 6. Mint NFT
Input: name, description, optional image URL.

Action:
- Create a 1-of-1 mint.
- Attach metadata.

Output:
- Mint address.
- Metadata link.
- Explorer link.

## RAG Pipeline

SolAgent should retrieve relevant Solana documentation before generating an answer or deciding on a tool call.

### Corpus
- Solana core docs.
- SPL Token docs.
- Associated Token Account docs.
- Anchor docs.
- Solana Cookbook examples.
- Common error codes and troubleshooting.

### Flow
1. User sends a message.
2. Backend retrieves top relevant Solana docs.
3. System prompt is built from base instructions + retrieved context.
4. Gemini decides whether to answer directly or call a tool.
5. Tool executes.
6. Result is returned to the UI in a rich format.

## Response Rendering

Different response types should render differently:

- Transaction result: card with signature, status, timestamp, and explorer link.
- Balance check: structured balance panel.
- Token creation: asset card with token details.
- Error: red-tinted card with a helpful fix.
- Knowledge answer: clean text response, not a chat bubble.

## API Endpoints

### POST /chat
Input:
```json
{ "message": "create a token called HackTexas", "session_id": "optional" }
```

Behavior:
- Runs retrieval, tool selection, and execution.
- Streams the response back to the client.

### GET /wallet
Returns:
- Wallet address.
- SOL balance.
- Token holdings.

### GET /transactions
Returns:
- Session transaction history.

### GET /assets
Returns:
- Tokens and NFTs created in the current session.

## Session State

All state is in memory and resets on server restart.

```python
session_state = {
    "wallet": {
        "keypair": Keypair(),
        "address": "...",
    },
    "transactions": [],
    "created_assets": [],
    "chat_history": [],
}
```

## Error Handling

- Invalid address: show a clear validation message.
- Insufficient balance: explain the exact failure.
- RPC failure: retry once, then show a friendly error.
- LLM failure: ask the user to rephrase.
- Never expose raw stack traces in the UI.

## Build Order

### Phase 1 — Foundation (hours 1-2)
- FastAPI backend running.
- RAG pipeline indexing docs.
- Basic /chat endpoint returning RAG-grounded answers.
- Frontend shell with all panels using mock data.
- Test: "What is an SPL token?" returns a grounded answer.

### Phase 2 — Core Agent (hours 2-4)
- Balance check tool working against devnet.
- SOL transfer tool working against devnet.
- Token creation tool working against devnet.
- LangChain agent with Gemini tool calling wired up.
- Frontend rendering real responses as rich cards.
- Test: "Create a token called HackTexas" actually creates one on devnet.

### Phase 3 — Live Dashboard (hours 4-5)
- Wallet panel shows real balance, updates after actions.
- Transaction feed populates with real executed transactions.
- Asset gallery shows created tokens.
- Action chips working.

### Phase 4 — Polish & Stretch (hours 5-7)
- Token transfer tool.
- Transaction lookup tool.
- Wallet activity tool.
- NFT minting tool.
- Error handling for all edge cases.
- UI polish: loading states, animations, transitions.

### Phase 5 — Demo Prep (final hour)
- Fund devnet wallet with plenty of SOL.
- Practice the demo flow end to end.
- Fix any bugs found during practice.
- Have a backup demo script if something breaks live.

## Demo Script

1. Open the app and show the dashboard.
2. Ask for wallet balance.
3. Create a token called HackTexas.
4. Send some of the token to another address.
5. Ask what happened in the last transaction.
6. Ask a Solana technical question and show the RAG-grounded answer.

Total demo time: ~90 seconds. Every action is visible on one screen.

## Success Criteria

The project is successful if a user can:
- Talk to the agent in plain English.
- Execute at least one real devnet transaction.
- Create an SPL token.
- See live wallet and transaction updates.
- Get accurate Solana explanations from documentation.
