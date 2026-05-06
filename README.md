# Alpaca Trading MCP Server

A LangChain-based AI trading assistant that connects Claude to the [Alpaca Markets API](https://alpaca.markets/), enabling natural language control of a paper trading account.

## Features

- Get real-time stock quotes and historical price data
- View account balances, positions, and order history
- Place and cancel market and limit orders
- Fetch recent financial news by ticker
- Claude-powered reasoning over all trading actions

## Tech Stack

- **LangChain** + **Claude Sonnet** for tool-augmented LLM reasoning
- **Alpaca Markets SDK** for brokerage API access
- **Python** with `dotenv` for configuration

## Setup

1. Clone the repo
```bash
   git clone https://github.com/YOUR_USERNAME/lang-chain-mcp.git
   cd alpaca-api-mcpserver
```

2. Create and activate a virtual environment
```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

3. Install dependencies
```bash
   pip install -r requirements.txt
```

4. Copy `.env.example` to `.env` and fill in your keys
```bash
   cp .env.example .env
```

5. Run
```bash
   python alpaca-api-mcpserver.py
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `API_KEY_ID` | Alpaca API key |
| `API_SECRET_KEY` | Alpaca secret key |
| `ANTHROPIC_API_KEY` | Anthropic API key |