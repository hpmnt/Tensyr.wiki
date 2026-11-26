# Getting started

## The welcome wizard

The first time Tensyr starts, a short wizard walks you through:

1. **Welcome** — what Tensyr does.
2. **License agreement** — read it (scroll to the end) and tick **I accept**. **Decline** closes Tensyr.
3. **Get started** — **Look around with demo data**, or **Connect my servers**, which opens Settings when you finish.
4. **Done** — a few tips.

You can run it again any time from **Settings › About & updates › Run setup again**.

![The welcome wizard](images/setup-welcome.png)

![The license agreement](images/setup-license.png)

![Demo data or your own servers](images/setup-start.png)

## Look around in demo mode

The first time Tensyr starts it is in **demo mode**: two simulated GPU servers with a few models each, including an Ollama box. Every couple of minutes a simulated server is overloaded — the queue grows, a GPU runs hot — so you can see alerts fire and clear. Nothing is sent anywhere.

## Add your own servers

1. Click **Settings** at the top right.
2. Untick **Demo mode**.
3. For each **machine** (a server with GPUs):
   - give it a name, and
   - optionally enter its **GPU exporter** URL — `http://<server>:9400/metrics` (see [Connecting servers](Connecting-Servers#gpu-stats-nvidia-dcgm-exporter)) — and press **Test GPU**.
4. For each **model** running on that machine (each model server on its own port), click **+ Add model** and fill in:
   - a **name** you'll recognise (e.g. *Large*, *Vision*, *Embedding*),
   - the **server type** — vLLM, SGLang, TGI, llama.cpp, Ollama, OpenAI-compatible, or **Auto-detect**,
   - the **URL**: the metrics page for vLLM, SGLang, TGI and llama.cpp (`…/metrics`), or the base URL for Ollama (`http://host:11434`) and OpenAI-compatible servers (`http://host:1234/v1`),
   - an **API key** only if something in front of the server requires one.
   Press **Test connection**: it says what it found (e.g. *OK — SGLang, 54 metrics*). With Auto-detect it offers to set the type it found.
   **+ Add model** copies the previous model's URL, so you only change the port.
5. **+ Add machine** for more servers, then **Save**.

![Settings: machines, models, server types and URLs](images/settings.png)

Settings spots common mistakes — a `/v1` URL where the metrics page is needed, a model on port 9400 (that's the GPU exporter), a GPU URL pointing at a model server — and offers one-click **Fix** buttons.

## The screen

- **Overview** (two or more machines): fleet totals — generation, requests, power, efficiency, GPUs — and a card per machine with its models, GPU stats and active alerts. Click a card to open the machine.
- **A machine:** tiles with the machine's totals, one card per GPU, one card per model, and charts. See [The dashboard](The-Dashboard) for what every number means.
- **The top bar:** a tab for each machine (with a red badge when it has alerts), the status pill (**LIVE**, **DEMO DATA**, **DEGRADED** when a server can't be reached, **STALE** when readings stopped), **Customize**, the **bell** for alerts, **Settings** and **?** for help.
- **The footer:** the version (click it for **What's new**) and the update status.

![A machine: totals, GPUs, models and charts](images/machine.png)

## Settings

**Settings** has four parts:

- **Machines & models** — your servers, as above, and demo mode.
- **Refresh** — how often Tensyr reads the servers: 250 ms to 5 seconds (1 second by default).
- **Alerts** — switch alerts and Windows notifications on or off, and set every threshold. **Send test alert** checks that notifications work. See [Alerts](Alerts).
- **About & updates** — the version, **Check now**, the online guide and **Report a problem**.

![Settings: alerts, and about & updates](images/settings-alerts.png)

## Keyboard

| Key | Does |
|---|---|
| **F1** | Opens or closes the help |
| **Esc** | Closes the help |
