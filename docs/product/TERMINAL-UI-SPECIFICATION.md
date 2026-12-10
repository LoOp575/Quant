# Terminal UI and Interaction Specification

## Design direction
Dense quantitative workstation, desktop-first but responsive on mobile. Information density should be high without hiding units, timestamps, or source provenance. Avoid decorative gauges that imply precision unsupported by the data.

## Global header
- Quant Terminal identity.
- Symbol search and selected instrument.
- Spot / Perpetual selector.
- Venue scope selector.
- Timeframe selector.
- Forecast horizon selector.
- Historical / Live mode.
- Data-health indicator.
- Last update timestamp.

Timeframe and forecast horizon are separate controls. For example, 15m candles do not imply a 15m forecast horizon.

## Desktop default layout
1. Header / instrument context.
2. Market strip: price, 24h volume, funding, OI, spread, realized volatility.
3. Main left column: final analysis state and engine matrix.
4. Main center: price chart and selected engine overlays.
5. Right rail: risk vetoes, data quality, cross-venue divergence.
6. Lower tabs: engine detail, liquidity/flow, probability lab, evaluation.

## Mobile layout
- Compact sticky instrument header.
- Summary state and data health first.
- Engine cards in a vertical list.
- Detail panels open as full-screen sheets/pages.
- Do not compress wide order-book tables into unreadable columns.

## Engine card states
- READY: result current and required inputs complete.
- PARTIAL: result exists with missing optional/partial inputs.
- STALE: result exceeds freshness policy.
- WAITING: engine is still calculating.
- INSUFFICIENT_DATA: required data absent.
- ERROR: execution failed.
- DISABLED: intentionally not invoked.

Show exact last-calculated timestamp and a short reason for every non-ready state.

## Charts
- Price chart with venue selector.
- Engine annotations must identify which engine generated them.
- Observed liquidation events and estimated liquidation zones use different visual treatments and labels.
- Cross-venue series must not be blended without an explicit aggregation method.
- Every overlay can be toggled independently.

## Accessibility and usability
- Keyboard-accessible symbol search and controls.
- Color is never the only direction/status cue; pair color with text/icon.
- Use consistent units: ms, bps, %, quote notional.
- Tooltips explain non-standard metrics.
- Display local time and UTC consistently, with timezone label.
