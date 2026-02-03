# Awesome Quantitative Financial Agent [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A comprehensive, curated collection of resources for AI-powered quantitative financial agents - frameworks, models, data sources, research papers, and production tools for building autonomous trading and investment systems.

**The Future of Finance is Agentic** | **LLM-Powered Decision Making** | **Autonomous Trading**

[English](#contents) | [中文](#中文版)

---

## What are Quantitative Financial Agents?

**Quantitative Financial Agents** are AI systems that autonomously analyze markets, make investment decisions, and execute trades with minimal human intervention. They combine:

- **Large Language Models (LLMs)** - For reasoning, analysis, and natural language understanding
- **Reinforcement Learning** - For optimal decision-making and strategy optimization
- **Multi-Agent Systems** - Specialized agents collaborating like a trading firm
- **Real-time Data Processing** - Market data, news, sentiment analysis

### Why Agents?

| Traditional Quant | AI Agents |
|-------------------|-----------|
| Rule-based strategies | Adaptive, learning systems |
| Pre-defined signals | Dynamic signal discovery |
| Manual feature engineering | Automated insight extraction |
| Static models | Continuous self-improvement |
| Human execution oversight | Autonomous execution |

---

## Contents

- [Agent Frameworks](#agent-frameworks)
  - [Financial-Specific](#financial-specific-frameworks)
  - [General-Purpose](#general-purpose-frameworks)
- [Foundation Models](#foundation-models)
  - [Financial LLMs](#financial-llms)
  - [General LLMs for Finance](#general-llms-for-finance)
- [Reinforcement Learning](#reinforcement-learning)
- [Data Sources & APIs](#data-sources--apis)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Multi-Agent Trading Systems](#multi-agent-trading-systems)
- [DeFi & Crypto Agents](#defi--crypto-agents)
- [RAG for Finance](#rag-for-finance)
- [Security & Risk](#security--risk)
- [Research Papers](#research-papers)
- [Industry Players](#industry-players)
- [Tutorials & Courses](#tutorials--courses)
- [Community](#community)
- [Contributing](#contributing)

---

## Agent Frameworks

### Financial-Specific Frameworks

| Project | Description | GitHub | Verified |
|---------|-------------|--------|----------|
| **[FinRL](https://github.com/AI4Finance-Foundation/FinRL)** | Deep RL framework for trading strategies | [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | Yes |
| **[FinGPT](https://github.com/AI4Finance-Foundation/FinGPT)** | Open-source financial LLM | [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | Yes |
| **[FinRobot](https://arxiv.org/abs/2405.14767)** | Multi-agent platform for financial analysis | [arXiv](https://arxiv.org/abs/2405.14767) | Yes |
| **[FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta)** | Market environments for financial RL | [AI4Finance-Foundation/FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | Yes |
| **[FinNLP](https://ai4finance-foundation.github.io/FinNLP/)** | Financial data pipeline & NLP toolkit | [AI4Finance-Foundation](https://ai4finance-foundation.github.io/FinNLP/) | Yes |
| **[QLib](https://github.com/microsoft/qlib)** | Microsoft's AI-oriented quant platform | [microsoft/qlib](https://github.com/microsoft/qlib) | Yes |
| **[TradingAgents](https://github.com/TauricResearch/TradingAgents)** | Multi-agent LLM trading framework | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | Yes |
| **[FinMem](https://github.com/pipiku915/FinMem-LLM-StockTrading)** | LLM agent with layered memory for trading | [pipiku915/FinMem-LLM-StockTrading](https://github.com/pipiku915/FinMem-LLM-StockTrading) | Yes |
| **[Tickr Agent](https://github.com/The-Swarm-Corporation/tickr-agent)** | Enterprise-ready swarms for stock analysis | [The-Swarm-Corporation/tickr-agent](https://github.com/The-Swarm-Corporation/tickr-agent) | Yes |
| **[open-aladdin](https://github.com/The-Swarm-Corporation/open-aladdin)** | Open-source risk analysis & portfolio management (BlackRock Aladdin inspired) | [The-Swarm-Corporation/open-aladdin](https://github.com/The-Swarm-Corporation/open-aladdin) | Yes |
| **[CryptoAgent](https://github.com/The-Swarm-Corporation/CryptoAgent)** | Real-time crypto data analysis with CoinGecko | [The-Swarm-Corporation/CryptoAgent](https://github.com/The-Swarm-Corporation/CryptoAgent) | Yes |

### AI4Finance Foundation Ecosystem

The [AI4Finance Foundation](https://ai4finance.org/projects) is a 501(c)(3) non-profit advancing open-source financial AI:

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI4FINANCE ECOSYSTEM                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│   │  FinRL   │    │  FinGPT  │    │ FinRobot │    │  FinNLP  │ │
│   │   (RL)   │    │  (LLM)   │    │ (Agent)  │    │  (Data)  │ │
│   └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘ │
│        │               │               │               │        │
│        └───────────────┴───────────────┴───────────────┘        │
│                               │                                  │
│                    ┌──────────▼──────────┐                      │
│                    │    FinRL-Meta       │                      │
│                    │ (Market Environments)│                      │
│                    └─────────────────────┘                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Sources:** [AI4Finance Foundation](https://ai4finance.org/projects) | [Medium Deep Dive](https://ai4finance.medium.com/ai4finance-foundation-a-deep-dive-into-the-worlds-leading-open-source-community-for-financial-ai-835124117975)

### The Swarm Corporation Ecosystem

[The-Swarm-Corporation](https://github.com/The-Swarm-Corporation) provides enterprise-ready financial agent swarms:

| Project | Key Features | Use Case |
|---------|--------------|----------|
| **Tickr Agent** | yfinance integration, loguru logging, Pydantic validation, multithreading, RSI/MA indicators | Stock analysis swarms |
| **open-aladdin** | BlackRock Aladdin inspired, risk assessment, portfolio management | Institutional risk analysis |
| **CryptoAgent** | CoinGecko API, OpenAI reports, real-time data, customizable reports | Crypto market analysis |

**Source:** [awesome-financial-agents](https://github.com/The-Swarm-Corporation/awesome-financial-agents) | [Discord](https://discord.com/servers/agora-999382051935506503)

### General-Purpose Frameworks

| Framework | Best For | Finance Use Case | Documentation |
|-----------|----------|------------------|---------------|
| **[LangChain](https://langchain.com)** | LLM orchestration | RAG, document analysis | [Docs](https://python.langchain.com/) |
| **[LangGraph](https://langchain-ai.github.io/langgraph/)** | Stateful workflows | Complex trading strategies | [Docs](https://langchain-ai.github.io/langgraph/) |
| **[CrewAI](https://www.crewai.com/)** | Multi-agent collaboration | Research pipelines | [Docs](https://docs.crewai.com/) |
| **[AutoGen](https://github.com/microsoft/autogen)** | Conversational agents | Financial advisors | [GitHub](https://github.com/microsoft/autogen) |
| **[LlamaIndex](https://www.llamaindex.ai/)** | Data indexing & RAG | Financial document search | [Docs](https://docs.llamaindex.ai/) |
| **[PydanticAI](https://ai.pydantic.dev/)** | Validated LLM outputs | Production systems | [Docs](https://ai.pydantic.dev/) |
| **[Semantic Kernel](https://github.com/microsoft/semantic-kernel)** | Enterprise AI | Microsoft ecosystem | [GitHub](https://github.com/microsoft/semantic-kernel) |
| **[OpenAI Agents SDK](https://openai.com/)** | OpenAI integration | GPT-powered trading | [Docs](https://platform.openai.com/docs) |

**Sources:** [Best AI Agent Frameworks 2026](https://genta.dev/resources/best-ai-agent-frameworks-2026) | [Medium Tier List](https://medium.com/data-science-collective/the-best-ai-agent-frameworks-for-2026-tier-list-b3a4362fac0d)

---

## Foundation Models

### Financial LLMs

| Model | Developer | Parameters | Focus | Access |
|-------|-----------|------------|-------|--------|
| **BloombergGPT** | Bloomberg | 50B | Financial NLP | Proprietary |
| **FinGPT** | AI4Finance | Various | Open financial LLM | Open Source |
| **FinBERT** | ProsusAI | 110M | Financial sentiment | [HuggingFace](https://huggingface.co/ProsusAI/finbert) |
| **FinMA** | - | 7B-30B | Financial analysis | Open Source |
| **InvestLM** | - | 65B | Investment research | Research |

#### BloombergGPT Highlights
- **50 billion parameters** trained on 363B tokens of Bloomberg financial data
- Excels at: Sentiment analysis, NER, news summarization, BQL generation
- Architecture: Decoder-only Transformer with 70 layers
- Training: 1.3 million GPU hours on 40GB A100s

**Sources:** [BloombergGPT Paper](https://www.researchgate.net/publication/369655284_BloombergGPT_A_Large_Language_Model_for_Finance) | [Ankur's Newsletter](https://www.ankursnewsletter.com/p/bloomberggpt-making-finance-smarter)

### General LLMs for Finance

| Model | Provider | Best For | API |
|-------|----------|----------|-----|
| **GPT-4o** | OpenAI | Reasoning, code generation | OpenAI API |
| **Claude 3.5** | Anthropic | Long-context analysis | Anthropic API |
| **Gemini 2.0** | Google | Multimodal, real-time | Google AI |
| **Llama 3** | Meta | Open weights, fine-tuning | HuggingFace |
| **Mistral Large** | Mistral | European compliance | Mistral API |

---

## Reinforcement Learning

### RL Frameworks for Trading

| Project | Description | Algorithm Support |
|---------|-------------|-------------------|
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | Financial RL library | DQN, DDPG, PPO, A2C, SAC, TD3 |
| [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3) | Reliable RL implementations | PPO, A2C, SAC, TD3, DQN |
| [RLlib](https://docs.ray.io/en/latest/rllib/) | Scalable RL | All major algorithms |
| [TensorTrade](https://github.com/tensortrade-org/tensortrade) | RL trading framework | Custom environments |

### Key RL Concepts for Trading

```python
# Typical RL Trading Setup
State = [price_history, technical_indicators, portfolio_state, news_sentiment]
Action = [buy, sell, hold] × position_size
Reward = portfolio_return - transaction_costs - risk_penalty

# Common Algorithms
- PPO (Proximal Policy Optimization) → Stable training
- SAC (Soft Actor-Critic) → Sample efficient
- DQN (Deep Q-Network) → Discrete actions
- A2C/A3C → Parallel training
```

### RL Trading Challenges

| Challenge | Solution |
|-----------|----------|
| Non-stationary markets | Online learning, regime detection |
| Sparse rewards | Reward shaping, auxiliary tasks |
| Transaction costs | Include in reward function |
| Overfitting | Walk-forward validation |
| Sim-to-real gap | Realistic simulators, paper trading |

---

## Data Sources & APIs

### Market Data APIs

| Provider | Data Types | Free Tier | Real-time | Link |
|----------|-----------|-----------|-----------|------|
| **Alpha Vantage** | Stocks, Forex, Crypto | 25 req/day | 5-min delay | [alphavantage.co](https://www.alphavantage.co/) |
| **Polygon.io** | Stocks, Options, Forex | Limited | WebSocket | [polygon.io](https://polygon.io/) |
| **Yahoo Finance** | Global equities | Unlimited* | EOD | [yfinance](https://github.com/ranaroussi/yfinance) |
| **Binance** | Crypto | Yes | WebSocket | [binance.com](https://www.binance.com/en/binance-api) |
| **Alpaca** | US Stocks | Yes | Yes | [alpaca.markets](https://alpaca.markets/) |
| **Interactive Brokers** | Multi-asset | No | Yes | [interactivebrokers.com](https://www.interactivebrokers.com/en/trading/ib-api.php) |
| **Quandl/Nasdaq** | Alternative data | Limited | No | [nasdaq.com/data](https://data.nasdaq.com/) |

### Alternative Data

| Source | Data Type | Use Case |
|--------|-----------|----------|
| **Glassnode** | On-chain metrics | Crypto analysis |
| **Santiment** | Social + on-chain | Sentiment analysis |
| **Estimize** | Earnings estimates | Fundamental analysis |
| **Ravenpack** | News sentiment | Event-driven trading |
| **Quiver Quant** | Congress trades, lobbying | Alternative signals |

**Sources:** [Best Financial APIs 2025](https://medium.com/coinmonks/the-7-best-financial-apis-for-investors-and-developers-in-2025-in-depth-analysis-and-comparison-adbc22024f68) | [AlphaLog Guide](https://alphalog.ai/blog/alphavantage-api-complete-guide)

---

## Benchmarks & Evaluation

### Financial AI Benchmarks

| Benchmark | Focus | Tasks | Paper |
|-----------|-------|-------|-------|
| **FinBen** | LLM financial capabilities | 36 tasks, 42 datasets | [arXiv](https://arxiv.org/html/2402.12659v1) |
| **FLARE** | Time series forecasting | Stock prediction | [Paper](https://arxiv.org/abs/2311.09218) |
| **FinEval** | Chinese financial NLP | Exam-based evaluation | [GitHub](https://github.com/SUFE-AIFLM-Lab/FinEval) |
| **Finance-Agent** | Multi-agent evaluation | Analyst tasks | Research |

### FinBen Highlights
- **24-36 financial tasks** across 8 domains
- First benchmark with **agent-based evaluation**
- Covers **stock trading** and **RAG assessment**
- Living leaderboard for continuous tracking

**Sources:** [FinBen](https://www.thefin.ai/dataset-benchmark/finben) | [AI Scholar Analysis](https://ai-scholar.tech/en/articles/large-language-models/finben)

### Evaluation Metrics

```python
# Trading Performance
Sharpe Ratio = (Return - Risk_Free) / Volatility
Sortino Ratio = (Return - Risk_Free) / Downside_Volatility
Max Drawdown = (Peak - Trough) / Peak
Calmar Ratio = Annual_Return / Max_Drawdown

# Agent Capabilities
Accuracy on financial QA tasks
Reasoning quality (Chain-of-Thought)
Execution latency
Hallucination rate
```

---

## Multi-Agent Trading Systems

### Architecture Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                    MULTI-AGENT TRADING SYSTEM                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐│
│   │  Fundamental    │  │   Technical     │  │   Sentiment     ││
│   │    Analyst      │  │    Analyst      │  │    Analyst      ││
│   │   (SEC filings, │  │  (Price action, │  │   (News, social,││
│   │    earnings)    │  │   indicators)   │  │    sentiment)   ││
│   └────────┬────────┘  └────────┬────────┘  └────────┬────────┘│
│            │                    │                    │          │
│            └────────────────────┼────────────────────┘          │
│                                 ▼                                │
│                    ┌────────────────────────┐                   │
│                    │    Research Manager    │                   │
│                    │ (Synthesize insights)  │                   │
│                    └───────────┬────────────┘                   │
│                                │                                 │
│            ┌───────────────────┼───────────────────┐            │
│            ▼                   ▼                   ▼            │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐│
│   │     Trader      │  │  Risk Manager   │  │   Compliance    ││
│   │  (Execute)      │  │ (Position sizing)│  │   (Checks)      ││
│   └─────────────────┘  └─────────────────┘  └─────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Key Projects

| Project | Agents | Focus | Link |
|---------|--------|-------|------|
| **TradingAgents** | Analysts, Traders, Risk | Research simulation | [GitHub](https://github.com/TauricResearch/TradingAgents) |
| **FinRobot** | Data-CoT, Concept-CoT, Thesis-CoT | Investment analysis | [arXiv](https://arxiv.org/abs/2405.14767) |
| **J.P. Morgan Ask David** | RAG + Analytics agents | Product research | Proprietary |

### Agent Roles

| Role | Responsibility | Data Sources |
|------|---------------|--------------|
| **Fundamental Analyst** | Company valuation | SEC filings, earnings |
| **Technical Analyst** | Price patterns | OHLCV, indicators |
| **Sentiment Analyst** | Market mood | News, social media |
| **Quant Researcher** | Alpha discovery | Alternative data |
| **Trader** | Execution | Order book, liquidity |
| **Risk Manager** | Position limits | Portfolio metrics |

**Sources:** [TradingAgents](https://tradingagents-ai.github.io/) | [FinRobot Medium](https://medium.com/aimonks/finrobot-revolutionizing-financial-analysis-through-open-source-ai-agents-c6bdc1ba7a26)

---

## DeFi & Crypto Agents

### Autonomous DeFi Agents

| Project | Function | Chain | Status |
|---------|----------|-------|--------|
| **Giza ARMA** | Yield optimization | Base, Mode | Live |
| **ZyFAI** | DeFi automation | Multi-chain | Active |
| **Autonolas** | Agent economy | Ethereum | Active |
| **Fetch.ai** | Decentralized agents | Cosmos | Active |

### Giza ARMA Details
- **Autonomous yield farming** across Aave, Compound, Morpho, Moonwell
- **ZK-powered** intelligent agent with on-chain verification
- Reported **15% APR** on USDC with $GIZA incentives
- Deployed on **Base** and **Mode** L2 networks

### Crypto Trading Bots

| Bot Type | Technology | Use Case |
|----------|------------|----------|
| **AutoGPT Trading** | GPT-4 + APIs | Strategy generation |
| **DeFi Yield Agents** | Smart contracts + AI | Yield optimization |
| **MEV Bots** | On-chain analysis | Arbitrage |
| **Grid Bots** | Algorithmic | Range trading |

**Sources:** [Giza Blocmates](https://www.blocmates.com/articles/giza-building-agentic-ai-powered-defi) | [Bankless](https://www.bankless.com/read/giza-new-agents-new-yields) | [AutoGPT Finance Guide](https://algotrading101.com/learn/auto-gpt-finance-guide/)

---

## RAG for Finance

### RAG Architecture for Financial Analysis

```
┌─────────────────────────────────────────────────────────────────┐
│                    FINANCIAL RAG SYSTEM                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Data Sources                     Vector Store                  │
│   ┌─────────────┐                 ┌─────────────┐               │
│   │ SEC Filings │                 │             │               │
│   │ News Articles│  ─────────────▶│   FAISS /   │               │
│   │ Earnings Calls│   Embedding   │  Pinecone   │               │
│   │ Research Reports│             │             │               │
│   └─────────────┘                 └──────┬──────┘               │
│                                          │                       │
│   User Query                             │ Retrieval             │
│   ┌─────────────┐                        ▼                       │
│   │ "What is    │     ┌──────────────────────────────┐          │
│   │  AAPL's     │────▶│      LLM (GPT-4/Claude)      │          │
│   │  guidance?" │     │  + Retrieved Context         │          │
│   └─────────────┘     └──────────────────────────────┘          │
│                                          │                       │
│                                          ▼                       │
│                              ┌─────────────────────┐            │
│                              │   Grounded Answer   │            │
│                              │   with Citations    │            │
│                              └─────────────────────┘            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### RAG Components

| Component | Options | Purpose |
|-----------|---------|---------|
| **Embedding Model** | OpenAI, all-MiniLM-L6-v2 | Document vectorization |
| **Vector Store** | FAISS, Pinecone, Weaviate | Similarity search |
| **Chunking** | Semantic, fixed-size | Document splitting |
| **Reranker** | Cohere, BGE | Relevance scoring |
| **LLM** | GPT-4, Claude, Llama | Answer generation |

### Enterprise Examples
- **J.P. Morgan "Ask David"** - Multi-agent RAG for 65,000+ financial products
- **Bloomberg Terminal AI** - Real-time financial Q&A

**Sources:** [CFA Institute RAG](https://rpc.cfainstitute.org/research/the-automation-ahead-content-series/retrieval-augmented-generation) | [Multi-Tool RAG Agent](https://medium.com/digital-mind/building-a-multi-tool-rag-agent-for-financial-analysis-6d4e667546a4)

---

## Security & Risk

### Prompt Injection Risks

Financial AI agents face unique security challenges:

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Direct Injection** | Unauthorized trades | Input sanitization |
| **Indirect Injection** | Data exfiltration | Content separation |
| **Jailbreaking** | Strategy manipulation | Guardrails, monitoring |
| **Hallucinations** | Bad investment decisions | RAG, fact-checking |

### Security Best Practices

```python
# Financial Agent Security Checklist
□ Principle of Least Privilege - Minimal API permissions
□ Human-in-the-Loop - Approval for large trades
□ Audit Trails - Log all agent actions
□ Context Separation - Isolate instructions from data
□ Rate Limiting - Prevent runaway trading
□ Kill Switch - Emergency stop mechanism
□ Adversarial Testing - Red team exercises
□ Position Limits - Hard caps on exposure
```

### Risk Management

| Control | Implementation |
|---------|---------------|
| **Position Sizing** | Kelly criterion, fixed fraction |
| **Stop Loss** | Automated, trailing |
| **Drawdown Limits** | Daily, weekly, monthly |
| **Correlation Checks** | Portfolio diversification |
| **Stress Testing** | Historical scenarios |

**Sources:** [Forbes Prompt Injection](https://www.forbes.com/sites/bernardmarr/2026/01/28/when-ai-agents-turn-against-you-the-prompt-injection-threat-every-business-leader-must-understand/) | [Global Fintech Security](https://globalfintechseries.com/guest-posts/addressing-the-cybersecurity-challenges-in-finances-adoption-of-ai-agents/)

---

## Research Papers

### Surveys

| Title | Year | Focus | Link |
|-------|------|-------|------|
| Large Language Model Agent in Financial Trading: A Survey | 2024 | LLM trading agents | [ResearchGate](https://www.researchgate.net/publication/383090765_Large_Language_Model_Agent_in_Financial_Trading_A_Survey) |
| A Survey of Financial AI: Architectures, Advances and Open Challenges | 2024 | Financial AI overview | [arXiv](https://arxiv.org/abs/2411.12747) |
| The New Quant: LLMs in Financial Prediction and Trading | 2025 | LLM quant strategies | [arXiv](https://arxiv.org/html/2510.05533v1) |
| AI Agent Frameworks in Financial Services | 2025 | Agent framework survey | [Preprints](https://www.preprints.org/manuscript/202505.0971) |

### Foundational Papers

| Title | Topic | Link |
|-------|-------|------|
| BloombergGPT: A Large Language Model for Finance | Financial LLM | [arXiv](https://arxiv.org/abs/2303.17564) |
| FinGPT: Open-Source Financial Large Language Models | Open financial LLM | [arXiv](https://arxiv.org/abs/2306.06031) |
| FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading | RL trading | [arXiv](https://arxiv.org/abs/2011.09607) |
| FinRobot: An Open-Source AI Agent Platform for Financial Applications | Multi-agent finance | [arXiv](https://arxiv.org/abs/2405.14767) |
| FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory | Memory-augmented trading | [GitHub](https://github.com/pipiku915/FinMem-LLM-StockTrading) |
| TradingAgents: Multi-Agents LLM Financial Trading Framework | Multi-agent trading | [Paper](https://tradingagents-ai.github.io/) |

### Benchmark Papers

| Title | Focus | Link |
|-------|-------|------|
| FinBen: A Holistic Financial Benchmark for Large Language Models | LLM benchmark | [arXiv](https://arxiv.org/abs/2402.12659) |
| FLARE: Financial LLM Assessment and Research Evaluation | Forecasting benchmark | [arXiv](https://arxiv.org/abs/2311.09218) |

---

## Industry Players

### Quantitative Hedge Funds Using AI

| Firm | AUM | AI/ML Focus | Notable |
|------|-----|-------------|---------|
| **Renaissance Technologies** | $130B+ | Statistical ML | Medallion Fund |
| **Two Sigma** | $60B+ | NLP, RL | Fed analysis |
| **D.E. Shaw** | $60B+ | Quant + ML hybrid | - |
| **Citadel** | $65B+ | Multi-strategy | Ken Griffin |
| **Jane Street** | Private | Market making | - |
| **WorldQuant** | $9B+ | Crowdsourced alpha | 101 Alphas |

### AI-First Trading Platforms

| Platform | Focus | Access |
|----------|-------|--------|
| **Alpaca** | Commission-free trading API | [alpaca.markets](https://alpaca.markets/) |
| **QuantConnect** | Cloud-based algo trading | [quantconnect.com](https://www.quantconnect.com/) |
| **Quantopian (Legacy)** | Crowdsourced quant | Archived |
| **Numerai** | Crowdsourced hedge fund | [numer.ai](https://numer.ai/) |

**Sources:** [Renaissance Technologies Wikipedia](https://en.wikipedia.org/wiki/Renaissance_Technologies) | [Top Quant Funds](https://medium.com/@weavernlogan/the-game-of-funds-top-quant-funds-and-market-makers-d84e50487bb7)

---

## Tutorials & Courses

### Free Resources

| Resource | Platform | Focus |
|----------|----------|-------|
| [FinRL Tutorials](https://github.com/AI4Finance-Foundation/FinRL) | GitHub | RL for trading |
| [QLib Documentation](https://qlib.readthedocs.io/) | ReadTheDocs | Microsoft QLib |
| [LangChain Finance Tutorial](https://ai.plainenglish.io/part-ii-unveiling-langchains-power-in-financial-data-analysis-3f94a712c9e2) | Medium | LangChain + Finance |
| [Enterprise RAG System](https://dev.to/jamesli/build-an-enterprise-level-financial-data-analysis-assistant-multi-source-data-rag-system-practice-2c2h) | Dev.to | Financial RAG |
| [Multi-Agent Financial System Tutorial](https://github.com/The-Swarm-Corporation/awesome-financial-agents) | GitHub | Swarms + Polygon + FRED data |

### Video Tutorials

| Video | Topic | Link |
|-------|-------|------|
| QLib Introduction | Microsoft QLib overview | [YouTube](https://www.youtube.com/watch?v=BntwI2a3xWE) |
| FinRobot Demo | AI agent for finance | [YouTube](https://www.youtube.com/watch?v=fb7OHTU7z2A) |
| No-Code Trading Bot | GPT-4 + Zapier | [YouTube](https://www.youtube.com/watch?v=F-V71VQp_Og) |

### Books

| Title | Author | Focus |
|-------|--------|-------|
| Advances in Financial Machine Learning | Marcos López de Prado | Quant ML |
| Machine Learning for Asset Managers | Marcos López de Prado | Portfolio optimization |
| Python for Finance | Yves Hilpisch | Python financial programming |
| Algorithmic Trading | Ernest Chan | Systematic strategies |

---

## Community

### Academic & Research

| Organization | Focus | Link |
|--------------|-------|------|
| **AI4Finance Foundation** | Open-source financial AI | [ai4finance.org](https://ai4finance.org/) |
| **Columbia OpenFin** | Academic research | [Columbia Engineering](https://openfin.engineering.columbia.edu/) |

### Forums & Discussion

| Platform | Community | Link |
|----------|-----------|------|
| **Reddit** | r/algotrading | [reddit.com/r/algotrading](https://www.reddit.com/r/algotrading/) |
| **Reddit** | r/quant | [reddit.com/r/quant](https://www.reddit.com/r/quant/) |
| **Discord** | QuantConnect | [quantconnect.com](https://www.quantconnect.com/) |
| **Slack** | Numerai | [numer.ai](https://numer.ai/) |

### Conferences

| Conference | Focus |
|------------|-------|
| NeurIPS Finance Workshop | ML + Finance research |
| ICAIF | AI in Finance |
| QuantCon | Quantitative trading |

---

## Contributing

Contributions welcome! Please follow these guidelines:

### How to Contribute

1. Fork this repository
2. Create a feature branch (`git checkout -b add-resource`)
3. Add your resource with proper verification
4. Include source links for traceability
5. Submit a Pull Request

### What We're Looking For

- New frameworks and tools (verified GitHub links)
- Research papers (arXiv, peer-reviewed)
- Tutorials and educational content
- Industry news and analysis
- Security best practices
- Benchmark results

### Verification Requirements

- All GitHub repositories must be accessible
- Papers should link to arXiv or official sources
- News articles should be from reputable sources
- Include "Verified: Yes" for checked links

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

---

# 中文版

> 量化金融 AI Agent 资源精选 - 框架、模型、数据源、研究论文和生产工具

## 什么是量化金融 Agent?

**量化金融 Agent** 是能够自主分析市场、做出投资决策并执行交易的 AI 系统，结合：

- **大语言模型 (LLMs)** - 推理、分析和自然语言理解
- **强化学习** - 最优决策和策略优化
- **多智能体系统** - 像交易公司一样协作的专业化 Agent
- **实时数据处理** - 市场数据、新闻、情绪分析

---

## 目录

- [Agent 框架](#agent-框架-1)
- [基础模型](#基础模型-1)
- [强化学习](#强化学习-1)
- [数据源与 API](#数据源与-api)
- [基准测试与评估](#基准测试与评估)
- [多智能体交易系统](#多智能体交易系统-1)
- [DeFi 与加密货币 Agent](#defi-与加密货币-agent)
- [金融 RAG](#金融-rag)
- [安全与风险](#安全与风险-1)
- [研究论文](#研究论文-1)
- [行业玩家](#行业玩家)
- [教程与课程](#教程与课程-1)
- [社区](#社区-1)

---

## Agent 框架

### 金融专用框架

| 项目 | 描述 | GitHub | 验证 |
|------|------|--------|------|
| **FinRL** | 深度强化学习交易框架 | [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 是 |
| **FinGPT** | 开源金融大语言模型 | [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 是 |
| **FinRobot** | 金融分析多智能体平台 | [arXiv](https://arxiv.org/abs/2405.14767) | 是 |
| **QLib** | 微软 AI 量化投资平台 | [microsoft/qlib](https://github.com/microsoft/qlib) | 是 |
| **TradingAgents** | 多智能体 LLM 交易框架 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 是 |

### 通用框架

| 框架 | 最佳用途 | 金融应用 |
|------|----------|----------|
| **LangChain** | LLM 编排 | RAG、文档分析 |
| **LangGraph** | 状态化工作流 | 复杂交易策略 |
| **CrewAI** | 多智能体协作 | 研究流水线 |
| **AutoGen** | 对话式 Agent | 金融顾问 |

---

## 基础模型

### 金融大语言模型

| 模型 | 开发者 | 参数量 | 重点 | 访问方式 |
|------|--------|--------|------|----------|
| **BloombergGPT** | Bloomberg | 500亿 | 金融 NLP | 私有 |
| **FinGPT** | AI4Finance | 多种 | 开源金融 LLM | 开源 |
| **FinBERT** | ProsusAI | 1.1亿 | 金融情绪分析 | HuggingFace |

---

## 数据源与 API

### 市场数据 API

| 提供商 | 数据类型 | 免费额度 | 实时数据 |
|--------|----------|----------|----------|
| **Alpha Vantage** | 股票、外汇、加密货币 | 25次/天 | 5分钟延迟 |
| **Polygon.io** | 股票、期权、外汇 | 有限 | WebSocket |
| **Yahoo Finance** | 全球股票 | 无限* | 收盘价 |
| **币安** | 加密货币 | 是 | WebSocket |

---

## 多智能体交易系统

### 架构模式

```
┌─────────────────────────────────────────────────────────────────┐
│                      多智能体交易系统                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐│
│   │    基本面分析师   │  │    技术分析师    │  │    情绪分析师    ││
│   │  (财报、SEC文件) │  │  (价格、指标)    │  │  (新闻、社交)    ││
│   └────────┬────────┘  └────────┬────────┘  └────────┬────────┘│
│            │                    │                    │          │
│            └────────────────────┼────────────────────┘          │
│                                 ▼                                │
│                    ┌────────────────────────┐                   │
│                    │       研究经理          │                   │
│                    │    (综合洞察)           │                   │
│                    └───────────┬────────────┘                   │
│                                │                                 │
│            ┌───────────────────┼───────────────────┐            │
│            ▼                   ▼                   ▼            │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐│
│   │      交易员      │  │    风险经理      │  │     合规        ││
│   │    (执行)        │  │  (仓位管理)      │  │    (检查)       ││
│   └─────────────────┘  └─────────────────┘  └─────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 安全与风险

### 提示注入风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **直接注入** | 未授权交易 | 输入清洗 |
| **间接注入** | 数据泄露 | 上下文隔离 |
| **越狱** | 策略操纵 | 护栏、监控 |
| **幻觉** | 错误投资决策 | RAG、事实核查 |

### 风险管理

| 控制 | 实现 |
|------|------|
| **仓位管理** | 凯利公式、固定比例 |
| **止损** | 自动化、移动止损 |
| **回撤限制** | 每日、每周、每月 |
| **相关性检查** | 投资组合分散化 |

---

## 行业玩家

### 使用 AI 的量化对冲基金

| 公司 | 管理规模 | AI/ML 重点 |
|------|----------|------------|
| **Renaissance Technologies** | 1300亿+ | 统计机器学习 |
| **Two Sigma** | 600亿+ | NLP、强化学习 |
| **D.E. Shaw** | 600亿+ | 量化 + ML 混合 |
| **Citadel** | 650亿+ | 多策略 |

---

## 社区

### 学术与研究

| 组织 | 重点 | 链接 |
|------|------|------|
| **AI4Finance 基金会** | 开源金融 AI | [ai4finance.org](https://ai4finance.org/) |
| **Columbia OpenFin** | 学术研究 | [Columbia Engineering](https://openfin.engineering.columbia.edu/) |

### 论坛与讨论

| 平台 | 社区 |
|------|------|
| **Reddit** | r/algotrading |
| **Reddit** | r/quant |
| **Discord** | QuantConnect |

---

<div align="center">

**如果觉得有用，请 Star 支持！欢迎提交 PR 贡献资源！**

朋友们现在的Tardis API是solo 1200每月的档位，年付年付！（14400美元折合人民币10万多人民币）
现货、期货、期权的数据都有啦！需要数据的联系微信a13479004101，代下载每一T收费249，单次最低99。

致富证券可能是一张内地身份证5分钟线上开户美港股的最后一台车了。
开户奖励很丰厚，总价值高达HK$8,800，包括现金券、返现、股票和转仓回赠。推荐好友还能额外拿钱，上不封顶。具体奖励有：1. 开户直接拿HK$200现金券+交易券；2. 入金最高返HK$1,300，还送NVIDIA股票；3. 转仓最高回赠HK$7,000；4. 推荐好友每成功一个得HK$300。

注意需要通过我的邀请码XC6774（二维码：https://image2url.com/r2/default/images/1770021823559-f8b6c7cb-d63d-4b01-9ead-48455da15c08.png或者https://mp.weixin.qq.com/s/NnIA1hszlLCyQ6BVxTmMAw）注册才有数千额外奖励QAQ。

致富支持大陆用户无港卡开户 ，可尝试用工商银行等快速入金，需开户7天内入金1万港币等值的前才有上述奖励。

致富chief.apk
链接: https://pan.baidu.com/s/1gpI4JSYY6MwZqP8Ywor9Tw?pwd=hmec 提取码: hmec

![32ed3917f1f7f20f3e561e3b386da68e](https://github.com/user-attachments/assets/e6ad42c2-3bd1-4426-a4ac-53458cf2ce84)
![f2ded2c901a4e731b32d4addcce25f3c](https://github.com/user-attachments/assets/10d5fefd-a939-435a-b252-ec29f2bbbbea)
![微信图片_20260203141110_215_152](https://github.com/user-attachments/assets/bced6473-80cd-4569-9d20-44c46ffde382)
![微信图片_20260203141111_216_152](https://github.com/user-attachments/assets/320f2928-8201-4977-b81d-9dd47f94c48f)
</div>
