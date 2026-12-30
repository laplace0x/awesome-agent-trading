# Awesome Agent Trading [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated directory of AI trading agents, broker integrations, MCP servers, skills, and research tools for US equities and options, global crypto and DeFi, and prediction markets.

Explore tools for market research, strategy development, and order execution. Account and venue availability depend on the integration and jurisdiction.

Use the categories below to distinguish research, backtesting, paper trading, and live execution. Listings describe upstream capabilities, not verified trading performance. Official hosted services, open-source software, and source-available projects are labeled separately where reviewed.

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md). Machine-readable resources: [llms.txt](llms.txt) and [data/projects.json](data/projects.json).

Browse the searchable directory at [laplace0x.github.io/awesome-agent-trading](https://laplace0x.github.io/awesome-agent-trading/).

## Contents

- [Trading Agents](#trading-agents)
- [Jev Trading](#jev-trading)
- [Broker & Exchange Integrations](#broker--exchange-integrations)
- [MCP Servers & Agent Skills](#mcp-servers--agent-skills)
- [Prediction Markets](#prediction-markets)
- [Research & Backtesting](#research--backtesting)
- [Data, Wallets & Risk Infrastructure](#data-wallets--risk-infrastructure)
- [Machine-Readable Data](#machine-readable-data)
- [FAQ](#faq)
- [Research & Papers](#research--papers)
- [Tutorials & Guides](#tutorials--guides)
- [Communities](#communities)

<a id="agent-frameworks"></a>

## Trading Agents

Agent systems for market analysis, decisions, and execution. Check each project's supported mode and venue before choosing an integration.

| Project | Description | Language |
|---------|-------------|----------|
| [AI-Trader](https://github.com/HKUDS/AI-Trader) | Agent trading platform with experiments and paper-trading workflows | Python |
| [openFinclaw](https://github.com/misterGFCo/openFinclaw) | Self-hosted financial OpenClaw with CCXT (Hyperliquid, Binance, OKX, Bybit) | Python |
| [Nunchi agent-cli](https://github.com/Nunchi-trade/agent-cli) | Strategy orchestration, trading review, and an MCP server | Python |
| [Senpi Skills](https://github.com/Senpi-ai/senpi-skills) | Hyperliquid trading skills and Hyperfeed trader data | Python |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Personal trading agent with persistent memory, self-evolving skills, context compression | Python |
| [NoFx](https://github.com/NoFxAiOS/nofx) | LLM trading terminal with a Go runtime enforcing order risk limits | Go |
| [OpenAlice](https://github.com/TraderAlice/OpenAlice) | AI trading agent covering equities, crypto, commodities, forex, and macro from research to execution and position management | TypeScript |
| [CloddsBot](https://github.com/alsk1992/CloddsBot) | Self-hosted AI trading agent across Polymarket, Kalshi, Binance, Hyperliquid, Solana DEXs, and EVM chains | TypeScript |

### Emerging execution projects

| Project | Role and mode | Access / license |
|---------|---------------|------------------|
| [OpenTrade](https://github.com/OpenTradeOSS/OpenTrade) | macOS app connecting coding agents to Robinhood MCP; live orders with configurable approvals | Robinhood account; source-available, Elastic-2.0 |
| [FriesTrader](https://github.com/YizhiSong/FriesTrader) | Experimental two-phase trading template; dry-run by default, opt-in live execution | Robinhood account; MIT; performance not independently verified |
| [fly.ai](https://www.flyaiworld.com) | Hosted service: a simulated fruit-fly connectome (166,700 neurons) decides trades for per-NFT wallets on Robinhood Chain (stock tokens and crypto); live execution, every trade and refused trade logged publicly per wallet | Trader Fly NFT + holding 200k FLYAI; brain simulator MIT ([flybrain](https://github.com/alextitonis/fly.ai)), trading engine closed-source; performance not independently verified |

## Jev Trading

Trading systems that use [TypeSafe AI's Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) for fast typed decisions. This is a new and experimental ecosystem: inclusion documents an implementation, not profitable performance. Prefer dry-run, paper, or testnet modes before connecting credentials or capital.

| Project | Jev's role | Markets and mode |
|---------|------------|------------------|
| [jev-trader](https://github.com/jarrodwatts/jev-trader) | Chooses buy or sell from the Kuru order book on each Monad block; deterministic code manages quotes and position caps | MON-USDC; dry-run by default, optional live orders |
| [jev-trade](https://github.com/aowang-ai/jev-trade) | Chooses buy, sell, or hold for isolated Hyperliquid asset sleeves | Crypto perpetuals; dry-run by default, testnet/mainnet optional |
| [Jev Trades](https://github.com/zadescoxp/Jev-Trades) | Evaluates multi-timeframe indicators for portfolio decisions while application code enforces sizing and TP/SL rules | Crypto; paper by default, optional Bybit testnet/live execution |
| [AI Hedge Fund](https://github.com/virattt/ai-hedge-fund) | Optional Jev provider for structured judgments within multi-agent investment mandates | US equities; research and backtesting only |
| [QuantDinger](https://github.com/OpenByteInc/QuantDinger) | Optional pre-trade Jev decision gate before the platform's execution path | Crypto, equities, and FX; backtest and paper/live workflows |
| [Jev A-Share Trader](https://github.com/Eric-Zhou-0302/jev-A-share-trader) | Produces evidence-linked Buy/Hold/Sell assessments from technical and market context | China A-shares; research workspace, no broker execution |

## Broker & Exchange Integrations

### Official broker and exchange integrations

| Integration | Capabilities and modes | Access |
|-------------|------------------------|--------|
| [Alpaca MCP Server](https://github.com/alpacahq/alpaca-mcp-server) | Stocks, ETFs, crypto, and options tools; paper default, explicit live setting | Official, MIT; account/API credentials and data entitlements |
| [Alpaca CLI](https://github.com/alpacahq/cli) | Official CLI for trading, accounts, and market data; JSON output, paper default, order dry-run, explicit live opt-in | [Apache-2.0](https://github.com/alpacahq/cli/blob/main/LICENSE); Alpha Preview; account/authentication and data entitlements; no interactive confirmations |
| [Interactive Brokers MCP](https://brokerage.ibkr.com/en/trading/ai-integrations.php) | Hosted account, portfolio, risk, market-data, and trade-instruction tools with user review before submission | Official hosted service; eligible IBKR account and regional availability required |
| [QuantConnect MCP & Agents](https://www.quantconnect.com/docs/v2/ai-assistance/mcp-server) | Create and update projects, run backtests and optimizations, and deploy algorithms | Official service; remote MCP access and live deployment requirements vary by plan |
| [Robinhood Agentic Trading](https://robinhood.com/us/en/support/articles/agentic-trading-overview/) | Hosted MCP for portfolio research and orders in a dedicated Agentic account | Official hosted service; eligible account required; read access is broader than trading access |
| [OKX Agent Trade Kit](https://github.com/okx/agent-trade-kit) | Official local MCP + CLI + skills for market data, spot, derivatives, and bots; read-only, demo and live profiles | [MIT](https://github.com/okx/agent-trade-kit/blob/github-main/LICENSE); private tools require API credentials and venue eligibility; demo support varies by module |
| [Bybit Trading MCP](https://github.com/bybit-exchange/trading-mcp) | Official V5 MCP for market data, orders, positions, accounts, and WebSocket streams; optional testnet | [MIT](https://github.com/bybit-exchange/trading-mcp/blob/main/LICENSE); public market data is keyless; private tools require API credentials; testnet is opt-in |
| [Binance Official MCP](https://developers.binance.com/en/docs/agent-native/mcp-server/agentic) | Hosted MCP for market data, scoped account queries, and supported trades/transfers inside an Agentic sub-account; documented confirmation before writes | Official hosted service; eligible account, authorization and regional availability; user-funded sub-account; no external withdrawal scope |

### DEX & On-Chain Trading

Decentralized exchanges and on-chain trading infrastructure for agents.

| Project | Type | Chains | Agent Support |
|---------|------|--------|--------------|
| [Hyperliquid](https://hyperliquid.xyz) | Perpetuals DEX | L1 | Full API, wallet-based, no KYC |
| [Jupiter](https://jupiter.ag) | Aggregator + Perps | Solana | API + SDK |
| [GMX](https://gmx.io) | Perpetuals + Spot | Arbitrum, Avalanche | Contract-based |
| [dYdX](https://dydx.exchange) | Perpetuals | Cosmos (appchain) | Full API |
| [Drift](https://drift.trade) | Perpetuals + Spot | Solana | SDK |
| [Uniswap](https://uniswap.org) | Spot + Aggregator | Multi-chain | Smart contract |
| [1inch](https://1inch.io) | Aggregator | Multi-chain | API |
| [Avantis](https://avantisfi.com) | Leveraged Trading | Base | Up to 50x leverage |
| [Trnch](https://trnch.fun) | Hosted DEX aggregator + token risk checks | Robinhood Chain | [Remote MCP](https://trnch.fun/mcp) and bot API; live execution, no paper mode. Keyless: token checks, wallet scan, quotes, prefilled swap links. API key (wallet signature): building unsigned swaps, which the user's wallet signs and submits. MCP/API swap fee normally 0.25% (0.10% major pairs, 0.05% Stock Token against a major asset, 0.50% tokens under 24 h old or of unknown age); swaps on the website, prefilled links included, follow a [separate grid](https://trnch.fun/robinhood-chain/dex), 0.50% standard. Other keyed tools: Earn (Morpho) builds unsigned lend, borrow, repay, leverage and vault transactions for the user's wallet to sign; account writes are stored webhook subscriptions (create, delete), reporting a sent swap hash for account credit, and, for partners only, setting their default integrator fee. [Full tool list](https://trnch.fun/mcp). [Service terms](https://docs.trnch.fun/legal/terms); [MIT](https://github.com/trnchlabs/trnch-mcp/blob/main/LICENSE) covers the trnch-mcp repository only |

### CEX & Off-Chain Trading

Centralized exchanges with API access for automated trading.

| Exchange | API Type | Agent-Friendly Features |
|----------|----------|------------------------|
| [Binance](https://binance.com) | REST + WebSocket | Most liquid, extensive docs, testnet |
| [Bybit](https://bybit.com) | REST + WebSocket | Copy trading API, sub-accounts |
| [OKX](https://okx.com) | REST + WebSocket | Comprehensive API, DEX aggregator |
| [Coinbase](https://coinbase.com) | REST + WebSocket | AgentKit for agents, institutional |
| [Deribit](https://deribit.com) | REST + WebSocket | Options + futures, testnet |
| [FbatchEx](https://pilot.fbatchex.com/docs/) | HTTP + OpenAPI | Hosted BTC/USDT pilot with test money only and 500 ms batches. Trading requires email, an authenticator and a human-created key. [Code](https://github.com/rahulgurjar1983/fbx-exchange) has no license yet. |

<a id="mcp-servers-for-trading"></a>

## MCP Servers & Agent Skills

### MCP servers and agent CLIs

Model Context Protocol servers that provide trading capabilities to AI agents.

| Server | Description | Protocol |
|--------|-------------|----------|
| [Massive MCP](https://massive.com/docs/ai-tools/quickstart) | Official market-data research tools; hosted OAuth or self-hosted MCP; no order execution; account/data-plan entitlements apply; self-hosted server is experimental, [MIT](https://github.com/massive-com/mcp_massive/blob/master/LICENSE), data rights separate | MCP |
| [Alpha Vantage MCP](https://github.com/alphavantage/alpha_vantage_mcp) | Official market data, fundamentals and technical indicators for research; hosted or local MCP, no order execution; API key required, limited free access and premium/data entitlements; [MIT](https://github.com/alphavantage/alpha_vantage_mcp/blob/main/LICENSE), [data terms](https://www.alphavantage.co/terms_of_service/) separate | MCP |
| [FlashAlpha MCP](https://flashalpha.com/docs/mcp) | Official hosted options-analytics MCP for research: gamma, delta, vanna and charm exposure by strike, gamma flip, walls, max pain and volatility surfaces; hosted OAuth or API key, no order execution. Free plan: 5 requests a day, delayed, GEX for individual stocks only; ETF and index GEX needs Basic or higher; [historical replay](https://flashalpha.com/docs/historical.md) covers the last 12 months on Growth and the full archive on Alpha, and applies one end-of-day open-interest value to every intraday timestamp of a day. Hosted service with no open-source license; data rights separate ([plans](https://flashalpha.com/pricing)) | MCP |
| [Lava](https://github.com/dustinliang666-blip/lava-mcp) | Hosted, read-only MCP for news mention counts by stock and concept sector in the Chinese A-share market. No trading. [Access](https://lava.ai-dolphin.com/subscribe/docs) requires OAuth 2.1 or an API key. Pay per call after introductory credits. [MIT](https://github.com/dustinliang666-blip/lava-mcp/blob/main/LICENSE) covers repository code only and grants no rights to the hosted service or data. | MCP |
| [CCXT MCP](https://github.com/ccxt/ccxt/wiki/MCP) | Official multi-exchange market data and account tools; sandbox/demo and live orders explicitly enabled; [MIT](https://github.com/ccxt/ccxt/blob/master/LICENSE.txt); credentials and venue support vary | MCP |
| [Bitpont MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) | Hosted Bitpont swap, bridge-preparation and destination-delivery-check tools. Public discovery is keyless; transaction preparation and submission require explicit wallet authorization. A source transaction hash alone is not proof of destination delivery; use the [cross-chain status workflow](https://www.bitpont.com/help/ai-agents/cross-chain-bridge/). | MCP; [proprietary service](https://www.bitpont.com/terms/); quotes disclose applicable fees and network charges. |
| [hyperliquid-mcp](https://github.com/edkdev/hyperliquid-mcp) | Full Hyperliquid trading: orders, positions, market data, bracket orders, agent mode | MCP |
| [HYPERLIQUID-MCP-Server](https://github.com/6rz6/HYPERLIQUID-MCP-Server) | 8 trading tools for Hyperliquid: market data, account management, analytics | MCP |
| [perp-cli](https://github.com/hypurrquant/perp-cli) | Multi-DEX perps CLI + MCP (Hyperliquid, Pacifica, Lighter), market data and execution tools | MCP |
| [CoinGecko MCP](https://docs.coingecko.com/docs/mcp-server) | Official CoinGecko MCP server for price & market data | MCP |
| [CoinGeckoMCP](https://github.com/BlindVibeDev/CoinGeckoMCP) | Node.js CoinGecko MCP with free + Pro API support | MCP |
| [mcp-coingecko-server](https://github.com/crazyrabbitLTC/mcp-coingecko-server) | CoinGecko Pro API MCP with OpenAI function calling compatibility | MCP |
| [Binance MCP](https://github.com/nicepkg/binance-mcp) | Community Binance API adapter; separate from [Binance official hosted MCP](https://developers.binance.com/en/docs/agent-native/mcp-server/agentic) | MCP |
| [financekit-mcp](https://github.com/vdalhambra/financekit-mcp) | 17 tools for financial market intelligence: quotes, technicals, analysis | MCP |
| [polymarket-mcp-server](https://github.com/caiovicentino/polymarket-mcp-server) | Polymarket MCP server with trading, market discovery, monitoring, and safety tools | MCP |
| [fintool](https://github.com/second-state/fintool) | Rust CLI tools for agentic trading across Hyperliquid, Binance, Coinbase, OKX, Polymarket, and market intelligence | CLI / MCP |
| [TradeMemory Protocol](https://github.com/mnemox-ai/tradememory-protocol) | Decision audit trail and persistent memory for AI trading agents with outcome-weighted recall and MCP tools | MCP |
| [Simmer SDK](https://github.com/SpartanLabsXyz/simmer-sdk) | Prediction market harness for AI agents with skills, MCP server, and Python SDK | MCP / SDK |
| [Injective MCP Server](https://github.com/InjectiveLabs/mcp-server) | Official Injective server for market and account data, spot and perpetuals trading, transfers, bridging, and EVM calls | MCP |
| [deBridge Agent Skills](https://github.com/debridge-finance/debridge-skills) | Official cross-chain bridge, swap, transfer, preflight, execution, and monitoring tools | Skills / MCP |
| [Financial Evidence](https://github.com/beepboop2025/financial-evidence-skills) | Author-maintained, read-only funding, bank and indicative BTC liquidity research; [persistent sessions and source-status streaming](https://beepboop2025.github.io/financial-evidence-skills/agents/low-latency.md); free anonymous public reads; [MIT](https://github.com/beepboop2025/financial-evidence-skills/blob/main/LICENSE) software, underlying data rights vary; no live quotes or execution | MCP / SDK |
| [Sidechair MCP](https://sidechair.trading/mcp) | Official hosted, read-only research server: price bars, watchlists, lessons and backtested strategies; no order execution; account key required; free allows 100 calls a day with 15-minute delayed bars, paid plan adds live prices and options levels; closed source, [setup files](https://github.com/xozxro/sidechair-mcp) | MCP |
| [Unhidea Research MCP](https://unhidea.com/en/mcp) | Official hosted, strictly read-only Streamable HTTP MCP v2.0 server (`https://mcp.unhidea.com/mcp`) with 11 tools and 8 prompts for institutional equity research commentary, cross-bank briefings, U.S. Congress trades, and SPX options stress; no order execution; authenticated MCP required (`OAuth 2.0` `research:read` or Bearer key, separate from public web reading): free account allows 15 calls/month, paid Pro/Max plans allow 500/3,000 calls/month; proprietary hosted service, [MIT setup repo](https://github.com/lijiumixin/unhidea-research-mcp) | MCP |
| [AI K-Stock Data](https://github.com/na77tech-creator/aikstockdata) | Author-maintained, free keyless hosted remote MCP ([MCP docs](https://aikstockdata.com/en/mcp)) for Korean equities research: next-business-day (T+1) settled KOSPI/KOSDAQ/KONEX closes (no intraday/live quotes or ETFs), minute-stamped DART filings, and periodic earnings; [MIT](https://github.com/na77tech-creator/aikstockdata/blob/master/LICENSE) software, hosted data is [non-commercial with attribution](https://aikstockdata.com/licenses/aiksd-public-1.1.txt) (KOGL Type 4 on prices; no commercial redistribution); no order execution | MCP |
| [MarsEdge MCP](https://github.com/akgod/marsedge-mcp) | Author-maintained, free keyless hosted Streamable HTTP MCP (`https://marsedge.vip/mcp`) and OpenAPI 3.0.3 research server (`https://marsedge.vip/openapi.json`) for 1-second perpetual futures top-of-book spreads, 8h-normalized bilateral funding-carry APR, `<=45m` `FUNDING_TRAP` detection, and 4-leg after-fee PnL dry-run simulation across 15 CEX and Perp DEX venues (crypto, tokenized US equities, Polymarket Perps, Kalshi Perps); hosted server is strictly read-only with no order execution; [MIT](https://github.com/akgod/marsedge-mcp/blob/main/LICENSE) open-source server, optional local stdio mode inspects a user's self-hosted bot via two-phase preview confirmation | MCP / Skills |

<a id="openclaw-trading-skills"></a>

### Agent Skills

Skills for compatible agent clients. OpenClaw-specific entries remain labeled by their upstream integration; compatibility is not assumed across all clients.

| Skill | Author | Description |
|-------|--------|-------------|
| [Alpaca Skills](https://github.com/alpacahq/alpaca-skills) | Alpaca | Official backtesting, paper trading, and Broker API workflows; Apache-2.0 |
| [Bankr](https://github.com/BankrBot/skills/tree/main/bankr) | BankrBot | Full crypto trading suite: spot, DeFi, leverage (50x via Avantis), Polymarket, NFTs across 5 chains |
| [Polyclaw](https://github.com/BankrBot/skills/tree/main/polyclaw) | Chainstack | Polymarket prediction market trading with strategy backtesting |
| [Signals](https://github.com/BankrBot/skills/tree/main/signals) | Axiom | Transaction-verified trading signals on Base with TX hash proof |
| [Trails](https://github.com/BankrBot/skills/tree/main/trails) | Polygon | Cross-chain swap, bridge, and DeFi orchestration via Sequence |
| [Quicknode](https://github.com/BankrBot/skills/tree/main/quicknode) | Quicknode | Blockchain RPC, token balances, gas estimation, tx status across chains |
| [Alchemy](https://github.com/BankrBot/skills/tree/main/alchemy) | Alchemy | EVM JSON-RPC, token balances, NFTs, portfolio data, tx simulation |
| [Hydrex](https://github.com/BankrBot/skills/tree/main/hydrex) | Hydrex | Liquidity pools on Base with auto-managed vaults |
| [Hyperclaw](https://github.com/openclaw/skills/tree/main/hyperclaw) | OpenClaw | Hyperliquid data: funding rates, OI, order book, candles, market scan |
| [Binance](https://github.com/openclaw/skills/tree/main/binance) | OpenClaw | Binance spot & futures trading with safety checks |
| [Public](https://public.com/api/docs/templates/openclaw-agent-skill) | Public.com | Stocks, ETFs, options, crypto — commission-free |
| [CryptoSkill](https://cryptoskill.org) | CryptoSkill | Unified skill hub: Binance, OKX, Bybit, Uniswap, Jupiter, Hyperliquid |
| [Quant Trader](https://clawhub.ai/zhenstaff/quant-trader) | zhenstaff | Quantitative trading with backtest via CCXT/Binance |
| [Auto Trading Strategy](https://clawhub.ai/863king/auto-trading-strategy) | 863king | Automated trading strategy collection |
| [Trader](https://clawhub.ai/ivangdavila/trader) | ivangdavila | Market analysis, risk management, disciplined strategy execution |
| [Polymarket Paper Trader](https://clawhub.ai/robotlearning123/polymarket-paper-trader) | robotlearning123 | Paper trading on Polymarket with portfolio tracking |
| [Hyperliquid Trading](https://clawhub.ai/laplace0x/hyperliquid-trading) | Agent Laplace | Secure Hyperliquid perps trading via gateway API with risk enforcement |
| [Smart Trading](https://openclawai.me/trading) | OpenClaw AI | Sub-second Hyperliquid execution with hardcoded risk guardrails |
| [Whale Wallet Analysis](https://agentskills.so/skills/sanctifiedops-solana-skills-whale-wallet-analysis) | sanctifiedops | Solana whale wallet tracking with cluster detection |
| [Superior Trade Skills](https://github.com/Superior-Trade/superior-skills) | Superior Trade | Open agent skills and tool schemas for building, backtesting, and deploying Hyperliquid strategies |
| [Siebly Crypto Exchange API](https://siebly.io/.well-known/agent-skills/siebly-crypto-exchange-api/SKILL.md) | Siebly | Community skill (docs and code patterns) for Node.js and TypeScript REST and WebSocket integrations using Siebly SDKs: Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX; SDKs MIT, license declared in each package |
| [MarsEdge Perpetual Arbitrage](https://github.com/akgod/marsedge-mcp/blob/main/skills/marsedge-perp-arbitrage/SKILL.md) | MarsEdge | Read-only 5-gate cross-exchange perpetual spread, 8h funding-carry, and `FUNDING_TRAP` validation across 15 CEX/Perp DEX venues (crypto, 24/7 tokenized US stocks, Polymarket/Kalshi Perps); [MIT](https://github.com/akgod/marsedge-mcp/blob/main/LICENSE) |

## Prediction Markets

Prediction market platforms accessible to AI agents.

| Platform | Chains | API | Notes |
|----------|--------|-----|-------|
| [Polymarket](https://polymarket.com) | Polygon | CLOB API | Largest prediction market, Polyclaw skill available |
| [Azuro](https://azuro.org) | Multi-chain | Smart contract | Decentralized prediction market protocol |
| [Kalshi](https://kalshi.com) | Off-chain | API | Regulated US prediction market |
| [TurbineFi](https://turbinefi.com) | Off-chain | Web app | Build, backtest, and deploy automated strategies for Kalshi and Polymarket |
| [Kalshi Trading Bot CLI](https://github.com/OctagonAI/kalshi-trading-bot-cli) | Off-chain | API + CLI | AI-native Kalshi trading CLI with probability estimates, order book edge, Kelly sizing, and risk gates |
| [PolyBot](https://github.com/cryptuon/polybot) | Multi-venue | API + MCP | Self-hosted Polymarket, Kalshi, Opinion, and Binance agent; paper/shadow default with approval-gated live trading |

### Official CLI

[Polymarket CLI](https://github.com/Polymarket/polymarket-cli) provides market discovery, JSON output, order and position management, and on-chain operations. Experimental; live trading requires wallet credentials and venue eligibility. MIT is declared in [Cargo.toml](https://github.com/Polymarket/polymarket-cli/blob/main/Cargo.toml); a standalone root license file was not found during review.

## Research & Backtesting

Research and simulation are distinct from broker execution. Traditional ML/RL and strategy engines below are supporting infrastructure, not necessarily LLM agents.

| Project | Description | Language |
|---------|-------------|----------|
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | Multi-agent financial research with parallel analysts, point-in-time backtests, automated CLI, and HTML reports; [Apache-2.0](https://github.com/TauricResearch/TradingAgents/blob/main/LICENSE); model/data access required | Python |
| [Hummingbot](https://github.com/hummingbot/hummingbot) | Open-source crypto market making and trading bot framework | Python |
| [Freqtrade](https://github.com/freqtrade/freqtrade) | Open-source crypto trading bot with strategy optimization | Python |
| [Jesse](https://github.com/jesse-ai/jesse) | Advanced crypto trading framework with AI strategy support | Python |
| [TradingAgents-Crypto](https://github.com/auronsun/TradingAgents-crypto) | Crypto-focused fork of TradingAgents with CoinGecko integration | Python |
| [AI-CryptoTrader](https://github.com/N00Bception/AI-CryptoTrader) | Ensemble ML methods for crypto trading decisions | Python |
| [Intelligent Trading Bot](https://github.com/asavinov/intelligent-trading-bot) | ML-based automated trading with feature engineering | Python |
| [FinRL-X](https://github.com/AI4Finance-Foundation/FinRL-Trading) | AI-native quantitative research and trading infrastructure from the FinRL team | Python |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | Automated research and development framework with a Qlib-based quantitative research workflow | Python |
| [OpenTrader](https://github.com/Open-Trader/opentrader) | Open-source crypto trading bot with DCA & GRID strategies, UI | TypeScript |
| [moss-trade-bot-skills](https://github.com/moss-site/moss-trade-bot-skills) | Natural-language strategy generation and local Hyperliquid perps backtesting skills | Python |
| [SmartMoney-Cub](https://github.com/myc0576/SmartMoney-Cub) | A local-first, agent-agnostic trading journal and review harness providing read-only deterministic replay, evidence packs, and explicit human review gates for offline benchmarking without broker connectivity. | Python |

| Project | Modes / role | License / access |
|---------|--------------|------------------|
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | Multi-agent equity research, valuation and report generation; V0 educational package, V1 web app and V2 desktop research workflows; no broker execution claimed here | [Apache-2.0](https://github.com/AI4Finance-Foundation/FinRobot/blob/master/LICENSE); model and data-provider credentials/costs vary; V3 remains in development |
| [Nautilus Agents](https://github.com/nautechsystems/nautilus_agents) | Early-alpha SDK for scoped observations, typed policy proposals and local evidence; currently only ReducePosition proposals; agent has no engine or venue authority | [LGPL-3.0-only](https://github.com/nautechsystems/nautilus_agents/blob/master/LICENSE); no bundled transport; local checks are advisory, not execution authorization |
| [OpenBB Agent Rita](https://github.com/OpenBB-finance/agent-rita) | Official dashboard-data research copilot with SQL, cited answers, and optional companion MCP; no documented broker execution | [MIT](https://github.com/OpenBB-finance/agent-rita/blob/main/LICENSE); OpenBB Workspace account and LLM provider/local Ollama; data and optional services vary |
| [Dexter](https://github.com/virattt/dexter) | Financial research, tool use, and evaluation; no trading execution | MIT declared in README; no standalone root license found; data/model services may cost extra |
| [Lumibot](https://github.com/Lumiwealth/lumibot) | Backtesting, paper trading, and live broker execution; Python runtime | GPL-3.0; broker and data-provider requirements vary |
| [AgenticTrading](https://github.com/Open-Finance-Lab/AgenticTrading) | Experimental LLM-agent lab with backtests, paper workflows, traces, and optional guarded broker execution | Source-available, OpenMDW-1.0; experimental |

## Data, Wallets & Risk Infrastructure

### Wallet and action toolkits

[Coinbase AgentKit](https://github.com/coinbase/agentkit) provides wallets and on-chain actions for agents (Apache-2.0). It supplies execution tools rather than a trading strategy.

[Binance Agentic Wallet](https://developers.binance.com/en/docs/products/agentic-wallet/welcome) is an official MPC-based agent wallet with scoped permissions, daily limits, high-risk confirmations, and auditable activity. It supports swaps, limit orders, transfers, and prediction-market actions through Binance Agent Skills.

### General agent runtimes

[OpenClaw](https://github.com/openclaw/openclaw) and [ElizaOS](https://github.com/elizaOS/eliza) can host agent workflows; trading capabilities depend on installed integrations.

### Data & Market Intelligence

Data sources and APIs for market analysis by agents.

| Source | Data Type | Free Tier | API |
|--------|-----------|-----------|-----|
| [CoinGecko](https://coingecko.com/api) | Prices, market cap, volume | Yes (30 calls/min) | REST |
| [CoinGlass](https://coinglass.com) | Funding rates, OI, liquidations | Limited | REST |
| [Hyperliquid API](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api) | Perps data, order book, funding, OI, user state | Yes (free) | REST + WebSocket |
| [Hydromancer](https://hydromancer.xyz) | Hyperliquid fills, positions for many wallets, liquidations, L2/L4 order books, historical archive | No (paid plans from $300/mo; Reservoir historical archive is free) | REST + WebSocket |
| [DeFiLlama](https://defillama.com) | TVL, protocol revenue, yields | Yes (free) | REST |
| [Glassnode](https://glassnode.com) | On-chain metrics (MVRV, SOPR) | Limited free | REST |
| [Dune Analytics](https://dune.com) | Custom on-chain queries | Yes | SQL API |
| [Arkham Intelligence](https://arkham.io) | Wallet tracking, entity labeling | Limited | REST |
| [Alternative.me](https://alternative.me) | Fear & Greed Index | Yes | REST |
| [The Graph](https://thegraph.com) | Indexed blockchain data | Yes | GraphQL |
| [AgentServices](https://agentservices.to) | 54 services: prices, DeFi, onchain, analytics, dispute resolution | Yes (x402 micropayments) | REST + MCP |
| [Congress Trading Pipeline](https://github.com/seralifatih/congress-trading-pipeline) | US House & Senate STOCK Act trade disclosures (PTRs) | Yes (Apify free credit) | REST |
| [Equibles](https://equibles.com) | US equity research covering SEC filings, XBRL financials, earnings call transcripts, insider and congressional trades, 13F holdings, short interest and prices. [MCP](https://equibles.com/docs/mcp) tools can update portfolios and watchlists and send feedback. No order execution. Proprietary hosted service ([terms](https://equibles.com/legal/terms)), separate from the AGPL-3.0 core. Requires an account with OAuth or an API key. | Yes (100 requests/day across [REST](https://equibles.com/docs/api) and MCP). Free REST and MCP provide end-of-day US stock prices 4 hours after close. Free website quotes are delayed 15 minutes. Plus and Pro include option chains. Pro adds live US stock and option quotes. [Current pricing](https://equibles.com/pricing) | MCP + REST |
| [Sato Hub](https://satohub.ai) | Onchain-agent tool index (380+) with openness/activity scores, x402 and agent-economy metrics | Yes (free, CC-BY) | REST + MCP |
| [XRPL.to](https://xrpl.to/docs) | Hosted XRP Ledger market data (tokens, prices, OHLC, order books, AMM pools, trades, holders, accounts, DEX quotes, scam checks). Public REST/WebSocket reads; REST also includes pre-signed transaction relay (`POST /v1/submit`, client-signed `tx_blob` only, no server-side signing) and dry-run preview (`POST /v1/submit/preview`). Authenticated [MCP](https://xrpl.to/mcp) does not sign or submit transactions; its only writes are user notes scoped to the API key. All tiers require a visible clickable `Data by xrpl.to` link on the same screen as the data; storing/re-serving data via your own API, dataset, or public dashboard requires written permission. | Yes for REST/WebSocket — no key: 30 req/min (2/s burst), 333/day per IP; free API key: 1M credits/mo, 33K/day per IP, 10 req/s (20 burst, 600/min), `/dex/quote` 3/min, `/submit` 1/s (scam checks rate-exempt). Paid plans from $49/mo (Developer 10M credits/mo, 400K/day, 50 req/s; Business $499/mo; Professional $999/mo); invite-only free Partner tier (200M credits/mo, 8M/day, 100 req/s). [MCP](https://xrpl.to/mcp) listing is keyless; tool calls require an API key with a credit pack (from $5, ~$0.0005/call) or paid plan (separate approval for Partner). | REST + WebSocket + MCP |

### Agent Identity & Trust

On-chain identity and reputation systems for trading agents.

| Protocol | Purpose | Chains |
|----------|---------|--------|
| [ERC-8004](https://8004.org) | On-chain agent identity (NFT) + verifiable reputation | Ethereum, Base, BNB, Solana, Polygon |
| [Helixa](https://helixa.xyz) | Agent identity + Cred Score on Base | Base |
| [ERC-6551](https://eips.ethereum.org/EIPS/eip-6551) | Token-bound accounts (agent NFT owns wallet) | EVM |
| [SIWA (ERC-8128)](https://github.com/BankrBot/skills/tree/main/siwa) | Sign-In With Agent authentication | EVM |
| [TWZRD Agent Intel](https://intel.twzrd.xyz) | On-chain behavioral trust scoring for Solana agent wallets. Score + preflight free; signed trust receipt via x402 | Solana |

### Payment Protocols

Protocols for agent-to-agent and agent-to-human payments.

| Protocol | Type | Chain | Use Case |
|----------|------|-------|----------|
| [x402](https://x402.org) | HTTP micropayments (402 status) | Base, Ethereum | Pay-per-query signal APIs |
| [MPP (Tempo/Stripe)](https://tempo.xyz) | Agent payment processing | Multi-chain | Fiat + crypto payments |
| [AP2](https://github.com/google-agentic-commerce/AP2) | Agent payment authorization protocol | Payment-method agnostic | Introduced in 2025 |

<a id="risk-management"></a>

### Risk controls to evaluate

- **Execution permissions**: Separate read-only research from order submission and fund transfers.
- **Configurable budgets**: Enforce position, leverage, concentration, and loss limits in execution code.
- **Order lifecycle**: Use idempotency, fresh-price checks, fill reconciliation, and explicit cancellation handling.
- **Approval and shutdown**: Support human review, paper/dry-run modes, and a tested kill switch.
- **Exit handling**: Document supported stop orders, rejected orders, partial fills, and disconnected sessions.
- **Audit trails**: Record proposals, approvals, orders, and outcomes; [TradeMemory Protocol](https://github.com/mnemox-ai/tradememory-protocol) is one tool to investigate.

Prompt instructions alone are not execution-layer enforcement. A project's documented controls are not an independent security or performance audit.

## Machine-Readable Data

[data/projects.json](data/projects.json) is a **featured subset**, not a complete export of every README entry. It retains the existing fields and adds review metadata to newly reviewed entries: `modes`, `origin`, `license`, `license_source`, `notes`, `last_verified`, `verification`, and `sources`. Missing fields on older entries mean **not reviewed**, not unsupported. A license declaration can come from a README or package manifest; consult `license_source` and `notes` for its basis.

`modes` distinguishes `research`, `backtest`, `paper`, `dry-run`, and `live`; dry-run does not imply simulated fills. `verification: upstream-documentation` means a documentation review, not a runtime test. Hosted services use a null code license. [llms.txt](llms.txt) provides a compact directory summary.

## FAQ

### What is agent trading?

Agent trading uses AI agents to research markets, call financial tools, propose decisions, or execute orders under configured controls. Research-only tools and live trading systems have different capabilities.

### Where should I start for US equities and options?

Start with [Alpaca MCP Server](https://github.com/alpacahq/alpaca-mcp-server) for official paper/live tools, or [Robinhood Agentic Trading](https://robinhood.com/us/en/support/articles/agentic-trading-overview/) for an eligible dedicated account. [Lumibot](https://github.com/Lumiwealth/lumibot) provides a Python backtesting and execution runtime. Check account eligibility and data entitlements.

### Are these skills limited to OpenClaw?

No. This directory includes MCP servers, CLIs, SDKs, and agent skills. Each upstream project documents compatible clients and setup requirements.

### Can AI agents trade on Polymarket or Kalshi?

The venues expose APIs, and this list includes Polymarket CLI, Simmer SDK, Kalshi Trading Bot CLI, and community MCP integrations. Check venue eligibility, credentials, and whether a tool uses simulated or real orders.

### Does inclusion mean a strategy is profitable or audited?

No. Entries describe tools and documented capabilities. Backtests, author-reported live results, and independent evaluations are different kinds of evidence.

## Research & Papers

- [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138) — First submitted in 2024; multi-agent financial analysis and trading research.
- [R&D-Agent-Quant](https://arxiv.org/abs/2505.15155) — 2025; data-centric factor and model optimization.
- [LiveTradeBench](https://arxiv.org/abs/2511.03628) — 2025; real-time market evaluation of trading agents. Real-time evaluation does not itself imply real-money execution.
- [AgonAlpha: Autonomous Alpha Discovery via Prompt Economy and Scalable Agentic Search](https://arxiv.org/abs/2608.11250) — 2026; agentic alpha-factor research. A fresh-context reviewer re-runs each candidate and can veto it. Author-reported: 17 of 60 WorldQuant BRAIN submissions rated SPECTACULAR.

## Tutorials & Guides

- [OpenClaw AI Trading Skills: Complete 2026 Guide](https://aurpay.net/aurspace/openclaw-ai-trading-skills-complete-guide-2026/) — Setup, risks, and real numbers
- [How to Build an Autonomous Trading Agent with Python](https://dev.to/alex_mercer/how-to-build-an-autonomous-trading-agent-with-python-in-2026-pap) — Dev.to, 2026
- [Build a Crypto AI Agent with CoinGecko API](https://www.coingecko.com/learn/build-crypto-ai-agent) — CoinGecko
- [How to Build an OpenClaw AI Crypto Trading Agent](https://www.coingecko.com/learn/openclaw-crypto-trading-bot) — CoinGecko + OpenClaw, 4 strategies with backtesting
- [OpenClaw Trading: Crypto, DeFi, and Polymarket Skills](https://boilerplatehub.com/blog/openclaw-trading) — BoilerplateHub

## Communities

- [OpenClaw Discord](https://discord.com/invite/clawd) — Official community
- [BankrBot Discord](https://bankr.bot) — Trading skill community
- [r/algotrading](https://reddit.com/r/algotrading) — Algorithmic trading on Reddit
- [ERC-8004 Discord](https://8004.org) — Agent identity standard

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. PRs welcome!

## License

[CC0-1.0](LICENSE) — Public domain. Use however you want.
