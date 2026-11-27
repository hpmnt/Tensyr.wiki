# Connecting servers

Tensyr reads two kinds of servers:

- one **GPU exporter** per machine — NVIDIA's **dcgm-exporter** — for GPU temperature, power, memory, utilization and hardware errors, shared by every model on that machine, and
- one **model server** per model — vLLM, SGLang, TGI, llama.cpp, Ollama or any OpenAI-compatible server — for tokens per second, requests, latency and cache.

Both are optional: a machine without a GPU exporter shows its models only, and a machine without models shows its GPUs only.

## At a glance

| Server | Server type | URL to enter | What Tensyr shows |
|---|---|---|---|
| **vLLM** | vLLM | `http://host:8000/metrics` | Everything: tok/s, requests, running/waiting, KV cache, preemptions, prefix hits, TTFT, ITL, E2E, queue time, prompt/output length, speculative decoding |
| **SGLang** | SGLang | `http://host:30000/metrics` | tok/s, requests, running/waiting, KV cache, cache hits, TTFT, ITL, E2E, queue time |
| **TGI** (Hugging Face Text Generation Inference) | TGI | `http://host:8080/metrics` | tok/s, requests, batch size, queue, ITL, E2E, queue time, prompt/output length |
| **llama.cpp** (`llama-server`) | llama.cpp | `http://host:8080/metrics` | tok/s, busy and deferred requests, KV cache (older builds) |
| **Ollama** | Ollama | `http://host:11434` | Models loaded in memory, their VRAM, size and quantization, response time |
| **OpenAI-compatible** (LM Studio, LocalAI, …) | OpenAI-compatible | `http://host:1234/v1` | The models it serves, response time |
| **NVIDIA dcgm-exporter** | (machine's GPU exporter) | `http://host:9400/metrics` | Every GPU stat and hardware error |
| **node_exporter** | (machine's server health) | `http://host:9100/metrics` | CPU, memory, disks, network, CPU temperature, uptime |
| **IPMI exporter** or **Redfish** | (machine's hardware sensors) | `http://host:9290/metrics` or `https://bmc-address` | Inlet / exhaust air, fans, power supplies, server power, hardware faults |

**Auto-detect** tries the URL you typed, then the usual places (`/metrics`, Ollama's `/api/ps`, `/v1/models`), and remembers what it found. **Test connection** tells you which type it detected and offers to set it.

Ollama and plain OpenAI-compatible servers don't publish token counters, so for them tok/s and latency show **n/a**. If you run vLLM, SGLang or TGI behind an OpenAI-compatible URL, point Tensyr at the server's `/metrics` page instead to get everything.

## GPU stats: NVIDIA dcgm-exporter

Run the exporter once on each GPU server (Docker shown; it needs the NVIDIA Container Toolkit). **Use `-c 1000`**: the exporter's default refresh is 30 seconds, which is not real time.

```bash
docker run -d --gpus all --restart unless-stopped --cap-add SYS_ADMIN \
  -p 9400:9400 --name dcgm-exporter \
  nvcr.io/nvidia/k8s/dcgm-exporter:latest -c 1000
```

In Tensyr, enter `http://<server>:9400/metrics` as the machine's **GPU exporter** and press **Test GPU**. It says how many GPUs it found, and whether profiling metrics are available.

### Tensor activity, NVLink and PCIe (profiling metrics)

These come from DCGM's profiling fields (`DCGM_FI_PROF_*`). Depending on the exporter version some are commented out in its built-in `default-counters.csv`; without them those fields show **n/a**. To enable everything Tensyr reads, save this as `tensyr-counters.csv` on the server:

```csv
# Format: DCGM field, Prometheus type, help text
DCGM_FI_DEV_GPU_UTIL, gauge, GPU utilization (%).
DCGM_FI_DEV_MEM_COPY_UTIL, gauge, Memory utilization (%).
DCGM_FI_DEV_FB_USED, gauge, Framebuffer memory used (MiB).
DCGM_FI_DEV_FB_FREE, gauge, Framebuffer memory free (MiB).
DCGM_FI_DEV_GPU_TEMP, gauge, GPU temperature (C).
DCGM_FI_DEV_MEMORY_TEMP, gauge, Memory temperature (C).
DCGM_FI_DEV_POWER_USAGE, gauge, Power draw (W).
DCGM_FI_DEV_POWER_MGMT_LIMIT, gauge, Power limit (W).
DCGM_FI_DEV_SM_CLOCK, gauge, SM clock (MHz).
DCGM_FI_DEV_MEM_CLOCK, gauge, Memory clock (MHz).
DCGM_FI_DEV_CLOCK_THROTTLE_REASONS, gauge, Clock throttle reasons (bitmask).
DCGM_FI_DEV_XID_ERRORS, gauge, Last XID error code.
DCGM_FI_DEV_ECC_DBE_VOL_TOTAL, counter, Uncorrectable ECC errors since boot.
DCGM_FI_DEV_ROW_REMAP_FAILURE, gauge, Row remapping failure.
DCGM_FI_PROF_PIPE_TENSOR_ACTIVE, gauge, Ratio of cycles the tensor pipe is active.
DCGM_FI_PROF_SM_ACTIVE, gauge, Ratio of cycles an SM has a warp assigned.
DCGM_FI_PROF_DRAM_ACTIVE, gauge, Ratio of cycles the memory interface is active.
DCGM_FI_PROF_PCIE_TX_BYTES, gauge, PCIe bytes transmitted per second.
DCGM_FI_PROF_PCIE_RX_BYTES, gauge, PCIe bytes received per second.
DCGM_FI_PROF_NVLINK_TX_BYTES, gauge, NVLink bytes transmitted per second.
DCGM_FI_PROF_NVLINK_RX_BYTES, gauge, NVLink bytes received per second.
```

and start the exporter with it:

```bash
docker run -d --gpus all --restart unless-stopped --cap-add SYS_ADMIN \
  -p 9400:9400 --name dcgm-exporter \
  -v $PWD/tensyr-counters.csv:/etc/dcgm-exporter/tensyr-counters.csv \
  nvcr.io/nvidia/k8s/dcgm-exporter:latest -c 1000 -f /etc/dcgm-exporter/tensyr-counters.csv
```

## Server health: node_exporter (CPU, memory, disks, network)

Prometheus **node_exporter** reports the operating system. Run it once on each server:

```bash
docker run -d --net=host --pid=host --restart unless-stopped --name node-exporter \
  -v "/:/host:ro,rslave" quay.io/prometheus/node-exporter:latest --path.rootfs=/host
```

In Tensyr, enter `http://<server>:9100/metrics` as the machine's **Server health** URL and press **Test server health**. It shows CPU use and load, memory, each disk, disk and network traffic, the CPU temperature (from the motherboard's sensors) and uptime.

## Cooling and power: the server's management controller (any make)

Inlet and exhaust air, fans, power supplies and whole-server power come from the server's **management controller** (BMC) — iDRAC on Dell, iLO on HPE, XClarity Controller on Lenovo, the BMC on Supermicro, Gigabyte and ASRock Rack, CIMC on Cisco. Choose one of two ways under **Hardware sensors**:

### Redfish (no install on the server)

Redfish is the standard web API every current controller speaks. Tensyr asks the controller directly.

1. On the controller, create a **read-only** account for Tensyr:
   - **Dell iDRAC:** iDRAC Settings › Users › add a user with role **Read Only**.
   - **HPE iLO:** Administration › User Administration › new user with only the **Login** privilege.
   - **Lenovo XClarity Controller:** BMC Configuration › User/LDAP › new user with the **Read-only** role.
   - **Supermicro:** Configuration › Users › new user with privilege **User** (read-only).
   - **Cisco CIMC:** Admin › User Management › new user with role **read-only**.
2. In Tensyr, choose **Redfish**, enter `https://<controller-address>`, the user and password, and press **Test server health**.

The password is stored encrypted with Windows (DPAPI) and only sent to the controller. Controllers almost always use self-signed certificates, so Tensyr **trusts the certificate it sees the first time** and checks it on every reading after; if it ever changes, readings stop with a warning. After you replace the controller's certificate yourself, press **Trust new certificate** in Settings.

### IPMI exporter (runs on the server)

The Prometheus **IPMI exporter** reads the controller from inside the server, so Tensyr needs no password. It works with any IPMI controller.

```bash
sudo modprobe ipmi_devintf ipmi_si
docker run -d --restart unless-stopped --name ipmi-exporter --privileged --device /dev/ipmi0 \
  -p 9290:9290 prometheuscommunity/ipmi-exporter:latest
```

In Tensyr, choose **IPMI exporter** and enter `http://<server>:9290/metrics`.

Inlet and exhaust are found by the sensor names controllers use (*Inlet*, *Ambient*, *Intake*, *Exhaust*, *Outlet* …). Hardware sensors are read every 10 seconds; management controllers answer slowly, and that is plenty for temperatures and fans.

## File browser: SSH (read only)

Click the **Disks** card on a machine's **Server** tab to browse its disks. Tensyr connects over **SFTP** (part of SSH — nothing to install) and only *lists* folders: it never writes, renames, deletes or downloads.

Use a **dedicated, read-only user**, so the server's own permissions decide what Tensyr can see:

```bash
sudo adduser --disabled-password --gecos "" tensyr     # no sudo rights, no password login yet
sudo usermod -aG adm tensyr                            # optional: lets it read /var/log
```

Then give it a login — preferably a key. On your PC (PowerShell):

```powershell
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\tensyr -N '""'
type $env:USERPROFILE\.ssh\tensyr.pub
```

and on the server, put that one line into the user's authorized keys:

```bash
sudo -u tensyr mkdir -p ~tensyr/.ssh && sudo -u tensyr tee -a ~tensyr/.ssh/authorized_keys   # paste the line, then Ctrl+D
sudo chmod 700 ~tensyr/.ssh && sudo chmod 600 ~tensyr/.ssh/authorized_keys
```

(Or set a password with `sudo passwd tensyr` and use that instead of a key.)

In Tensyr, under the machine's **Server health**: leave the **address** blank to use the node_exporter host, enter user `tensyr`, the private key file (`C:\Users\<you>\.ssh\tensyr`) or the password, and press **Test server health and SSH**.

- The password or key passphrase is stored encrypted with Windows (DPAPI).
- The server's **SSH host key** is trusted the first time Tensyr browses and checked every time after; if it changes, browsing stops with a warning. After reinstalling the server, press **Trust new host key**.
- **Folder sizes** runs `du` on the folder you're looking at (the only command Tensyr ever runs); on a large folder it can take a while.

## vLLM

vLLM serves its metrics on the **same port as its API**, at `/metrics` (not `/v1`, which is the chat API). Nothing to switch on. Each model you run on its own port is one model in Tensyr:

```bash
vllm serve meta-llama/Llama-3.3-70B-Instruct --port 8001
```

→ URL `http://<server>:8001/metrics`, type **vLLM**. vLLM's `--api-key` protects only the `/v1` API, not `/metrics`, so you normally don't need a key in Tensyr.

## SGLang

Start SGLang with **`--enable-metrics`**; metrics are then at `/metrics` on its port (30000 by default):

```bash
python -m sglang.launch_server --model-path Qwen/Qwen3-32B --port 30000 --enable-metrics
```

→ URL `http://<server>:30000/metrics`, type **SGLang**.

## TGI (Text Generation Inference)

TGI publishes Prometheus metrics at `/metrics`. Use the port you mapped for TGI (8080 in Hugging Face's examples); recent versions can also serve them on a separate port set with `--prometheus-port`.

→ URL `http://<server>:8080/metrics`, type **TGI**. TGI doesn't report time to first token or KV-cache use, so those show **—**.

## llama.cpp

Start `llama-server` with **`--metrics`**:

```bash
llama-server -m model.gguf --port 8080 --metrics
```

→ URL `http://<server>:8080/metrics`, type **llama.cpp**. llama.cpp reports token counters and busy/deferred requests, but no latency histograms.

## Ollama

Ollama has no metrics page. Tensyr reads which models are **loaded in memory** (`/api/ps`) — with their VRAM, size, quantization and context length — and how quickly Ollama answers.

→ URL `http://<server>:11434`, type **Ollama**. By default Ollama only listens on `127.0.0.1`; to watch it from another PC, set `OLLAMA_HOST=0.0.0.0` on the server.

## OpenAI-compatible servers (LM Studio, LocalAI, …)

Tensyr reads the **model list** (`/v1/models`) and how quickly the server answers.

→ URL `http://<server>:1234/v1` (LM Studio's default port), type **OpenAI-compatible**. If the server needs a key, enter it as the model's **API key**.

## Firewall

Allow your workstation to reach the ports — for example on Ubuntu with `ufw`:

```bash
sudo ufw allow from <your-workstation-ip> to any port 8000,9100,9290,9400 proto tcp
```

(add every model port you use).

## API keys

Each model has an optional **API key**, sent as `Authorization: Bearer <key>` to **that model's URL only** — never to the GPU exporter, never to another model, and never across a redirect to a different host. Use it when something in front of the server (a reverse proxy, an API gateway, or an OpenAI-compatible server with authentication) requires one.

- Stored encrypted with Windows DPAPI (tied to your Windows user) and never written in plain text.
- Never shown again after saving — the dialog only shows that a key is saved. Type a new key to replace it, or **Remove saved key**.
- Settings warns if you pair a key with a plain `http://` URL to another machine, where the key would cross the network unencrypted.
- **Test connection** says if a key is missing (*HTTP 401 — API key required*) or wrong (*API key rejected*).
