# Auric

A gold and commodities trading desk in one web page: market list, live price, daily
candlestick chart, market statistics, technical indicators and a demo order ticket.

- Prices come from the Financial Modeling Prep API (`/stable/quote` and
  `/stable/historical-price-eod/full`).
- Gold and the other metals are futures prices (for example `GCUSD`), not spot.
- Trading is simulated. The demo account lives in the visitor's browser and nothing
  is sent to a broker.

## Live prices

The page needs an FMP API key. Either type it into the page (it is saved only in that
browser), or put it in `config.js` so every visitor gets live prices. `config.js` is
public, so a key saved there can be read and used by anyone.

The open instrument refreshes every 30 seconds; the others take turns.
