# TradingView Charts

A comprehensive reference of all TradingView chart types with embed code and descriptions.

---

## Table of Contents

1. [Candlestick Chart](#1-candlestick-chart)
2. [Bar Chart (OHLC)](#2-bar-chart-ohlc)
3. [Line Chart](#3-line-chart)
4. [Area Chart](#4-area-chart)
5. [Heikin Ashi Chart](#5-heikin-ashi-chart)
6. [Hollow Candles Chart](#6-hollow-candles-chart)
7. [Baseline Chart](#7-baseline-chart)
8. [Hi-Lo Chart](#8-hi-lo-chart)
9. [Renko Chart](#9-renko-chart)
10. [Kagi Chart](#10-kagi-chart)
11. [Line Break Chart](#11-line-break-chart)
12. [Point & Figure Chart](#12-point--figure-chart)
13. [Range Chart](#13-range-chart)
14. [Column Chart](#14-column-chart)
15. [Step Line Chart](#15-step-line-chart)

---

## 1. Candlestick Chart

**Description:** The most popular chart type for technical analysis. Each candle shows the open, high, low, and close (OHLC) prices for a given period. Bullish candles (close > open) are typically green; bearish candles (close < open) are typically red.

**Best for:** Day traders and swing traders who need to see price action and patterns (e.g., doji, engulfing, hammer).

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_candlestick"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "1",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_candlestick"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 2. Bar Chart (OHLC)

**Description:** Displays the same OHLC data as a candlestick chart, but using vertical bars with horizontal tick marks. The left tick indicates the open price and the right tick indicates the close price.

**Best for:** Traders who prefer a less cluttered view than candlesticks while still seeing all four price points.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_bar"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "0",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_bar"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 3. Line Chart

**Description:** Connects closing prices with a continuous line. The simplest chart type and the easiest to read at a glance. Shows the overall trend but omits open, high, and low data.

**Best for:** Long-term investors tracking price trends, or when comparing multiple assets on the same chart.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_line"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "2",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_line"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 4. Area Chart

**Description:** Similar to the line chart but with the area below the line shaded. Provides a more visual representation of the overall price trend and magnitude of price moves.

**Best for:** Long-term portfolio overviews and presentations; highlights the cumulative growth or decline of an asset.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_area"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "3",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_area"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 5. Heikin Ashi Chart

**Description:** A modified candlestick chart that uses averaged price values to smooth out noise and make trends easier to identify. Heikin Ashi candles use the formula:
- HA Close = (Open + High + Low + Close) / 4
- HA Open = (Previous HA Open + Previous HA Close) / 2

**Best for:** Trend-following strategies; reduces false signals compared to regular candlesticks.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_heikin_ashi"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "8",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_heikin_ashi"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 6. Hollow Candles Chart

**Description:** A hybrid of bar and candlestick charts. Candles are filled (solid) when the close is lower than the previous close, and hollow (unfilled) when the close is higher than the previous close. The candle body color indicates direction relative to the previous close rather than the current open.

**Best for:** Traders who want candlestick patterns but with an extra visual cue about whether the price closed higher or lower than the previous period.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_hollow"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "9",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_hollow"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 7. Baseline Chart

**Description:** Displays price relative to a user-defined baseline value. Price above the baseline is shaded green; price below is shaded red. Helps visualize performance relative to a specific reference point.

**Best for:** Comparing current performance against a benchmark or starting value; suitable for long-term trend analysis.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_baseline"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "10",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_baseline"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 8. Hi-Lo Chart

**Description:** Plots only the high and low prices for each period as a vertical bar, without indicating the open or close. This gives a clean view of price range and volatility.

**Best for:** Analyzing price volatility and range over time without the clutter of open/close markers.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_hilo"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "12",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_hilo"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 9. Renko Chart

**Description:** A non-time-based chart that uses fixed-size bricks to represent price movements. A new brick is only drawn when price moves a set amount (the "brick size"), filtering out smaller fluctuations and time entirely.

**Best for:** Identifying strong trends and support/resistance levels while eliminating time-based noise.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_renko"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "4",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_renko"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 10. Kagi Chart

**Description:** A non-time-based chart that uses a series of vertical lines and horizontal connectors to track price changes. The line direction reverses only when price changes by a defined reversal amount. Line thickness changes based on whether price is above or below the previous significant high/low.

**Best for:** Identifying trend reversals and supply/demand levels independently of time.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_kagi"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "5",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_kagi"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 11. Line Break Chart

**Description:** A non-time-based chart consisting of a series of rising and falling lines (or "bricks"). A new line is drawn if price exceeds the high or low of the previous N lines (typically 3). The chart only reverses when price breaks above or below a set number of prior lines.

**Best for:** Confirming trend strength and identifying breakout points without time-based noise.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_linebreak"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "7",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_linebreak"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 12. Point & Figure Chart

**Description:** A non-time-based chart that uses columns of X's and O's to represent rising and falling prices respectively. It only records price movements that exceed a defined box size, completely ignoring time. Reversals occur when price changes direction by a multiple of the box size.

**Best for:** Identifying support/resistance levels, trend lines, and price targets free from time-related noise.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_pnf"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "6",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_pnf"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 13. Range Chart

**Description:** A non-time-based chart where each bar represents a fixed price range. A new bar is only created when the price has moved a specified amount from the bar's open. Each bar has the same high-to-low range, making it easy to see consistent price movements.

**Best for:** Scalpers and short-term traders who want to focus on consistent price increments rather than time intervals.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_range"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "13",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_range"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 14. Column Chart

**Description:** Displays data as vertical bars (columns), typically used for volume or other oscillating indicators. Each bar's height corresponds to the value at that point in time.

**Best for:** Visualizing volume data, comparing values across different time periods, or displaying oscillator data.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_column"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "17",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_column"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## 15. Step Line Chart

**Description:** A variation of the line chart where price moves in discrete steps rather than diagonal lines. The line only moves horizontally until a new price is recorded, then it steps up or down vertically. This makes it easy to see exactly when price changes occurred.

**Best for:** Displaying tick data, interest rate changes, or any data that holds a value until a specific event changes it.

**Embed Code:**
```html
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_stepline"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget({
    "width": 980,
    "height": 610,
    "symbol": "NASDAQ:AAPL",
    "interval": "D",
    "timezone": "Etc/UTC",
    "theme": "light",
    "style": "16",
    "locale": "en",
    "toolbar_bg": "#f1f3f6",
    "enable_publishing": false,
    "allow_symbol_change": true,
    "container_id": "tradingview_stepline"
  });
  </script>
</div>
<!-- TradingView Widget END -->
```

---

## Chart Style Reference

| Style ID | Chart Type         |
|----------|--------------------|
| 0        | Bar (OHLC)         |
| 1        | Candlestick        |
| 2        | Line               |
| 3        | Area               |
| 4        | Renko              |
| 5        | Kagi               |
| 6        | Point & Figure     |
| 7        | Line Break         |
| 8        | Heikin Ashi        |
| 9        | Hollow Candles     |
| 10       | Baseline           |
| 12       | Hi-Lo              |
| 13       | Range              |
| 16       | Step Line          |
| 17       | Column             |

---

## Resources

- [TradingView Official Documentation](https://www.tradingview.com/widget/)
- [TradingView Widget Builder](https://www.tradingview.com/widget-wizard/en/)
- [TradingView Pine Script Reference](https://www.tradingview.com/pine-script-docs/)
