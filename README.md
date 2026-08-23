# Hi, I'm Abhiraj 👋

Incoming Computer Science @ University of Waterloo. I work at the intersection of **mathematics and markets** - building trading systems, modelling volatility, and trying to understand what order books are actually doing.

Most of what I build comes from the same curiosity: markets generate enormous, messy, real-time data, and there's a surprising amount of math hiding in how prices move. I like writing the code that pins that math down.

---

## What I'm working on

### [mdbus](https://github.com/Erenius-Valoraen/mdbus) · a lock-free market-data bus

The part of a trading system that takes price updates off the wire and gets them to the strategy threads that act on them. It moves 64-byte messages between CPU cores without locks and measures how long that takes, with the attention on the slowest one message in ten thousand rather than the average, because the slow deliveries cluster around exactly the moments when the market is moving and being late is expensive.

Median 154 ns core to core at 18M messages/second, five million messages with none lost or corrupted. The timing instrument was built and characterised before anything was measured with it, which turned out to matter: the naive clock call costs a sixth of what is being measured.

`C++20` · `lock-free` · `cache coherence` · `x86 rdtsc` · `ThreadSanitizer`

[![latency by percentile](https://raw.githubusercontent.com/Erenius-Valoraen/mdbus/main/results/spsc_padded/percentiles.png)](https://github.com/Erenius-Valoraen/mdbus)

### [Limit-order fill simulator](https://github.com/Erenius-Valoraen/Limit-OrderFill-Simulator)

A queue-aware execution simulator that estimates where a resting order sits in the book from market-by-price data, so passive strategies can be tested under realistic fill assumptions. Includes order-flow-imbalance and Avellaneda–Stoikov market-making strategies and a lookahead-bias-free historical replay engine.

`Python` · `market microstructure` · `execution modelling`

### [Implied-volatility surface viewer](https://github.com/Erenius-Valoraen/Implied-Volatility-Surface-Viewer)

An interactive 3D viewer that recovers implied volatility from intraday options prices, using Black–Scholes inversion with a Newton–Raphson and bisection hybrid solver, and animates the surface through the trading day alongside the underlying.

`Python` · `numerical methods` · `options pricing`

### [Project Nyx](https://github.com/Erenius-Valoraen/Project_Nyx)

A paper-trading terminal for index options on live broker data, with real-time quotes, order-book depth metrics, a simulated trading engine, and a keyboard-driven web interface.

`Python` · `live market data` · `real-time systems`

---

## What I'm into

Market microstructure, numerical methods, real-time data systems, and the general project of making quantitative ideas run as actual software. Comfortable across **C++, Python, JavaScript, and C#**, picking whichever the problem wants.
