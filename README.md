# Abhiraj Dutta

Honours Computer Science at the University of Waterloo. I build low-latency systems, GPU inference engines and market-microstructure tools, and I care most about measuring them honestly.

**Open to Summer 2027 co-op (May to August).**

**Hack the North 2026:** Dryft Kernel Rush track, 1st of 56 (USD 2,000)<br>
**Velocity × Stellar Blockchain Challenge 2026:** winner (CAD 5,000, team)

[LinkedIn](https://www.linkedin.com/in/dutta-abhiraj) · [Email](mailto:abhirajdutta7@gmail.com)

---

## Selected work

**[kernel-rush-qwen](https://github.com/Erenius-Valoraen/kernel-rush-qwen)** · Qwen3-4B decode engine on one H100<br>
1st of 56 at Hack the North. 1,470.8 tokens/s, 4–6x faster than HuggingFace Transformers and faster than vLLM at batch 1 and 16, with bit-identical greedy output. Custom Triton kernels, CUDA graphs, FP8 matmuls and tree speculative decoding with a self-trained draft head.

**[mdbus](https://github.com/Erenius-Valoraen/mdbus)** · Lock-free market-data bus in C++20<br>
123 ns median core-to-core on isolated cores. 5M messages with none lost, duplicated or reordered. Runtime core isolation cut p99 by 8x and p99.99 by 33x with the median barely moving. Verified under ThreadSanitizer.

**[volforge](https://github.com/Erenius-Valoraen/volforge)** · Options backtesting engine, C++ core with a Python strategy layer<br>
Look-ahead detected by replaying against truncated sessions, not asserted. SPAN-style 16-scenario margin. Greeks priced off a forward recovered by put-call parity.

**[limit-order-fill-simulator](https://github.com/Erenius-Valoraen/limit-order-fill-simulator)** · Would my limit order have filled?<br>
Rebuilds the book from live Binance L2 data and estimates hidden queue position as trades and cancels arrive. Runs order-flow-imbalance and Avellaneda–Stoikov strategies without lookahead.

**[Implied-volatility surface viewer](https://github.com/Erenius-Valoraen/Implied-Volatility-Surface-Viewer)** · Interactive 3D IV surface<br>
Hybrid Newton–Raphson and bisection solver, animated through the trading day.

**Also:** [CrowdSolution](https://github.com/Erenius-Valoraen/CrowdSolution) (PivotHacks 2026) · [pred-market](https://github.com/Erenius-Valoraen/pred-market) · [VisualML](https://github.com/Erenius-Valoraen/VisualML) (neural network from scratch)

## Stack

C++20 · Python · Triton · CUDA · JavaScript · C# · Linux performance tooling · options pricing and market microstructure
