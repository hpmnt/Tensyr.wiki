# FAQ and troubleshooting

## Connecting

**"connection refused (is it running / is the port open?)"**
Nothing is listening on that port, or a firewall blocks it. Check the server is running, the port is right, and the firewall lets your PC in (see [Connecting servers › Firewall](Connecting-Servers#firewall)). Ollama listens only on `127.0.0.1` unless `OLLAMA_HOST=0.0.0.0` is set.

**"connection timed out (firewall?)" / "host not found"**
The PC can't reach the server, or the name doesn't resolve. Try the IP address, or `ping` the server from your PC.

**"reached the server, but found no … metrics"**
The URL answered, but with something else. vLLM, SGLang, TGI and llama.cpp metrics are at **`/metrics`** — `/v1` is the chat API. If it says *found SGLang metrics instead — change the server type*, the type doesn't match: pick the right one, or **Auto-detect**.

**"reached the server, but could not recognise it"**
Auto-detect found no metrics page, Ollama or OpenAI-compatible model list. Check the URL, and for SGLang and llama.cpp make sure metrics are switched on (`--enable-metrics`, `--metrics`).

**"HTTP 401 — API key required" / "API key rejected"**
Something in front of the server wants an API key, or the saved key is wrong. Enter it in the model's **API key** field.

**"redirected to a different host — the API key is not sent there"**
The server sent Tensyr to another address. Tensyr never sends a key to a different host; enter the address it redirects to directly.

## Numbers

**tok/s shows "n/a" for a model.**
Ollama and plain OpenAI-compatible servers don't publish token counters, so Tensyr can't work out a rate. For llama.cpp, start `llama-server` with `--metrics`. Servers like vLLM, SGLang and TGI behind an OpenAI-compatible URL give full numbers when you point Tensyr at their `/metrics` page.

**Some values show "—".**
The server doesn't report that value (for example TGI has no KV-cache figure), or no request finished since the last reading. See [The dashboard](The-Dashboard).

**The average is lower than the live number.**
Idle time counts as zero in the average, by design. It's the average over the last 5 minutes (or since Tensyr started, as the label says), not the average while busy.

**GPU numbers change only every 30 seconds.**
dcgm-exporter refreshes every 30 s by default. Start it with `-c 1000`.

**Tensor activity, NVLink or PCIe show "n/a".**
They need DCGM's profiling metrics. Give the exporter a counters file that enables them — see [Connecting servers › Tensor activity, NVLink and PCIe](Connecting-Servers#tensor-activity-nvlink-and-pcie-profiling-metrics). Some GPUs (and GPUs shared with other profilers) don't support profiling metrics at all.

**Efficiency shows "needs GPU power and tok/s".**
Efficiency divides generation tok/s by the machine's GPU power, so the machine needs both a GPU exporter and at least one model that reports token rates.

**A GPU shows THROTTLED but no alert.**
Throttling only alerts after it lasts the sustain time (10 s by default).

## Alerts

**I don't get Windows notifications.**
Check **Settings › Alerts › Windows notifications** is ticked, press **Send test alert**, and check Windows **Settings › System › Notifications** (and Focus / Do not disturb). Warnings only notify while the Tensyr window isn't in front; criticals always do.

**An XID alert went away by itself.**
XID and ECC alerts stay up for 10 minutes after Tensyr sees the error, then resolve; the value stays on the GPU card until the GPU is reset. Check the server's driver log (`dmesg`) for details.

## Updates

**Tensyr doesn't update.**
It checks at start, every hour and after sleep. **Settings › About & updates › Check now** checks immediately and shows any error. Your PC must be able to reach github.com.

**Windows SmartScreen warns about the installer.**
The installer is new and not yet widely downloaded. Click **More info → Run anyway** — only for an installer from the official [Releases page](https://github.com/hpmnt/Tensyr/releases).

## Still stuck?

Open an issue on the **[issue tracker](https://github.com/hpmnt/Tensyr/issues/new/choose)** — see [Feedback and Security](Feedback-and-Security).
