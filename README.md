# Abhiraj Dutta

I'm a CS student at Waterloo, and I like making things fast and then proving it. Most of what I build sits where systems meets markets: GPU inference, lock-free C++, and the order-book and options tools a trading desk would actually use.

Looking for a **Summer 2027 co-op** (May–Aug). [LinkedIn](https://www.linkedin.com/in/dutta-abhiraj) · [Email](mailto:abhirajdutta7@gmail.com)

## Hackathons

I love hackathons: one weekend, a problem I haven't touched before, and a working demo by Sunday. I won three of them this fall, each in a completely different area.

**Hack the North 2026 · 1st of 56** in Dryft's Kernel Rush track (USD 2,000)<br>
Wrote an inference engine from scratch that decodes Qwen3-4B at 1,470.8 tok/s on one H100 (3.7x the 400 tok/s starter code, 3.7–6.4x HuggingFace Transformers) with bit-identical output. [kernel-rush-qwen →](https://github.com/Erenius-Valoraen/kernel-rush-qwen)

**Pivot Hacks 2026 · 1st place** at Waterloo Tech Week<br>
Trustify fact-checks statistical claims against official US government data *as it was published on the day the claim was made*, so it can tell "accurate at the time" from "wrong from the start". Python on Snowflake, with point-in-time, revision-aware queries. [CrowdSolution →](https://github.com/Erenius-Valoraen/CrowdSolution)

**Velocity × Stellar Blockchain Challenge 2026 · 1st of 50 teams** (CAD 5,000)<br>
RateRace is a marketplace where payout providers bid in real time on every cross-border transfer, so families get the best rate. Soroban escrow, provider deposits with penalties for late payouts, and on-chain rate checks against a price oracle. [RateRace →](https://github.com/jpranav0802/raterace)

I liked them enough to build [pred-market](https://github.com/Erenius-Valoraen/pred-market), a prediction market for hackathons.

## [kernel-rush-qwen](https://github.com/Erenius-Valoraen/kernel-rush-qwen)

Make Qwen3-4B decode faster on one H100 without changing a single output token. I started at 400 tok/s and finished at **1,470.8**:

```
     400  native Transformers
 → 1,013  custom Triton kernels
 → 1,064  FP8 matmuls
 → 1,280  self-trained draft head
 → 1,432  cross-workload cache
 → 1,471  tree speculative decoding
```

Then I benchmarked it against vLLM on the same GPU:

<a href="https://github.com/Erenius-Valoraen/kernel-rush-qwen">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kernel-rush-dark.svg">
  <img alt="Decode throughput in tokens/s. Batch 1: Transformers 47, vLLM 175, kernel-rush 302 (1.73x vLLM). Batch 4: 149, 623, 558 (0.90x). Batch 16: 682, 2,438, 4,181 (1.71x)." src="assets/kernel-rush-light.svg" width="100%">
</picture>
</a>

## Linux kernel

- **Merged for Linux 7.4:** speaker and mute-LED support for the HP Spectre x360 16 in the kernel's Realtek audio driver.
- **Submitted:** a fix for a use-after-free in the GFS2 filesystem found by Google's syzbot fuzzer. I reproduced the crash in a QEMU VM with KASAN and traced it to an unchecked block number read from a corrupted disk image.

[My patches on lore.kernel.org →](https://lore.kernel.org/all/?q=f%3Aabhirajdutta7)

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
[VisualML](https://github.com/Erenius-Valoraen/VisualML) (neural network from scratch, with live visualisations) · [Renderer](https://github.com/Erenius-Valoraen/Renderer) (OpenGL)

</td>
</tr>
</table>

## Stack

**Languages** C++20 · C · Python · TypeScript/JavaScript · Rust · Java · SQL · Bash · C#<br>
**GPU** Triton · CUDA · PyTorch<br>
**Systems** Linux perf tooling · cgroups · lock-free concurrency · ThreadSanitizer<br>
**Finance** options pricing · market microstructure · backtesting
