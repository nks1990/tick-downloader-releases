# Tick Downloader

A small Windows app that downloads historical tick data from Dukascopy and saves it as CSV:
ticks (one file per day) or OHLC bars (M1 to D1, Bid / Ask / Mid), with or without volume,
in the time zone you choose.

**[Download the latest version](https://github.com/nks1990/tick-downloader-releases/releases/latest)**
(the file ending in `setup.exe`)

Run the setup: it installs for your user only, no administrator rights needed. Windows 10/11
(needs the WebView2 runtime, which Windows 11 already has). The app updates itself: when a new
version is out it shows **Update now**.

## How it works

1. **+ Add data**: pick one or more of the 1,490 instruments (forex, metals, indices, crypto,
   commodities, bonds, ETFs, stocks), choose the period, press **Download**. The data is kept
   in a compact local library, so nothing is downloaded twice.
2. **Update all** brings every instrument in the library up to date.
3. **Export…** writes CSV files from the library, with no download: ticks or OHLC bars,
   volume on or off, UTC, a fixed offset (UTC−12 … UTC+14) or a broker-style zone that
   follows daylight saving time.

Tick files are `time,bid,ask,bid_volume,ask_volume`; bar files are
`time,open,high,low,close,volume`.

## Good to know

- **Windows SmartScreen**: the file is not code-signed, so Windows may show "Windows protected
  your PC". Choose *More info* → *Run anyway*. You can check the file against the SHA-256
  published with each release.
- **Speed**: recent data downloads in seconds; years of old data take longer because
  Dukascopy limits how fast it can be requested (roughly 40 minutes per instrument-year in
  the worst case).
- **Data**: Dukascopy. This tool is unofficial: not affiliated with, endorsed by or supported
  by Dukascopy. The data is for personal use; respect Dukascopy's Terms of Use.
- Provided as is, without warranty (MIT licence).
