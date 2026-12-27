# Pratyush Patel

I study computer science at NYU with a minor in mathematics. I build C++ trading simulators and study how orders get filled.

**ICPC Regionals** · High Honor (2025, 2026)

**Indian Mathematical Olympiads** · Qualified through PRMO and competed in the Regional Mathematical Olympiad (RMO).

## Selected projects

- **[Limit order book and matching engine](https://github.com/Pratzz1202/limit-order-book-simulator)** · Three C++ implementations matched a Python model over 50,000 events. [Historical replay](https://github.com/Pratzz1202/limit-order-book-simulator/blob/main/docs/historical.md) reproduced displayed depth, but a [separate audit](https://github.com/Pratzz1202/limit-order-book-simulator/blob/main/docs/queues.md) found 30 fills that a simple FIFO model could not explain.
- **[Market data feed simulator](https://github.com/Pratzz1202/market-data-dissemination-simulator)** · In [72 paired TCP tests](https://github.com/Pratzz1202/market-data-dissemination-simulator/blob/main/docs/linux-recovery/README.md), merging updates cut traffic by a median of 54% but left a slow reader with an older book in 60 pairs.

## Merged contributions

- **[DuckDB](https://github.com/duckdb/duckdb/pull/23413)** · Fixed a query optimizer bug that could make two independent calls to `uuid()` return the same value.
- **[QuantLib](https://github.com/lballabio/QuantLib/pull/2628)** · Implemented Israel’s SHIR overnight rate index and tested its fixing calendar and day-count convention.
