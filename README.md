# GaugeCluster for NinjaTrader 8

A compact, display-only HUD instrument cluster for the NinjaTrader 8 price panel. Replaces cluttered sub-panels with a single draggable, auto-scaling cockpit card showing trend strength, directional dominance, momentum extremes, auto-calibrated tick volatility, and optional threshold alerts at a glance—calibrated out of the box to match **QuickCoverVetoTunedMAXPROFIT v2.3**.

## Gauges & Modules Included

* **ADX Speedometer (`0–80`) + Directional Vector:**
  * Color-coded semicircular arc: **Grey** (`0–20` Range/Chop), **Amber** (`20–25` Emerging), **Green** (`25–50` Trend), and **Red** (`50–80` Extreme).
  * Two customizable radial threshold markers aligned with `v2.3` handoffs: **`24`** (`MaxAdxForSweep`) and **`28`** (`AllowStrongTrendInLunch` override).
  * Dynamic regime labels (`RANGE / CHOP`, `EMERGING TREND`, `MOMENTUM`, `STRONG TREND`, `EXTREME TREND`).
  * **ADX Direction (`Show ADX Direction`, default ON):** Prefixes the active regime label (`ADX >= 20`) with `^` (green when `+DI > -DI`) or `v` (red when `-DI > +DI`).
* **`+DI / -DI` Tug-of-War Bar (`Show DI Tug-of-War`, default ON):**
  * Horizontal buyer/seller dominance split bar with a `50/50` center tick and live `+DI` vs. `-DI` readout beneath the ADX dial.
* **RSI Slider (`0–100`):**
  * Two-ended horizontal bar highlighting **Oversold** (`<= 35` in Cyan), **Neutral** (`35–65`), and **Overbought** (`>= 65` in Coral-Orange) to align with `SweepRsiExtremeLong/Short`, with a center `50` tick and high-contrast value marker.
* **EMA Trend Bias (`Show EMA Bias`, default OFF):**
  * Optional `^ BULL` / `v BEAR` readout comparing the last close against a configurable EMA (default `EMA(21)`).
* **ATR Tick Thermometer (Auto-Calibrated by Instrument):**
  * Vertical volatility column measured directly in instrument ticks (`ATR / TickSize`) with proportional color zones (`37%` and `63%` of scale max) and `LOCKED LOW` / `LOCKED HIGH` status warnings.
  * **Auto-Detect (`Instrument Preset = Auto`):** Automatically configures **`NQ / MNQ`** charts to a `0–260t` scale (`14t` floor / `220t` ceiling) and **`ES / MES`** charts to a `0–70t` scale (`9t` floor / `55t` ceiling), or choose **`Custom`** to define your own tick bounds (`0–1000t`).
* **Threshold Audio & Log Alerts (`Enable Alerts`, default OFF):**
  * Rising-edge alerts for **ADX Momentum** (`ADX >= ADX Low Marker`), **`+DI / -DI` Crossovers** (when `ADX >= 20`), **ATR Lock State Changes** (`LOCKED LOW`, `LOCKED HIGH`, or `UNLOCKED`), and **RSI Extremes** (`<= 35` or `>= 65`).
  * Draws a clickable **Bell Icon** in the top-left corner of the card when enabled so you can mute or unmute audio alerts on the fly without opening indicator properties.

## Key Features

* **Auto-Detected Instrument Presets (`ES/MES` & `NQ/MNQ`):** Automatically scales the ATR thermometer and lock thresholds to match micro/standard E-mini S&P or Nasdaq tick ranges (`v2.3` aligned), with full `Custom` override support.
* **Interactive Audio & Log Alerts:** Optional rising-edge alerts with customizable WAV sound, cooldown timer, visual flash, and a clickable mute/unmute bell icon directly on the card.
* **Full-Panel Drag-and-Drop Positioning:** Click and drag anywhere on the rounded card to reposition it anywhere inside the price panel (including above the `MiddleLeft` / `MiddleRight` centerline), clamped cleanly to panel borders.
* **Auto-Scaling + Manual Zoom:** Scales proportionally with your chart panel size (`0.40x–1.25x`) plus a manual **Size %** multiplier from `40%` to `300%`, with `NoWrap` DirectWrite text layouts so labels never split across lines at small scales.
* **Lightweight Direct2D / DirectWrite Rendering:** Caches its DirectWrite factory and `TextFormat` instances for zero-allocation text rendering on chart refreshes. Purely display-only (`Calculate.OnBarClose`, no plots, no order interaction).

## Installation

### Option A: Import NinjaScript Add-On (Recommended)
1. Download `GaugeCluster.zip` from the [Releases](../../releases) page.
2. In NinjaTrader 8 Control Center, go to **Tools -> Import -> NinjaScript Add-On...** and select `GaugeCluster.zip`.
3. Click **Yes** when prompted to include standard built-in system indicator dependencies (`@ADX`, `@DM`, `@RSI`, `@ATR`, `@EMA`, `@SMA`).
4. Open any chart, press **Ctrl+I** (Indicators), select **GaugeCluster**, and click **OK**.

### Option B: Manual `.cs` Install
1. Copy `GaugeCluster.cs` into `Documents\NinjaTrader 8\bin\Custom\Indicators\`.
2. Open the NinjaScript Editor in NinjaTrader 8 and press **F5** to compile.
3. Add **GaugeCluster** to your chart from the **Indicators** (`Ctrl+I`) window.

## Parameters

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Parameters** | `Instrument Preset` | `Auto` | `Auto` detects `ES/MES` (`9t–55t`, max `70t`) vs. `NQ/MNQ` (`14t–220t`, max `260t`); `Custom` uses manual ATR values. |
| **Parameters** | `ADX Period` | `14` | Lookback period for ADX and `+DI / -DI`. |
| **Parameters** | `ADX Low Marker` | `24` | Lower radial threshold tick on the ADX dial (`MaxAdxForSweep`; `0` to hide). |
| **Parameters** | `ADX High Marker` | `28` | Upper radial threshold tick on the ADX dial (`Lunch override`; `0` to hide). |
| **Parameters** | `RSI Period` | `7` | Lookback period for RSI. |
| **Parameters** | `RSI Smooth` | `3` | Smoothing period for RSI. |
| **Parameters** | `ATR Period` | `14` | Lookback period for ATR. |
| **Parameters** | `ATR Floor (Ticks)` | `9` | Minimum tick volatility line when `Instrument Preset` is `Custom` (`0` to hide). |
| **Parameters** | `ATR Ceiling (Ticks)` | `55` | Maximum tick volatility line when `Instrument Preset` is `Custom` (`0` to hide). |
| **Parameters** | `ATR Scale Max (Ticks)` | `70` | Top of the ATR thermometer scale when `Instrument Preset` is `Custom` (`10–1000`). |
| **Parameters** | `EMA Period` | `21` | EMA lookback used when `Show EMA Bias` is enabled. |
| **Direction** | `Show ADX Direction` | `true` | Prefix ADX regime label with `^` / `v` and green/red tint based on `+DI` vs. `-DI`. |
| **Direction** | `Show DI Tug-of-War` | `true` | Show `+DI` vs. `-DI` split bar and readout beneath the ADX dial. |
| **Direction** | `Show EMA Bias` | `false` | Show `^ BULL` / `v BEAR` readout comparing `Close` against the EMA. |
| **Alerts** | `Enable Alerts` | `false` | Master toggle for threshold alerts and the interactive card bell icon. |
| **Alerts** | `Alert on ADX Momentum` | `true` | Alert when ADX crosses above `ADX Low Marker`. |
| **Alerts** | `Alert on DI Crossover` | `true` | Alert when `+DI` and `-DI` flip dominance while `ADX >= 20`. |
| **Alerts** | `Alert on ATR Lock Change` | `true` | Alert when ATR enters or exits `LOCKED LOW` / `LOCKED HIGH`. |
| **Alerts** | `Alert on RSI Extreme` | `false` | Alert when RSI crosses into `<= 35` or `>= 65`. |
| **Alerts** | `Alert Cooldown (sec)` | `60` | Minimum seconds between consecutive alerts. |
| **Alerts** | `Alert Sound File` | `Alert1.wav` | WAV filename inside `NinjaTrader 8\sounds\`. |
| **Layout** | `Position` | `MiddleLeft` | Anchor corner or edge on the price panel. |
| **Layout** | `Offset X (px)` | `16` | Horizontal pixel offset from anchor (`-3000` to `3000`, auto-updates on drag). |
| **Layout** | `Offset Y (px)` | `16` | Vertical pixel offset from anchor (`-3000` to `3000`, auto-updates on drag). |
| **Layout** | `Size %` | `100` | Manual size multiplier (`40%` to `300%`). |
| **Layout** | `Background Opacity %` | `92` | Card background opacity (`0%` to `100%`). |

## Changelog (v1.6 – v1.12)

### v1.12 — QuickCoverVetoTunedMAXPROFIT v2.3 Threshold Alignment
* **Updated `ES / MES` Preset:** `ATR Floor = 9t` (Trend/Mom chop floor), `ATR Ceiling = 55t` (`profMaxAtrTicks`), `ATR Scale Max = 70t`.
* **Updated `NQ / MNQ` Preset:** `ATR Floor = 14t` (Trend/Mom chop floor), `ATR Ceiling = 220t` (`profMaxAtrTicks`), `ATR Scale Max = 260t`.
* **ADX & RSI Alignment:** Updated default ADX markers to **`24`** (`MaxAdxForSweep`) and **`28`** (`AllowStrongTrendInLunch` override), and shifted RSI visual/alert extreme bands to **`<= 35`** / **`>= 65`** (`SweepRsiExtremeLong/Short`).

### v1.11 — Instrument Auto-Detection & NQ/MNQ Calibration
* **Auto-Detect Instrument Presets:** Added `Instrument Preset` (`Auto`, `ES_MES`, `NQ_MNQ`, `Custom`) to detect `NQ`/`MNQ` vs. `ES`/`MES` automatically on chart load.
* **Proportional ATR Color Zones & Custom Max Scale:** Added `ATR Scale Max (Ticks)` (`10–1000`), widened `ATR Floor` and `ATR Ceiling` ranges to `0–1000`, and scaled the Green/Amber/Red thermometer bands proportionally (`37%` and `63%` of scale max).

### v1.10 — Full-Panel Dragging & Edge Clamping
* **Unrestricted Vertical & Horizontal Dragging:** Expanded `OffsetX` and `OffsetY` bounds to `[-3000, 3000]` so the cluster can be dragged above the `MiddleLeft` / `MiddleRight` centerline all the way to the top edge of the chart.
* **Automatic Price Panel Clamping:** Added boundary clamping inside `OnRender` and `OnChartMouseMove` so the card stops cleanly at all four borders of the price panel without sliding off-screen.

### v1.9 — Threshold Audio/Log Alerts & Interactive Mute Bell
* **Rising-Edge Alerts (`Alerts` Group, default OFF):** Added configurable audio and NinjaTrader Alerts Log triggers for **ADX Momentum**, **`+DI / -DI` Crossovers**, **ATR Lock State Changes**, and **RSI Extremes**.
* **Interactive Card Bell Icon:** Draws a clickable bell icon in the top-left corner of the card when `Enable Alerts` is active, allowing one-click muting/unmuting on the chart plus a visual flash when an alert fires.

### v1.8 — Directional Overlays (`+DI / -DI` & `EMA` Bias)
* **ADX Directional Vector (`Show ADX Direction`, default ON):** Prefixes the active ADX regime label (`ADX >= 20`) with `^` (green when `+DI > -DI`) or `v` (red when `-DI > +DI`).
* **`+DI / -DI` Tug-of-War Bar (`Show DI Tug-of-War`, default ON):** Added a horizontal buyer/seller dominance split bar with a `50/50` center divider and live `+DI` vs. `-DI` readout beneath the ADX dial.
* **Optional EMA Trend Bias (`Show EMA Bias`, default OFF):** Added a toggleable `^ BULL` / `v BEAR` readout comparing the last close against a configurable EMA (`EMA Period`, default `21`).

### v1.7 — Small-Scale Text Layout Fix
* **Disabled Multi-Line Wrapping:** Set `WordWrapping.NoWrap` on cached DirectWrite `TextFormat` instances and scaled text layout box widths proportionally so labels stay on a single line at low `Size %` settings.

## License

MIT License — free to use, modify, and share.
