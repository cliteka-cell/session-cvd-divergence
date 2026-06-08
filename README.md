# Session CVD Divergence

A TradingView Pine Script v6 indicator pair that splits Cumulative Volume Delta into three independent session streams (Asian, London, New York) and automatically detects all four divergence types between price and order flow.

## Two-Script Setup

This indicator comes as a pair. Both scripts must be added to your chart together.

| Script | How to add | What it shows |
|---|---|---|
| `SessionCVD.pine` | Add to a new pane | CVD lines per session, divergence lines between CVD pivots |
| `SessionCVD_Labels.pine` | Add as overlay | Divergence lines between price pivots, labels on the main chart |

Keep the settings (session times, pivot length, colors) identical between both scripts.

## Why Session-Scoped CVD?

A standard CVD indicator runs continuously across the entire day. London's aggressive buying gets buried inside Asia's quiet accumulation, and by the time New York opens you are reading a blended signal with no session context.

This indicator resets CVD to zero at the open of each session. What you see is the net order flow within that session only, independent of what happened before.

## The Four Divergence Types

**Regular divergences (reversal signals, solid lines)**

| Label | Meaning |
|---|---|
| BD | Bullish Divergence: price makes a lower low, CVD makes a higher low. Selling pressure is drying up. |
| BrD | Bearish Divergence: price makes a higher high, CVD makes a lower high. Buying pressure is fading. |

**Hidden divergences (continuation signals, dashed lines)**

| Label | Meaning |
|---|---|
| hBD | Hidden Bullish Divergence: price makes a higher low, CVD makes a lower low. Uptrend intact beneath the surface. |
| hBrD | Hidden Bearish Divergence: price makes a lower high, CVD makes a higher high. Downtrend continuation despite apparent strength. |

Each signal draws a line between the two pivots that form the divergence - in the CVD pane between CVD pivot values, and on the main chart between price pivot values.

## Same-Session Constraint

Divergence is only detected between two pivots that belong to the same session. A CVD pivot from the Asian session and a pivot from the London session are never compared, as their CVD scales are incompatible since each resets independently. This eliminates a significant source of false signals present in most divergence tools.

## Delta Approximation

Each bar's volume delta is estimated using the close-position formula:

```
delta = V x ( 2 x (C - L) / (H - L) - 1 )
```

A bar closing at its high contributes its full volume as buying. A bar closing at its low contributes its full volume as selling. Everything between is proportional.

## Settings

| Setting | Description | Default |
|---|---|---|
| Asian open/close | UTC hour boundaries for the Asian session | 00 to 08 |
| London open/close | UTC hour boundaries for the London session | 08 to 16 |
| NY open/close | UTC hour boundaries for the NY session | 13 to 21 |
| Pivot Detection Bars | Sensitivity of pivot detection. Lower = more signals. | 3 |
| Regular divergence | Toggle regular (reversal) divergence lines | true |
| Hidden divergence | Toggle hidden (continuation) divergence lines | true |
| Session background | Subtle background shading per session | true |

## Recommended Timeframe

**15m to 4H.** A warning label appears if the indicator is applied to a daily or higher timeframe.

## How to use

Add the published indicators directly from TradingView, no copy-paste needed:

1. CVD pane: [Session CVD Divergence](https://www.tradingview.com/script/efgrb3ja-Session-CVD-Divergence/)
2. Chart overlay: [Session CVD Chart Labels](https://www.tradingview.com/script/E3noUsx0-Session-CVD-Chart-Labels/)
3. Add both, then match the settings between them.

The full source lives in this repo under the MPL 2.0 license if you want to read or fork it.

## License

Mozilla Public License 2.0
