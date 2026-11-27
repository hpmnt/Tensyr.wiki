Everything that changed in each version, newest first. Dates are when each version was built (2026).

Releases from 0.4.0 on are published at [hpmnt/Tensyr](https://github.com/hpmnt/Tensyr/releases). Earlier versions were private builds.

---

## November 27 — up to date and locked down

### 0.9.1
- **Fixed: the 15-minute peak on the Live tab could be higher than the scoreboard's record.** On a machine with several models, a one-second burst was counted once per model, so it looked like it had held for 3 readings. The peak now counts each polling round once, like the scoreboard, so the two agree. The scoreboard itself was right and keeps its records.

### 0.9.0
- **Electron 45**: Tensyr now runs on the current, supported version of Electron (it was on 33, which no longer gets security fixes), with the latest Chromium and Node.js security fixes.
- **Tighter security**: the dashboard runs in Chromium's sandbox and is served from a private `app://` address instead of local files. Links only open Tensyr's own help pages and issue tracker, the window can't be sent to another page, and the app refuses camera, microphone, location and download requests it never needs.
- **Harder to tamper with**: Tensyr can't be started as a plain Node.js program or debugged from the command line, and checks its own files on every start.
- All build tools are updated, and the dependency audit reports no known vulnerabilities. Nothing changes in how Tensyr looks or works.

## November 26 — more servers, more metrics, your layout

### 0.8.0
- **File browser**: on the **Server** tab, click the **Disks** card to look through the server's disks — a tab per disk, folders with sizes and dates, sorting, and **Folder sizes** to find what is filling a disk.
- It connects over **SFTP** with an SSH login added in Settings (a dedicated read-only user is recommended) and only looks: it can't change, delete or download anything. See [Connecting servers › File browser](Connecting-Servers#file-browser-ssh-read-only).

### 0.7.6
- A small release to check that updates install smoothly. Nothing else changed.

### 0.7.5
- **Fixed: the update window opened behind Settings.** It now appears on top of every page and window, so **Check now** in Settings shows the download and countdown straight away.

### 0.7.4
- **Large cards**: Generation, Prompt and GPU power are big cards across the top of a machine, as tall as a GPU card (on the Overview: Fleet generation and Fleet power).
- **Any card can be large**: in **Customize**, the **Large / Small** button on each tile switches it — on Live, the Overview, Server and the Scoreboard.
- **Cards fill the page**: every row of cards stretches to the full width of the window.

### 0.7.3
- **Peak tok/s over 15 minutes** under the live number on the Generation and Prompt tiles, on every model card and on the fleet tile — the highest rate that held for 3 readings in a row. Hover it to see when it was reached. The average still covers the last 5 minutes.

### 0.7.2
- **Customize now works on the Server and Scoreboard tabs too**: show, hide and drag the server tiles, the cooling panel, each server chart, and every scoreboard section and record tile. **Reset to default** puts all tabs back.

### 0.7.1
- **Server health has its own tab**: the switch at the top is now **Live · Server · Scoreboard**. The Server tab shows the machine's health, the cooling and power panel, and charts of CPU and memory, temperatures, server power, network and disk activity; on the Overview, a card per machine.
- **Live** is back to GPUs and models only. Alerts still show on every tab.

### 0.7.0
- **Server health** for each machine: CPU use and load, memory, every disk, disk and network traffic, CPU temperature and uptime from **node_exporter**.
- **Cooling and power from the server itself**, for any make: inlet and exhaust air, every fan, the power supplies and whole-server power, through the **IPMI exporter** or straight from the management controller over **Redfish** (Dell iDRAC, HPE iLO, Lenovo XClarity, Supermicro, Cisco and others). See [Connecting servers](Connecting-Servers#cooling-and-power-the-servers-management-controller-any-make).
- **New alerts** (CPU temperature, memory, disk, inlet air, hardware faults), **new scoreboard records** (CPU, memory, CPU temperature, inlet air, server power), and CPU / memory / inlet on the Overview cards.
- **Fixed: NVLink showed 0 GB/s.** The GPU exporter reports NVLink traffic in MB/s; Tensyr read it as bytes per second.

### 0.6.0
- **Scoreboard**: switch any machine (or the Overview) from **Live** to **Scoreboard** to see the record for each stat — peak tok/s, the best single model, the longest queue, the fullest KV cache, the worst latency, the hottest GPU, the highest power, the longest stretch without an alert and more — with what set it and when. See [The scoreboard](Scoreboard).
- Pick **Today**, **This week** or **All time**; **Reset** clears a board. A new record flashes when it's set.
- Records are kept in the background and saved, so they survive restarts and updates. A value counts once it has held for 3 readings.

### 0.5.0
- **One-click install**: the setup file installs Tensyr in a few seconds with no pages to click through, then opens it.
- **A welcome wizard** in Tensyr's own style on first start: welcome, the license agreement, then **look around with demo data** or **connect my servers** (which opens Settings). Run it again any time from **Settings › About & updates › Run setup again**.
- Copies installed before 0.5.0 update as usual and skip the wizard; the license was accepted in the installer.

### 0.4.2
- **A dark installer** in Tensyr's colours: a welcome page with the license agreement, the install folder, the progress bar and a last page with **Start Tensyr now**, with a dark title bar and buttons. Uninstalling is dark too.
- **The update window works like FabKeep's**: it shows while the new version downloads (with **Hide**), then counts down from 10 and restarts into the new version. **Restart now** does it straight away; **Later** installs it the next time you close Tensyr.

### 0.4.1
- **Fixed: Tensyr could open to an empty window** when a machine reported GPU power while its models were idle (0 tok/s). If anything ever goes wrong while drawing the dashboard again, Tensyr shows what happened with **Try again** instead of a blank window; monitoring and alerts keep running.
- **A start-up screen**, like our other apps, shows while Tensyr loads its settings and connects to your servers, then hands over to the finished dashboard.
- **The installer now matches FabKeep's**: the license agreement, the copyright, the license and third-party notices (`EULA.txt`, `THIRD-PARTY-NOTICES.txt`) in the installation folder, and a more reliable "is Tensyr still running?" check so silent updates can't hang.
- The logo uses the new colours.

### 0.4.0
- **Works with more LLM servers**: vLLM, SGLang, Hugging Face TGI, llama.cpp, Ollama and any OpenAI-compatible server (LM Studio, LocalAI …). Each model has a **Server type**; **Auto-detect** works it out from the URL, and **Test connection** says what it found. See [Connecting servers](Connecting-Servers).
- **Customize the dashboard**: click **Customize** to show or hide any tile, card section or chart, and drag them into the order you want. **Compact GPU cards** fits many GPUs on one screen; **Reset to default** puts everything back. See [Customizing the dashboard](Customizing-the-Dashboard).
- **New metrics**:
  - per model: inter-token latency (ITL), time waiting in the queue, average prompt and output length, preemptions, speculative-decoding acceptance, response time;
  - per GPU: tensor-core activity, PCIe traffic, and the reason a GPU is throttled;
  - **efficiency** in tokens per joule, with kWh per million tokens, per machine and for the fleet;
  - new charts for ITL, tensor activity, GPU temperature, prompt throughput, queue time and request lengths.
- **Hardware error alerts**: a new XID error, an uncorrectable ECC memory error or a row-remapping failure raises a critical alert. Throttling now alerts only for heat, hardware slowdown or a power brake — *power cap* alone is normal at full load.
- **New look**: cyan, teal, blue, steel and orange on the dark blue background. **Red now only means an alert**, whether warning or critical.
- **Averages are right through outages**: time a server can't be reached is left out of the average tok/s instead of repeating the last value, and the first reading after it comes back (or after Tensyr starts) is no longer counted as zero. Machine totals no longer keep a stale value from a model that stopped answering.
- **Updates like our other apps**: checks every hour and when the PC wakes, downloads in the background, then restarts into the new version after a 10-second countdown (or when you close Tensyr, if you choose **Later**). **What's new** shows after each update; click the version number to see it again.
- **Built-in help**: press **F1** or click **?**.
- **Settings › About & updates**: version, **Check now**, the online guide and **Report a problem**.
- Upgrading keeps your machines, models, API keys and thresholds; models get the server type **Auto-detect**.

## November 25 — machines, models and averages

### 0.3.1
- Generation and prompt tok/s show a time-weighted **average** over the last 5 minutes under the live number, on the machine tiles, every model card and the fleet tile.

### 0.3.0
- A **machine** has one GPU exporter and any number of **models**: the GPUs show once, with one card per model and charts with one line per model.
- Optional **API key** per model, stored encrypted with Windows DPAPI and only sent to that model's URL.
- Settings spots common URL mistakes and offers one-click fixes.

### 0.2.0
- An **Overview** of several servers, **alerts** with Windows notifications, and automatic updates.

### 0.1.0
- First version: a live GPU and vLLM dashboard for one inference server.
