<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Abhiraj Dutta. Low-latency C++, GPU inference, market microstructure. 1st of 56 at Hack the North 2026; 1,470.8 tokens/s Qwen3-4B decode on one H100; 123 ns median core-to-core; 33x lower p99.99 latency." src="assets/header-light.svg" width="100%">
</picture>

**[LinkedIn](https://www.linkedin.com/in/dutta-abhiraj)** &nbsp;·&nbsp; **[Email](mailto:abhirajdutta7@gmail.com)**

| Award | Result | Prize |
| :-- | :-- | --: |
| **Hack the North 2026** · Dryft Kernel Rush track | **1st of 56** (individual) | USD 2,000 |
| **Velocity × Stellar Blockchain Challenge 2026** · [RateRace](https://github.com/jpranav0802/raterace) | **Winner** (team of 3) | CAD 5,000 |

## Featured: [kernel-rush-qwen](https://github.com/Erenius-Valoraen/kernel-rush-qwen)

A from-scratch Qwen3-4B decode engine on one H100 that won its track at Hack the North. It took the starter's 400 tokens/s to **1,470.8 tokens/s** without changing a single output token, and it beats vLLM at batch 1 and 16.

<a href="https://github.com/Erenius-Valoraen/kernel-rush-qwen"><img src="https://raw.githubusercontent.com/Erenius-Valoraen/kernel-rush-qwen/main/assets/progression.png" alt="Throughput by stage: native Transformers 400, Triton kernels 1013, FP8 1064, draft head 1280, cross-workload cache 1432, tree speculation 1471 tokens/s" width="100%"></a>

`Triton` `CUDA graphs` `FP8 matmuls` `tree speculative decoding` `self-trained draft head` · 4–6x faster than HuggingFace Transformers, bit-identical greedy output

## Systems and trading

<table>
<tr>
<td width="50%" valign="top">

### [mdbus](https://github.com/Erenius-Valoraen/mdbus)
Lock-free market-data bus in C++20.

<a href="https://github.com/Erenius-Valoraen/mdbus"><img src="https://raw.githubusercontent.com/Erenius-Valoraen/mdbus/main/results/bus/environment.png" alt="Same code on two machine configurations: isolation cuts p99 by 8x, p99.9 by 10x and p99.99 by 33x" width="100%"></a>

- **123 ns** median core-to-core on isolated cores
- 5M messages, none lost, duplicated or reordered
- Runtime isolation (cgroup v2, IRQ steering) cut **p99 by 8x** and **p99.99 by 33x**
- Coordinated-omission-correct timing; verified under ThreadSanitizer

</td>
<td width="50%" valign="top">

### [limit-order-fill-simulator](https://github.com/Erenius-Valoraen/limit-order-fill-simulator)
Would my limit order have filled?

<a href="https://github.com/Erenius-Valoraen/limit-order-fill-simulator"><img src="https://raw.githubusercontent.com/Erenius-Valoraen/limit-order-fill-simulator/main/docs/media/demo.gif" alt="Live paper trader running on Binance L2 data" width="100%"></a>

- Rebuilds the book from **live Binance L2** data
- Estimates hidden queue position as trades and cancels arrive
- Order-flow-imbalance and **Avellaneda–Stoikov** market making
- Live or replayed, with no lookahead

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [volforge](https://github.com/Erenius-Valoraen/volforge)
Options backtesting engine: C++ core, Python strategy layer.

- Look-ahead **detected, not asserted**: strategies replayed against truncated sessions
- Indicator causality checked automatically, guarded by two deliberately cheating strategies
- SPAN-style 16-scenario margin, so spreads margin below their legs
- Greeks priced off a forward recovered by put-call parity

</td>
<td width="50%" valign="top">

### [Implied-volatility surface viewer](https://github.com/Erenius-Valoraen/Implied-Volatility-Surface-Viewer)
Interactive 3D IV surface from intraday options prices.

- Black–Scholes inverted with a hybrid **Newton–Raphson / bisection** solver
- Surface animated through the trading day beside the underlying

### Also
[RateRace](https://github.com/jpranav0802/raterace) (Velocity × Stellar winner: payout providers bid on every remittance, funds held in Soroban escrow) · [CrowdSolution](https://github.com/Erenius-Valoraen/CrowdSolution) (PivotHacks 2026) · [pred-market](https://github.com/Erenius-Valoraen/pred-market) · [VisualML](https://github.com/Erenius-Valoraen/VisualML) (neural network from scratch, with live visualisations) · [Renderer](https://github.com/Erenius-Valoraen/Renderer) (OpenGL)

</td>
</tr>
</table>

## Stack

**Languages** C++20 · Python · C · JavaScript/TypeScript · C#<br>
**GPU** Triton · CUDA · PyTorch<br>
**Systems** Linux perf tooling · cgroups · lock-free concurrency · ThreadSanitizer<br>
**Finance** options pricing · market microstructure · backtesting
