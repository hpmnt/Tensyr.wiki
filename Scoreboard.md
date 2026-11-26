# The scoreboard

Click **Scoreboard** at the top of the window (next to **Live**) to see the record for each stat of the machine you're looking at. On the **Overview**, the scoreboard covers all machines together.

![A machine's scoreboard](images/scoreboard.png)

Each tile shows the **top value** of the stat — for latency, the **worst** — what set it (a model, a GPU, or on the fleet board the machine and model) and when.

| Section | Records |
|---|---|
| **Throughput** | Peak generation tok/s (all models together), best single model, peak prompt tok/s, peak requests per second, best efficiency (tokens per joule) |
| **Load** | Most requests running at once, longest queue, fullest KV cache, most preemptions in 5 minutes |
| **Latency (worst)** | Slowest time to first token, slowest gap between tokens, slowest whole request (all p95) |
| **GPUs** | Hottest GPU, highest single-GPU power, highest total power, highest tensor-core activity |
| **Server** | Highest CPU use, highest memory use, hottest CPU, warmest inlet air, highest server power |
| **Uptime** | Longest stretch without any alert, last time a server couldn't be reached |

## Periods and reset

- **Today**, **This week** (from Monday) and **All time**, each kept separately.
- **Reset** clears every record on that board (it asks first). Other machines' boards are not affected.

## How a record is counted

- A value counts once it has held for **3 readings in a row** (the lowest of the last three), so a one-off spike doesn't set a record.
- A new record flashes with **New record** while you're looking at the board.
- Records are kept in Tensyr's background process — also while the window is minimized — and saved in `%APPDATA%\Tensyr\records.json`, so they survive restarts and updates.

![The fleet scoreboard on the Overview](images/scoreboard-fleet.png)
