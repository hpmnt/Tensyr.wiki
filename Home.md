# Tensyr

**Live GPU and LLM server monitoring for Windows.**

Tensyr shows what your GPU servers and the AI models running on them are doing, right now: tokens per second, how long people wait for an answer, how full the GPUs and the KV cache are, how much power it all draws — and an alert the moment something needs attention. It works with **vLLM, SGLang, Hugging Face TGI, llama.cpp, Ollama** and any **OpenAI-compatible** server, with GPU stats from NVIDIA's dcgm-exporter.

**[⬇ Download the latest version](https://github.com/hpmnt/Tensyr/releases/latest)** · [Installing Tensyr](Installing-Tensyr) · [Getting started](Getting-Started) · [Connecting servers](Connecting-Servers) · [Feature sheet](Feature-Sheet)

---

![Tensyr's machine dashboard: totals, four GPUs and the models running on them](images/machine.png)

## What Tensyr does

- **Every model server you run, on one screen** — vLLM, SGLang, TGI, llama.cpp, Ollama and OpenAI-compatible servers (LM Studio, LocalAI …). Pick the **server type** or let **Auto-detect** work it out. See [Connecting servers](Connecting-Servers).
- **Real time** — polls every 250 ms to 5 s (1 s by default) and animates smoothly between readings.
- **Machines and models** — a machine's GPUs show once, with one card per model and charts with one line per model. Several machines get an **Overview** with fleet totals.
- **Throughput that means something** — generation and prompt tok/s with a **time-weighted 5-minute average**, requests per second, and **efficiency** in tokens per joule (and kWh per million tokens).
- **Latency the way users feel it** — time to first token, inter-token latency, end-to-end time and time waiting in the queue.
- **Capacity** — running and waiting requests, KV-cache use, preemptions, prefix-cache hits, average prompt and output length, speculative-decoding acceptance.
- **GPUs in detail** — utilization and **tensor-core activity**, temperature (core and HBM), power, VRAM, clocks, NVLink and PCIe traffic, and **why** a GPU is throttled.
- **Alerts** — GPU temperature, throttling, **hardware errors (XID, ECC, row remapping)**, a growing queue, a full KV cache, slow first tokens, and servers that stop answering, with Windows notifications. **Red always means an alert, and nothing else.** See [Alerts](Alerts).
- **Scoreboard** — the record of each stat (latency: the worst) per machine and for the fleet, for today, this week and all time. See [The scoreboard](Scoreboard).
- **Your layout** — **Customize** shows or hides any tile, section or chart and lets you drag them into your own order. See [Customizing the dashboard](Customizing-the-Dashboard).
- **Safe with API keys** — optional per model, encrypted with Windows (DPAPI), only ever sent to that model's own URL.
- **Demo mode** — simulated servers (with overloads and alerts) so you can explore before connecting anything.
- **Updates itself** — checks every hour, installs with a 10-second countdown, and shows **what's new** afterwards.

![The Overview: fleet totals and a card for each machine](images/overview.png)

## Your data stays with you

Tensyr only **reads** the metrics pages of the servers you add. It has no server of its own, needs no account, and sends nothing anywhere; the only other address it contacts is GitHub, to look for updates. See [Privacy](https://github.com/hpmnt/Tensyr/blob/main/PRIVACY.md).

## Pages

- [Feature sheet](Feature-Sheet) — every feature on one page, to print or share
- [Installing Tensyr](Installing-Tensyr) — requirements, installing, updates, uninstalling
- [Getting started](Getting-Started) — the first run and the basics
- [Connecting servers](Connecting-Servers) — dcgm-exporter and every supported model server, step by step
- [The dashboard](The-Dashboard) — what every number means
- [The scoreboard](Scoreboard) — the top value of each stat, per machine and for the fleet
- [Customizing the dashboard](Customizing-the-Dashboard)
- [Alerts](Alerts)
- [FAQ and troubleshooting](FAQ-and-Troubleshooting)
- [Feedback and Security](Feedback-and-Security) — bug reports, ideas and reporting vulnerabilities
- [Release history](Release-History) — everything that changed in each version

## The full user guide is built in

Press **F1** anywhere in Tensyr, or click **?** at the top right, to open the user guide.

---

Tensyr is free, closed-source software, provided under its End User License Agreement (shown during installation).
