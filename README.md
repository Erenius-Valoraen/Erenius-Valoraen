# Hi, I'm Abhiraj 👋

### Honours Computer Science @ [University of Waterloo](https://uwaterloo.ca/)

I build software around **trading, market microstructure, and real-time data**. Most of my projects start with a quantitative idea and end with me trying to make it fast enough, accurate enough, and robust enough to actually run.

---

## What I'm working on

### [mdbus](https://github.com/Erenius-Valoraen/mdbus) · Lock-free market-data bus

A low-latency message bus for moving market-data updates between CPU cores without locks.

**Highlights**

* **154 ns** median core-to-core latency
* **18M messages/second** throughput
* **5M messages** transferred without loss or corruption
* Measures the full latency distribution, not just the average
* Uses custom timing designed to keep measurement overhead below the event being measured

It moves 64-byte messages between cores and uses cache-line padding and lock-free synchronization to reduce contention.

`C++20` · `lock-free` · `cache coherence` · `x86 rdtsc` · `ThreadSanitizer`

### [Limit-order fill simulator](https://github.com/Erenius-Valoraen/Limit-OrderFill-Simulator)

A queue-aware execution simulator for testing passive trading strategies against historical market-by-price data.

**Highlights**

* Estimates an order's position in the queue
* Models fills from subsequent order flow
* Includes order-flow imbalance and Avellaneda–Stoikov market-making strategies
* Replays historical data without lookahead bias

`Python` · `market microstructure` · `execution modelling`

### [Implied-volatility surface viewer](https://github.com/Erenius-Valoraen/Implied-Volatility-Surface-Viewer)

An interactive 3D viewer for reconstructing implied-volatility surfaces from intraday options prices.

**Highlights**

* Reconstructs volatility surfaces from intraday options data
* Solves for implied volatility with a hybrid **Newton–Raphson / bisection** method
* Animates the surface throughout the trading day
* Displays the surface alongside the underlying asset

`Python` · `numerical methods` · `options pricing`

### [Project Nyx](https://github.com/Erenius-Valoraen/Project_Nyx)

A paper-trading terminal for index options using live broker data.

**Highlights**

* Streams real-time quotes
* Displays order-book depth metrics
* Simulates order execution
* Provides a keyboard-driven web interface

`Python` · `live market data` · `real-time systems`

---

## Interests

**Market microstructure · options · numerical methods · low-latency systems · real-time data**

I mostly work in **C++, Python, JavaScript, and C#**, depending on what I'm building.
