![Steffet Trader](media/branding/title.gif)

# Steffet Trader - Paper Edition

Published by **Sweetzer Street Software**.

Steffet Paper Trader brings market research, position planning, simulated trading and performance tracking into one local dashboard, with optional AI-backed research and chat.

There's also Steffet: a pixel-art companion with an in-app chat interface and animated states for research, conversations and risk checks. The trading engine works independently of the character and of any optional AI service.

[**Download Paper Edition 0.9.18.2**](Steffet-Trader-Paper-Edition-0.9.18.2.zip) · [Get started](#get-started) · [AI & integrations](#ai-and-integrations)

## How it works

**Market prices → research and scores → eligibility and risk checks → paper orders → positions, results and an audit trail.**

Steffet first gathers price information and evaluates possible trades. Its research and scoring rules can surface interesting candidates. Each candidate also has to fit the account's capital, concentration and other trading limits.

When an enabled paper-trading workflow produces an eligible order, the broker layer simulates it. The resulting position appears in the portfolio where its entry, exposure, and exit rules can be tracked. Decisions, fills and operating events are recorded separately so you can see *why* something happened rather than just watching a number change.

You can use the dashboard to explore these decisions without turning on automatic trading. The supplied edition starts with automatic entries and scheduling disabled, and its built-in paper account does not require brokerage credentials.

## Get started

**Requirements:** 64-bit Python 3.12, Windows 10/11 or Ubuntu Linux, and internet access for the initial dependency installation and online market data. On Linux, `Start-Steffet.sh` uses the `python3` command, so check that `python3 --version` reports Python 3.12 before launching.

1. [Download Paper Edition 0.9.18.2](Steffet-Trader-Paper-Edition-0.9.18.2.zip) and extract it into a new folder.
2. Open the extracted **Steffet-Trader-Paper-Edition-0.9.18.2** folder.
3. Start Steffet:
   - **Windows PowerShell:** `& .\Start-Steffet.ps1`
   - **Linux:** `bash ./Start-Steffet.sh`
4. Open **http://127.0.0.1:8789/** in your browser.
5. Press **Ctrl+C** in the launcher terminal when you want to stop it.

The first launch creates the local configuration and Python environment. Steffet starts with the **internal paper broker**, a $1,000 paper capital cap, the scheduler off and automatic entries off. You do not need a brokerage login or AI connection to explore the application.

### Your first session

Start on **Overview**. **Simulate** runs an isolated mechanics and risk test; it is a system check, not a profitability test. **Run now** asks the engine to perform one evaluation cycle. With automatic entries still off, you can inspect the research, candidate scoring and decision trail before allowing repeated paper entries.

Then follow the result through **Opportunities → Decisions → Portfolio → Audit**. Research explains the evidence side; Strategy Lab explains the scoring and exit rules; Operations shows whether the scheduler and other services are actually running.

If you want Steffet to continue running paper cycles, go to **Settings** and enable the **Scheduler**. **Automatic entries** is a separate switch. Saving Settings persists the accepted configuration across restarts, so you do not have to re-enter it every time.

## AI and integrations

**You can run Steffet without connecting an AI service or external paper brokerage account.** The internal paper broker keeps simulated cash, orders and positions locally, while public market data can supply prices. The deterministic scoring and risk rules work with the AI layer turned off. Alpaca Paper is available when you want an external paper account.

For model-backed chat, research and review, Steffet supports either a **direct OpenAI-compatible API** or a **compatible router/harness**. Open **Settings → AI & Research** and enter the endpoint, model or route, and—when required—the API key or router token.

| Connection | What it does | Status in 0.9.18.2 |
| --- | --- | --- |
| **Internal paper broker** | Keeps simulated cash, orders, fills and positions inside the local paper account. | **Default and supported.** No brokerage login or API key required. |
| **Public market data** | Supplies prices for the built-in paper account and research. The built-in path can use public Yahoo market data. | **Default online data path.** No brokerage credentials are sent to Yahoo. |
| **Alpaca Paper** | Uses an Alpaca paper account instead of the built-in account. Steffet validates the paper account before switching backends. | **Optional.** The trading path is pinned to Alpaca's paper endpoint. |
| **Direct OpenAI-compatible API** | Sends chat/research requests directly to a compatible `/v1` endpoint using the model and API key you provide. | **Optional.** Configure it from Settings. |
| **Router / harness** | Lets Steffet use routes backed by OpenAI, Claude, Gemini, local models or other compatible providers. | **Optional.** Configure endpoint, route/model and token in Settings. |
| **ChatGPT / Codex OAuth through a router** | Uses an OAuth-backed router route such as `codex-oauth`; the OAuth session stays with the router rather than Steffet. | **Optional.** Steffet calls the configured route and does not store a ChatGPT account credential. |
| **Plaid external-account monitor** | Provides a read-only path for supported external investment-account monitoring and cross-account safeguards. | **Optional and off by default.** It does not place trades. |
| **Robinhood MCP connector** | Provides optional connector code for a separately configured Robinhood MCP service. | **Optional and off by default.** Separate setup is required. |
| **SEC, GDELT, RSS/news and other research sources** | Adds public-source filings, news and research evidence when enabled. | **Optional.** |

### Connect a model

1. Open **Settings → AI & Research**.
2. Enter either a direct OpenAI-compatible `/v1` endpoint or your router/harness endpoint. Local/private endpoints may use HTTP; public endpoints must use HTTPS.
3. Choose the model or route. If the endpoint requires authentication, enter its API key or router token.
4. Use **Discover models** to verify model discovery, then **Send actual LLM test job** to verify a real request.
5. Select the ordinary, chat and deeper-review routes and reasoning controls you want to use.

A router can expose API-backed routes, local models, or OAuth-backed routes.

### Using Steffet chat

The Steffet launcher opens the in-dashboard chat panel. With a compatible model connection configured, you can ask about the paper account, current research, blocked candidates, recent decisions, risk state, scheduler activity and other runtime context without digging through every page yourself.

The assistant receives a bounded view of the application's current state. Secret-like structured fields are redacted before that runtime context is assembled.

Steffet also exposes bounded, paper-safe controls for supported research, agent-health, memory, research-universe and settings tasks. The chat layer cannot enable live trading, retrieve broker credentials, run arbitrary shell commands, rewrite arbitrary code or disable the paper-only safeguards.

Without a working model connection, the dashboard, paper engine, character artwork and deterministic trading logic still run; model-generated chat and model-assisted research/review do not.

### What connects to the internet

The dashboard and paper ledger run locally, but Steffet is not an offline application. What leaves the machine depends on what you enable:

| Feature | Network activity |
| --- | --- |
| **Public market data** | Price/history requests for symbols Steffet is evaluating. The built-in Yahoo path does not receive brokerage credentials. |
| **Public research** | Symbol- and topic-based requests to enabled sources such as SEC, GDELT, RSS/news, Google News or Reddit. |
| **Direct model endpoint / router** | Prompts plus the bounded research/runtime context needed for the requested model task. Authentication is sent only to the endpoint/router you configure. |
| **Alpaca Paper** | Paper-account authentication plus account, position, order and market-data requests when you deliberately connect an Alpaca paper account. |
| **Plaid monitor** | Plaid Link and read-only investment-account data when configured. It has no trading authority. |

Nothing in the first-run profile silently signs you into a model provider, broker or Plaid. External connections only come into play when you configure them.

## Explore the dashboard

### 1. Overview


Open Steffet and this is the big picture: account equity, cash left to deploy, current exposure, drawdown and recent activity. The performance chart sits alongside the figures that explain whether the paper account is growing, taking on more risk or simply sitting in cash.

You can compare the equity curve with SPY over the displayed period, switch the chart's date range and normalized view, and check realized versus unrealized profit and loss.

### 2. Portfolio


Portfolio breaks the account down position by position. Quantity, cost basis, market value, paper profit/loss and allocation give you the financial side.

Where a plan has been set, inspect its entry thesis, target, stop, trailing rule and time-based exit. The same page shows deployed capital and remaining room, so you can tell whether a new entry would run into cash or concentration limits.

### 3. Opportunities


Opportunities puts candidates side by side with reference prices, scores, supporting rationale and the amount of paper capital that could be allocated.

A candidate can look promising and still be ineligible. The board identifies constraints such as an existing position, concentration or insufficient entry room. You can compare ideas here, then open Research for the inputs and Decisions for the outcome of a review.

### 4. Decisions


Most trading decisions aren't orders. Some cycles monitor existing positions, some find nothing eligible, and some stop at a safety check.

Use the timestamps, cycle statuses and event details to follow a candidate through evaluation.

### 5. Metrics


Metrics shows returns against the SPY benchmark, drawdown, realized trade outcomes and the distribution of wins and losses.

Win rate, profit factor and expectancy help you inspect *how* the strategy has performed, while the page also breaks out cycle/capital efficiency and the strongest and weakest closed trades.

Where enough history exists, Steffet also exposes reconciled closed-trade history, modeled transaction costs, tax-reserve/after-tax views and the canonical performance inception used for reporting. If an Alpaca paper account is connected, broker-synchronized performance is shown separately from Steffet's longer-lived paper-performance baseline.

### 6. Research


Research is the working end of candidate discovery. It shows the pipeline's status, how much research has been processed, the age of its evidence and where a candidate sits before the trading rules make a decision.

Research also exposes **Signal Mesh**, which promotes symbols from read-only discovery feeds into the research queue, and **counterfactual learning**, which follows rejected candidates forward to see whether a veto actually avoided a loser or rejected a winner. The managed-universe view shows which instruments are being promoted, retained or allowed to go stale.

### 7. Agent & Memory


Where those services are configured, the page can display durable-memory counts, summaries and condensation/reflection controls, along with the declarative skills available to the agent. The runtime also has a Steffet “soul”/personality document and lifecycle status for the assistant itself; those are context and behavior layers.

A status panel can report that an agent feature is unavailable, a router call has failed or no model is connected.

### 8. Self Review


A suggested improvement still needs evidence and a separate evaluation before it could become an execution rule. The workspace shows the last review result, strategy-health context, experiment/trial counts and shadow signals so you can see what is being tested without confusing a hypothesis with a promoted rule.

The reflection boundary is deliberately narrower than “let the AI rewrite the trader.” It can investigate outcomes, compare strategy families and generate falsifiable ideas, while arbitrary code mutation and direct order authority remain outside that review loop.

### 9. Strategy Lab


Here you can inspect how stops, targets, trailing behavior, thesis-decay conditions, rotation and position-count limits fit together. The active asset universes are visible and each open position can carry its own exact plan instead of relying only on a generic asset-class default.

A built-in deterministic strategy simulation checks mechanics and risk invariants against the current configuration. That test is intentionally separate from performance reporting: a passing mechanics test means the rules are internally coherent, not that the strategy is profitable.

### 10. Operations


If an evaluation is paused, a lane is restricted or reconciliation needs attention, this is where that state is surfaced. The scheduler card shows whether the process is enabled, running, when the last cycle started/finished and when another cycle is due; recent operational actions provide the matching activity trail.

The deeper operations cards surface market-data streaming, transaction-cost accounting, capacity/friction, history reconciliation, cross-account security restrictions and model-work pacing where those systems are in use.

### 11. Settings


The main paper controls include the execution backend, cycle interval, scheduler, automatic entries, signal threshold, position limits, capital/risk limits and the asset universes the engine watches.

The **Scheduler** and **Automatic entries** switches are independent. That matters on a first run: you can run individual cycles and inspect the output before allowing the application to keep making paper entries on its own.

The same page contains the optional **Alpaca paper account connection**. Enter an Alpaca paper API key and secret and choose **Validate and connect paper account**. Steffet validates the account, positions and open orders before switching the paper backend. The secrets are handed to the local control endpoint and are not written into the trading ledger or action log.

Credential persistence differs by platform in this build. **Windows** can save the accepted Alpaca credentials in the current user's environment so normal restarts keep the connection. On **Linux**, credentials submitted through the page remain available to the running process but are not written to a shell profile; provide `APCA_API_KEY_ID` and `APCA_API_SECRET_KEY` in the launch environment or reconnect after a restart.

AI settings are separate as well. Settings can point directly at an OpenAI-compatible `/v1` endpoint or at a compatible endpoint/router/harness, and let you set the endpoint, model or route, API token, model discovery, reasoning effort, chat route and deeper-review route.

The page also exposes capital and position limits, transaction/risk assumptions, equity-security clearance, household/wash-sale safeguards, year-end capital-loss carryover inputs, external-activity recording and the optional read-only Plaid monitor.

Saving accepted settings writes the local runtime configuration used on later launches. The effective-configuration audit lets you inspect what the runtime actually accepted, which is useful when a saved setting, a default and an optional connector interact. Paper-only safeguards remain in force regardless of the optional AI settings.

### 12. Audit


Audit is the detailed event log. Instead of relying on a dashboard summary, you can inspect the timestamp, event type, action, instrument and recorded details.

## Meet Steffet

Steffet lives inside the dashboard as a pixel-art companion. The character has artwork for research, risk warnings and chat activity, and the interface includes an expandable chat surface.

| Research | Risk checks | Chat |
| :---: | :---: | :---: |
| ![Steffet research animation](media/assistant/research.gif) | ![Steffet risk-check animation](media/assistant/risk-check.gif) | ![Steffet chat animation](media/assistant/chat.gif) |

The paper-trading engine still decides what can actually happen. In the default **Hybrid** mode, model work adds research and challenge without becoming a mandatory synchronous approval step. If you deliberately enable **Strict AI Gate**, a new paper entry can be held until the configured model review approves it. Either way, the model does not get to bypass the deterministic risk rules or the paper-only boundary.

## License

Copyright © 2026 Sweetzer Street Software. Paper Edition is provided for local, non-commercial evaluation. Redistribution, sublicensing, public hosting and commercial reuse are not granted. Read the [evaluation license](LICENSE.md) before downloading or using the software; third-party packages retain their own licenses.

## Local and paper-only

The dashboard listens on **127.0.0.1:8789** by default, on your own machine. Market-data requests and any separately configured external services still require network access, so running a local dashboard does not mean every data source is offline.

Paper Edition does not submit real-money trades. Automatic entries and scheduling are off at first launch, and external providers are not necessary for the built-in simulator. Keep the local dashboard off public networks and keep credentials out of shared files.

Verify the downloaded archive with [SHA256SUMS.txt](SHA256SUMS.txt). See [security information](SECURITY.md) and the [evaluation license](LICENSE.md). Third-party notices are included with the application package.

## Disclaimer

Steffet Trader is experimental software provided for educational, research, and simulated trading purposes only. It does not provide financial, investment, legal, tax, or other professional advice, and no output, analysis, simulation, recommendation, or AI-generated content should be relied upon as such.

**By downloading, installing, accessing, copying, modifying, distributing, connecting to, or using Steffet Trader in any way, you acknowledge that you have read, understood, and agreed to the [full Steffet Trader Disclaimer, Assumption of Risk & Limitation of Liability](DISCLAIMER.md).**

You use Steffet Trader entirely at your own risk and assume full responsibility for all actions, decisions, losses, costs, damages, security issues, data loss, third-party service activity, and other consequences arising directly or indirectly from its use.

**The developers, authors, contributors, maintainers, and distributors of Steffet Trader accept no liability whatsoever for any use or misuse of the software or for any loss, damage, claim, cost, consequence, or liability arising from or relating to Steffet Trader, its operation, its outputs, its integrations, or reliance upon it.**

**If you do not agree to the full Disclaimer and Terms, do not download, install, access, or use Steffet Trader.**
