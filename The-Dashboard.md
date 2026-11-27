# The dashboard

## Overview

With two or more machines, Tensyr opens on the **Overview**: fleet totals across every machine, and one card per machine with its main numbers, a chip per model (red when that model can't be reached), a throughput sparkline and its active alerts. Click a card to open that machine.

![The Overview](images/overview.png)

| Tile | Shows |
|---|---|
| **Fleet generation** | Tokens generated per second by every model on every machine, with the 5-minute average |
| **Requests running** | Requests being worked on, and how many are waiting |
| **Fleet power** | GPU power of all machines together |
| **Fleet efficiency** | Tokens per joule for the whole fleet, and kWh per million tokens |
| **GPUs online** | GPUs, models and machines being watched |

## A machine

### Tiles

| Tile | Shows |
|---|---|
| **Generation** | Tokens generated per second by all models on the machine. **avg** is the time-weighted average over the last 5 minutes (see below). |
| **Prompt** | Prompt tokens read per second, with its average |
| **Requests** | Requests finished per second |
| **Running** | Requests being worked on, and how many are waiting in the queue |
| **Worst TTFT p95** | The slowest model's time to first token (95th percentile) |
| **Worst ITL p95** | The slowest model's inter-token latency (95th percentile) |
| **GPU power** | The machine's GPU power draw |
| **Efficiency** | Generation tok/s ÷ GPU power, in tokens per joule, with the average and kWh per million tokens |
| **Worst queue time** *(hidden by default)* | The longest p95 wait before a request starts |
| **Tensor activity** *(hidden by default)* | Average tensor-core activity across the GPUs |

### GPU cards

One card per GPU, with gauges for **utilization** and **temperature**, bars for **VRAM** and **power** (against the GPU's limit), and:

- **Tensor** — share of time the tensor cores were busy. GPU utilization only says *something* ran on the GPU; tensor activity says how hard the math units actually worked, so it's the truer measure for AI work.
- **SM clock / Mem clock**, **NVLink** and **PCIe** traffic, **HBM temp**.
- **THROTTLED** when the GPU slows its clocks because of heat, a hardware slowdown or a power brake, with the reason. *Power cap* alone is normal at full load and isn't flagged.
- A hardware fault — **XID** error code or **row-remap failure** — in the corner of the card.

The temperature gauge is teal when cool, orange from 70 °C, and **red only while that GPU has an alert**. **Compact GPU cards** (in Customize) shows the same as four bars.

![Model cards](images/models.png)

### Server health

With node_exporter and hardware sensors set up (see [Connecting servers](Connecting-Servers#server-health-node_exporter-cpu-memory-disks-network)), switch to **Server** at the top (**Live · Server · Scoreboard**) to see the machine's health. On the Overview, the Server tab shows a card per machine.

![Server health and cooling](images/server-health.png)

| | |
|---|---|
| **CPU** | Use across all cores, the number of cores and the 1-minute load |
| **Memory** | In use of the total (and swap, if any is used) |
| **Disks** | How full each disk is, and read / write traffic |
| **Network** | Receive ↓ and send ↑ traffic, and how long the server has been up |
| **CPU temperature** | The hottest core |
| **Inlet / exhaust air** | Air coming into and leaving the server. *Air warms by* is the difference: how much heat the cooling carries away. A rising inlet means the room is getting warm. |
| **Server power** | The whole server's draw, as the power supplies measure it |
| **Fans / power supplies** | Each fan's speed and each power supply's state and watts; a failed one turns red |

Click the **Disks** card to open the **file browser**: a tab per disk, folders with their size and date, sorting by name, size or date, **Folder sizes** to see what fills a disk, and **Hidden files**. It's read only. See [Connecting servers › File browser](Connecting-Servers#file-browser-ssh-read-only).

![The file browser](images/file-browser.png)

Below them, charts show **CPU and memory**, **temperatures**, **server power**, **network** and **disk activity** over time.

![The Server tab on the Overview](images/server-overview.png)

### Model cards

One card per model, with the server type (vLLM, SGLang …) and, when it differs from your name, the model the server reports.

| | |
|---|---|
| **Generation / Prompt** | tok/s now, with the 5-minute average |
| **Run / wait** | Requests running and waiting |
| **Requests** | Requests finished per second |
| **KV cache** | How full the model's memory for active requests is. Near 100% the server starts pausing (preempting) requests. |
| **TTFT p95** | Time to first token: 95% of recent requests got their first token within this time |
| **ITL p95** | Inter-token latency: the gap between tokens while an answer streams. High ITL feels like slow typing. |
| **E2E p95** | Total time for a whole request |
| **Queue p95** | How long requests waited before work started |
| **Prefix hit** | Share of prompt tokens served from the prefix cache (repeated system prompts and documents) |
| **Preempted** | Requests paused in the last 5 minutes because the KV cache was full |
| **Avg prompt / Avg output** | Average request and answer length, in tokens |
| **Spec. accept** | With speculative decoding: the share of draft tokens accepted (otherwise **Response** — how fast the server answered Tensyr) |

A value the server doesn't report shows **—**. A model that can't be reached shows the reason in red instead of numbers.

For **Ollama** and **OpenAI-compatible** servers the card lists the models **loaded** (Ollama: with VRAM, size, quantization and context) or **served**, the total VRAM and the response time.

### Charts

![Charts](images/charts.png)

| Chart | Shows |
|---|---|
| **Token throughput by model** | Generation tok/s, one line per model |
| **Time to first token by model** | TTFT p95 per model |
| **Request queue** | Running vs waiting, all models |
| **KV cache by model** | Percent full per model |
| **Inter-token latency by model** | ITL p95 per model |
| **Tensor-core activity** | Per GPU |
| **GPU utilization** | Per GPU |
| **GPU temperature** | Per GPU |
| **Power draw** | The machine's total, with VRAM in use |
| **Prompt throughput by model** *(hidden by default)* | Prompt tok/s per model |
| **Queue time by model** *(hidden by default)* | Queue p95 per model |
| **Average prompt and output length** *(hidden by default)* | Tokens per request |

Charts scroll continuously and show the last 2 minutes; tiles' sparklines show the last minute. Show, hide and reorder any of them with **Customize** — see [Customizing the dashboard](Customizing-the-Dashboard).

## The 15-minute peak

Under each tok/s number (machine tiles, model cards and the fleet tile), **peak** is the highest rate over the last 15 minutes that held for **3 readings in a row** — so a single one-second spike doesn't count. Hover it to see when it was reached. Just after Tensyr starts, the label shows how much time it covers so far.

On a machine or the fleet, a reading is one polling round of all its models together, the same as on the [scoreboard](Scoreboard), so the peak and the scoreboard's record agree.

Because of the 3-reading rule, a number that has just jumped can be a little higher than the peak for a moment, until it has held.

## How the averages work

The **avg** under tok/s is a **time-weighted average** over the recorded history — up to the last 5 minutes. The label says how much it covers (e.g. `41s` just after starting, then `5 min`).

- Each reading counts for the time until the next reading, so a change in the refresh interval doesn't skew it.
- **Idle time counts as zero**, so a quiet model's average is low by design.
- **Time a server couldn't be reached is left out** — the average doesn't repeat the last value through an outage, and the first reading after the server comes back isn't counted as zero.

Rates (tok/s, requests/s) come from the difference between two readings of the server's counters. After a restart of the server its counters start again from zero; that one reading shows zero instead of a negative spike.

## Percentiles

p50 and p95 are worked out from the change in the server's histograms between two readings — they describe the requests that finished **since the last reading**, not since the server started. With no finished requests in a reading, they keep their last value on charts and show **—** on cards until the next request.
