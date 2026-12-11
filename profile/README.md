# Quantrosoft - Quantitative Robot Software

**Quantrosoft Pte. Ltd.** is a software development company in Singapore that builds software for automated trading:
trading strategies and bots, tick-accurate backtesting, and tools that connect trading platforms with AI. We are a small
team, and we write most of our code with artificial intelligence. Quantrosoft Pte. Ltd. is a subsidiary of Munz Endeavors
GmbH, Berlin.

## Services

- **Algorithmic trading strategies** - we develop automated trading strategies and take them from the first idea to live
  trading. Our trading bots are sold directly or as copy-trading strategies.
- **Porting between platforms** - we port strategies between NinjaTrader 8, cTrader, QuantConnect Lean and MetaTrader 5.
  Strategies written for NinjaTrader 8 run on cTrader and QuantConnect Lean from the same source code.
- **Tick-accurate backtesting** - backtests and walk-forward optimizations on tick data, so results come as close as
  possible to live trading.
- **Live operation and risk control** - our bots run under continuous monitoring, measure their equity drawdown on every
  tick and take over their open positions cleanly after any restart.

## Products

Licensed NinjaTrader 8 tools with our own license and update server, open-source tools on GitHub under the MIT license,
and MCP servers that connect Claude to brokers, banks and market data:

- cTrader MCP Server (live) - [manual](https://quantrosoft.com/wp-content/uploads/2026/04/cTrader_MCP_Server_Manual.pdf)
- Interactive Brokers MCP Server
- NinjaTrader MCP Server
- Comdirect MCP Server
- FinApi MCP Server
- DeepDive MCP Server

Open source:

- [QuantroLean](https://github.com/Quantrosoft/QuantroLean) - a ready-to-run fork of QuantConnect's Lean engine for
  backtesting and live trading in Python and C#.
- [cli-nt-bridge](https://github.com/Quantrosoft/cli-nt-bridge) - control NinjaTrader from the command line.

## Technology

- **Development** - C# and .NET with Visual Studio; we write most of our code with artificial intelligence.
- **Artificial intelligence** - Claude from Anthropic and Python. In our news trading, Claude Sonnet and Claude Haiku
  rate market news via the Claude API.
- **Data** - our own tick-accurate data pool: every trade and every bid/ask change, checked bit for bit against the
  broker's delivery.
- **Trading** - cTrader, NinjaTrader 8 and Interactive Brokers for live and paper trading; Pepperstone and IC Markets for
  CFDs on cTrader, Interactive Brokers for options.
- **Cloud** - Microsoft Azure.

## Community

We teach what we build in talks, seminars and consulting engagements. We run KITA, a German working group on AI in
technical analysis, and present at the German Association of Technical Analysts (VTAD).

## Contact

Quantrosoft Pte. Ltd., 68 Circular Road, #02-01, 049422 Singapore -
[info@quantrosoft.com](mailto:info@quantrosoft.com) - [quantrosoft.com](https://quantrosoft.com)
