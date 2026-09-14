# Hi, I'm Abhiraj 👋

### Honours Computer Science @ [University of Waterloo](https://uwaterloo.ca/)

I build software around **trading, market microstructure, and real-time data**. Most of my projects start with a quantitative idea and end with me trying to make it fast enough, accurate enough, and robust enough to actually run.

---

## What I'm working on

### [mdbus](https://github.com/Erenius-Valoraen/mdbus) · Lock-free market-data bus

The part of a trading system that takes price updates off the wire and gets them to the strategy threads that act on them. It moves 64-byte messages between CPU cores without ever taking a lock, and the interesting part is not the average delivery time but the variation, because slow deliveries cluster around the moments when the market is actually moving and being late costs the most.

[![core-to-core latency](https://raw.githubusercontent.com/Erenius-Valoraen/mdbus/main/results/bus/environment.png)](https://github.com/Erenius-Valoraen/mdbus)

* **123 ns** median core-to-core on isolated cores, with over 99.5% of messages inside 200 ns, and a 5M-message run delivered with none lost, duplicated, reordered or corrupted
* Measured the same binary on two machine configurations to separate code from environment: the median moves only from 114 to 123 ns while **p99 improves 8x and p99.99 improves 33x**
* Isolation applied at runtime with a cgroup v2 cpuset partition and IRQ steering, so no reboot and no kernel command line change
* Coordinated-omission-correct latency, measured against a fixed arrival schedule rather than actual send time
* Timing instrument built and characterised first, since the obvious clock call costs a sixth of the thing being measured
* Concurrency verified under ThreadSanitizer rather than assumed from the code reading correctly

`C++20` · `lock-free` · `cache coherence` · `x86 rdtsc` · `cgroup v2` · `ThreadSanitizer`

### [Limit-order fill simulator](https://github.com/Erenius-Valoraen/Limit-OrderFill-Simulator) · Would my limit order have filled?

Simulating a market order is easy: walk the book and take liquidity. A limit order is not, because whether you fill depends entirely on your place in the queue at your price, and no exchange publishes that. Binance tells you there are 4.2 BTC resting at 67,000, never which of those orders is yours. This reconstructs the book from a live feed, estimates the hidden queue position from aggregated data, and corrects that estimate as trades and cancels arrive.

[![live paper trader](https://raw.githubusercontent.com/Erenius-Valoraen/Limit-OrderFill-Simulator/main/docs/media/demo.gif)](https://github.com/Erenius-Valoraen/Limit-OrderFill-Simulator)

* Joins at the back of the queue and burns through it as opposing trades print at your price
* Attributes cancels ahead of or behind you with a log-weighted probability, biased toward behind, because assuming otherwise drags every order to the front and makes every strategy look profitable
* Order-flow imbalance and Avellaneda–Stoikov market-making strategies on top
* Runs live against Binance or replays recorded history without lookahead bias

`Python` · `JavaScript` · `market microstructure` · `queue-position modelling`

### [volforge](https://github.com/Erenius-Valoraen/volforge) · Options backtesting engine

Most retail options backtesters are wrong in ways you cannot see from the outside. They fill at mid-price, leak future data into indicators, treat a four-leg spread as four unrelated orders, and ignore margin entirely, which puts short-premium returns off by an order of magnitude. volforge takes the opposite position: the engine is open so the assumptions behind a result are auditable, and if a backtest says a strategy made money you should be able to read exactly which fill, margin and causality rules produced that number.

* Look-ahead is **detected, not asserted**: strategies are replayed against progressively truncated sessions and the trades compared, resting on the fact that causal behaviour over [0, T] cannot depend on data after T
* Indicators are causal by construction, since a value cannot be read until its last input bar has closed, and the look-ahead detector is itself tested against two deliberately cheating strategies
* SPAN-style 16-scenario margin revaluation, so defined-risk spreads margin far below their legs
* Greeks and implied volatility priced off a forward recovered from the chain by put-call parity, needing no index feed at all
* Execution always runs at the finest resolution the data provides, regardless of the timeframe the strategy reasons in

`C++20` · `derivatives pricing` · `margin modelling` · `causality verification`

### [Implied-volatility surface viewer](https://github.com/Erenius-Valoraen/Implied-Volatility-Surface-Viewer)

An interactive 3D viewer that recovers implied volatility from intraday options prices with a hybrid Newton–Raphson and bisection solver, then animates the surface through the trading day alongside the underlying.

`Python` · `numerical methods` · `options pricing`

---

## Interests

**Market microstructure · options · numerical methods · low-latency systems · real-time data**

I mostly work in **C++, Python, JavaScript, and C#**, depending on what I'm building.
