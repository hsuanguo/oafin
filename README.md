# OAFin — Open Agentic Finance

OAFin is an AI-native web application for exploring financial markets. Describe what you want to investigate. The agent builds the workspace, writes the indicator, and plots the result. You can inspect the calculation, change the chart by hand, and continue the conversation from there.

**Status** — Design goals for v1. No implementation yet.

## A first session

> Show me NVDA daily candles for the last three months. Mark days when the close broke the previous 30 sessions’ high on more than twice the usual volume. Use the previous 20 sessions for average volume.

The agent opens a chart, fetches enough earlier history to calculate the first visible signal, and generates an indicator. The user can inspect its definition alongside the chart without having to choose an indicator from a menu.

```text
prior_high = rolling_max(shift(high, 1), 30)
usual_volume = rolling_mean(shift(volume, 1), 20)
signal = (close > prior_high) and (volume > 2 * usual_volume)
```

The calculation uses completed daily bars. Both windows exclude the session being tested. A missing window yields an unavailable result, never a false signal.

> Keep my current zoom. Lower the volume threshold to 1.5× and add a panel showing relative volume.

The agent reads the current viewport, revises the same indicator, and adds a synchronized panel plotting volume divided by usual volume. The user can undo the revision or save the analysis for another symbol.

## Design goals

- **Full UI control.** Every user-facing workspace operation must have a typed command and observable state. This includes panel layout, chart selection, symbols, timeframes, viewport, overlays, annotations, indicator editing, save, restore, and undo. The agent can read the result of each action without interpreting screenshots or simulating clicks.
- **Shared control.** Manual interactions and agent actions use the same commands and permissions. Each change carries a workspace revision. If the user edits the workspace during a long calculation, the agent must reread the state before applying a conflicting change.
- **Indicators from intent.** The agent composes calculations from supported operators. Each indicator exposes its formula, inputs, parameters, lookback, and visual output. Users can revise it in conversation, edit it directly, or reuse it on another chart.
- **Reproducible analysis.** Save the indicator version, chart configuration, data source, and time range. Distinguish delayed, stale, incomplete, and unavailable data. Explain assumptions that affect the result.

## Web architecture

V1 separates the browser frontend from the backend service.

| Component | Responsibilities |
| --- | --- |
| Frontend | Render conversation, charts, panels, and indicator definitions. Translate user interactions into commands, display progress and errors, and reconcile the view with confirmed workspace state. |
| Backend | Run the agent, expose workspace tools, validate commands, persist workspace revisions, fetch and cache market data, and evaluate generated indicators. |
| Shared API | Define typed commands, state queries, snapshots, revisioned updates, and structured errors. Give panels and indicators stable IDs so follow-up requests can target existing objects. |

The backend owns the authoritative workspace state. The frontend can preview interactions locally for responsiveness. Both agent and browser submit changes through the same command handlers. A failed calculation leaves the last valid chart intact.

Generated indicators run in a restricted evaluator with bounded compute and memory. They can read approved market series and produce series or annotations. They cannot access credentials, files, the network, or a system shell.

## V1 scope

- US equities and cryptocurrencies, starting with current quotes, 15-minute candles, and daily candles. Prefer free data sources and show the provider and last update time.
- A conversational workspace with linked charts, custom indicators, annotations, and saved analyses.
- A complete prompt-to-chart workflow with manual editing and undo.

Native desktop clients, broker execution, automated trading, and a full strategy backtester are outside v1. Frameworks, storage engines, and model providers remain open.

## Acceptance checks

1. Complete the NVDA session above from an empty workspace using only prompts. Verify the plotted signals against a fixed dataset, including the first bar with sufficient history.
2. Zoom manually, then issue the follow-up prompt. Verify the viewport survives, the existing indicator changes once, and undo restores the previous layout and formula.
3. Save, reload, and apply the indicator to a 15-minute BTC chart. Show that rolling windows now count 15-minute bars and disclose insufficient history.
4. Submit an unsupported formula. Show the validation error and preserve the previous chart.
5. For every new workspace control, test that the equivalent agent command produces the same observable state as the manual interaction.
