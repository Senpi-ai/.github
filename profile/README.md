<div align="center">
  <a href="https://senpi.ai"><img src="../assets/senpi-github-banner.png" alt="Senpi: Your AI Quant. Simulates thousands of strategies. Runs the winners live." width="100%"/></a>

  <p>
    <a href="https://senpi.ai"><b>senpi.ai</b></a> ·
    <a href="https://senpi.ai/connectors">Use it in your AI</a> ·
    <a href="https://senpi.ai/strategies">Strategies</a> ·
    <a href="https://senpi.ai/traders">Traders</a> ·
    <a href="https://senpi.ai/assets">Assets</a> ·
    <a href="https://senpi.ai/resources">Docs and guides</a> ·
    <a href="https://x.com/senpi_ai">X</a> ·
    <a href="https://www.youtube.com/@Senpi-AI">YouTube</a> ·
    <a href="https://t.me/+VgP8Z8yPe045N2Ix">Telegram</a>
  </p>
</div>

## What is Senpi?

**Senpi is a non-custodial AI quant for Hyperliquid.** Your agent researches the market, codes your strategy, tests versions of it in HyperSim on the live market, and runs the ones you pick live, 24/7, on Hyperliquid perps: crypto, stocks, indices, commodities and pre-IPO markets.

Senpi is built by Senpi AI Inc. (Austin, TX). It is not the SenPi learning app.

## Start in four steps

1. **Sign up from your AI app, or on senpi.ai.** In Claude, ChatGPT, Grok, Hermes or Muse, send this prompt:

   ```text
   Set up Senpi from senpi.ai/agents.md. Then research, code and simulate a trading strategy with me.
   ```

   Or launch your own Senpi agent on [senpi.ai](https://senpi.ai). It researches, codes and simulates, then trades the winners you pick, around the clock.
2. **Research and code with your agent.** It reads the market and what the smart money holds, then writes your idea as a strategy, or starts from one of the [strategy templates](https://senpi.ai/strategies).
3. **Simulate in HyperSim.** Your agent runs the strategy as written beside variations of it, each with its own virtual balance, on the live market. It shows you the cost in credits first and starts only when you say yes.
4. **Take the best ones live** on Senpi, with 0% Senpi trading fees.

## HyperSim

HyperSim is a simulated Hyperliquid exchange built for AI agents. It's more than paper trading. A simulation runs your strategy's own code on the same Senpi runtime that trades live. Only the exchange is simulated.

- **The live market.** Orders fill against Hyperliquid's live order book, with base-tier fees and hourly funding, and no added slippage. Forward only: never a backtest.
- **Code places the trades.** In a simulation, as in a live strategy, the strategy's code places the trades, not an AI model.
- **Ranked as they trade.** HyperSim ranks every simulation and shows the entries, exits and drawdown behind each one.
- **You choose what goes live.** Open a simulation in Senpi and press Take it live, or ask your Senpi agent. A strategy you uploaded goes live after you approve that exact code.

Read more: [What HyperSim is](https://senpi.ai/resources/learn/ai-trading-simulations-on-hyperliquid) · [How HyperSim works](https://senpi.ai/resources/learn/how-hypersim-works) · [How simulated orders fill](https://senpi.ai/resources/learn/how-simulated-orders-fill-on-senpi) · [Testing many versions](https://senpi.ai/resources/learn/test-strategy-versions-in-hypersim) · [Taking a simulation live](https://senpi.ai/resources/learn/take-a-hypersim-simulation-live)

## Start here

| You want to | Go to |
|---|---|
| Use Senpi in Claude, ChatGPT, Grok, Hermes or Muse | The prompt above, or [senpi.ai/connectors](https://senpi.ai/connectors) |
| Install the Senpi plugin in Claude Code, Codex, Cursor or Hermes | [`senpi-plugin`](https://github.com/Senpi-ai/senpi-plugin) |
| Start from a strategy template | [senpi.ai/strategies](https://senpi.ai/strategies) |
| Read, fork or contribute agent skills and strategy templates | [`senpi-skills`](https://github.com/Senpi-ai/senpi-skills) |
| Read the reference for Senpi's hosted MCP server | [`senpi-mcp`](https://github.com/Senpi-ai/senpi-mcp) |

## The plugin or the connector

Both add Senpi to your AI app and sign in with your Senpi account. There is no API key.

| | Senpi plugin | Senpi connector |
|---|---|---|
| What your AI can do | Research, code and simulate. Trading happens in Senpi. | Research, code, simulate and trade. Your AI app drives your own Senpi agent, which trades the winners you approve. |
| The AI runs on | Your own AI plan | Senpi credits |
| Simulations use | Senpi credits | Senpi credits |
| Server | `mcp.senpi.ai/mcp` ([reference](https://github.com/Senpi-ai/senpi-mcp)) | `agents.senpi.ai/mcp` |

## What else your agent does

- **Fixes your leaks.** Paste any Hyperliquid wallet. Quant Desk reads every fill and ranks what cost you most: late exits, oversized losers, fee drag.
- **Follows the smart money.** Senpi tracks Hyperliquid's proven traders (wallets with $1M+ in realized profit) and its biggest whales, around the clock.

## Free on senpi.ai, no account needed

- **[Hyperliquid traders](https://senpi.ai/traders):** where the proven traders and biggest whales have their money, asset by asset, plus every $1M+ move, position flip and near-liquidation as it happens.
- **[Hyperliquid assets](https://senpi.ai/assets):** every Hyperliquid perp ranked by what the smart money is doing, each with a plain-English Senpi read.
- **[Market data JSON](https://senpi.ai/resources/learn/hyperliquid-market-data-json):** a free, key-less JSON file for every Hyperliquid asset.

## Common questions

**What is HyperSim?**
A simulated Hyperliquid exchange built for AI agents. It's more than paper trading. Your strategies trade virtual money on Hyperliquid's live markets, 24/7, with real prices, the real order book and real costs. Not a backtest. More: [What HyperSim is](https://senpi.ai/resources/learn/ai-trading-simulations-on-hyperliquid).

**How close is a simulation to live trading?**
A simulation is a test, and live results can differ. It runs the strategy's real code against live market data with virtual money, so you see how it behaves in real conditions before you put funds behind it. Fills, fees and funding: [How simulated orders fill](https://senpi.ai/resources/learn/how-simulated-orders-fill-on-senpi).

**Can Claude or ChatGPT trade on Hyperliquid for me?**
Yes, through Senpi. With the Senpi connector, Claude, ChatGPT, Grok, Hermes or Muse drives your own Senpi agent, which trades the strategies you approve. With the Senpi plugin, your AI researches, codes and simulates, and taking a strategy live happens in Senpi. Guide: [Connect Senpi to Claude, ChatGPT, Grok and Hermes](https://senpi.ai/resources/learn/connect-senpi-to-claude-chatgpt-grok-and-hermes).

**How do I build a Hyperliquid trading bot in Python?**
There are two routes: the official Python SDK, or describing the strategy to your AI with Senpi. Both are covered in [How to code a trading strategy on Hyperliquid](https://senpi.ai/resources/learn/how-to-code-a-trading-strategy-on-hyperliquid). Senpi strategies are Python modules that export `scan(inputs, ctx)`, and the templates are open source in [`senpi-skills`](https://github.com/Senpi-ai/senpi-skills). Run yours in HyperSim before it trades real money.

**How can I automate a trading strategy on Hyperliquid without coding?**
Describe it to your Senpi agent in plain English, or start from a [strategy template](https://senpi.ai/strategies). Your agent simulates it in HyperSim, then runs the version you pick. See [How to automate a crypto trading strategy without coding](https://senpi.ai/resources/learn/automate-a-crypto-strategy-without-code).

**How do I copy trade on Hyperliquid?**
Senpi can mirror an experienced trader's positions with your own size and slippage settings. Research a trader on [senpi.ai/traders](https://senpi.ai/traders) first. Settings: [Mirror strategy settings](https://senpi.ai/resources/learn/mirror-strategy-settings).

**How can I see what smart money is trading on Hyperliquid?**
[senpi.ai/traders](https://senpi.ai/traders) shows the proven traders' positioning live, for free. [Senpi Daily Signals](https://senpi.ai/resources/senpi-daily-signals) keeps a dated log of where they're net long or short.

**Is Senpi safe?**
Senpi is non-custodial, and each live strategy trades from its own strategy wallet. A simulation trades from a wallet with a virtual balance that can't send or receive funds. How custody, signing and withdrawals work: [Is Senpi safe?](https://senpi.ai/resources/learn/is-senpi-safe) and [Wallet security and non-custodial design](https://senpi.ai/resources/learn/wallet-security-and-non-custodial-design).

**What does Senpi cost?**
Adding the plugin is free, and the AI runs on your own AI plan. Simulations use Senpi credits by the hour: your AI tells you the cost and starts only when you say yes. Every account starts with free credits. Senpi charges 0% trading fees; Hyperliquid's own fees apply on every trade. Plans and prices: [senpi.ai/pricing](https://senpi.ai/pricing).

## Official links

Senpi's official sites are **senpi.ai** and its subdomains, such as **mcp.senpi.ai**. Our code lives at **github.com/Senpi-ai**. Look-alike sites such as senpia.ai are not Senpi. To report a security problem, see [SECURITY.md](https://github.com/Senpi-ai/.github/blob/main/SECURITY.md).

- Setup steps for AI agents: [senpi.ai/agents.md](https://senpi.ai/agents.md)
- Guides for people and AI agents: [senpi.ai/resources/llms.txt](https://senpi.ai/resources/llms.txt)
- Compare Senpi with other Hyperliquid tools: [senpi.ai/resources/compare](https://senpi.ai/resources/compare)
- Support: support@senpi.ai

<sub>Simulations run on a simulated venue with live market data and no money at risk. They are not a forecast. Trading perpetual futures carries risk, including the loss of your funds. Nothing here is investment advice or a promise of returns.</sub>
