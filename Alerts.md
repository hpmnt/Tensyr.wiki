# Alerts

Alerts are checked in Tensyr's background process, so they fire — and show Windows notifications — even while the window is minimized. **Red always means an alert; Tensyr uses red for nothing else.**

![Active alerts and their history](images/alerts.png)

## What Tensyr watches

| Alert | Default | Severity |
|---|---|---|
| GPU temperature | ≥ 80 °C warning, ≥ 88 °C critical | warning / critical |
| GPU throttling | thermal, hardware slowdown or power brake | warning |
| GPU hardware error | a **new** XID error, an uncorrectable (ECC) memory error, or a row-remapping failure | critical |
| Request queue | more than 10 requests waiting | warning |
| KV cache | ≥ 95% full (risk of preemption) | warning |
| Time to first token | p95 over 5 seconds | warning |
| CPU temperature | ≥ 90 °C | warning |
| Memory | ≥ 95% in use | warning |
| Disk | any disk ≥ 90% full | warning |
| Inlet air | ≥ 35 °C — the room's cooling isn't keeping up | warning |
| Server hardware fault | a failed fan, power supply or sensor reported by the management controller | critical |
| Server unreachable | a model server, GPU exporter, node_exporter or the hardware sensors fail about 3 readings in a row | critical |

- A condition must hold for **10 seconds** (you can change this) before it fires, and stay clear for **5 seconds** before it resolves, so brief spikes and flapping don't spam you. "Server unreachable" and hardware errors fire at once.
- XID and ECC values stay on a GPU until it's reset, so Tensyr alerts when it **sees one change**, and keeps the alert up for **10 minutes** so it can't be missed. A value already there when Tensyr starts is noted, not alerted. A row-remapping failure means the GPU needs service; it stays up until the GPU is repaired.
- *Power cap* throttling alone is normal at full load and doesn't alert.
- Alerts name the machine and the model, e.g. `gpu-server-01 · Large: KV cache 97% full`. GPU alerts belong to the machine and name the GPU.

## Where alerts show

- A **red chip** for each active alert under the top bar of its machine, a red border on the tile, GPU or model card it's about, and a red badge on the machine's tab.
- The **bell** turns red with the number of active alerts. Click it for the active alerts and the history of this session.
- On the **Overview**, the machine's card gets a red border and lists its alerts.
- **Windows notifications:** critical alerts always notify; warnings only when the Tensyr window isn't in front. Click a notification to bring Tensyr forward.

## Settings › Alerts

![Settings: alert thresholds](images/settings-alerts.png)

- **Enable alerts** and **Windows notifications** on or off.
- Every threshold: GPU temperature warning and critical, requests waiting, KV cache, TTFT p95, and how long a condition must last before it fires.
- **GPU hardware errors** on or off.
- **Send test alert** shows a test notification so you can check Windows lets Tensyr notify you (Windows **Settings › System › Notifications**).

Demo mode simulates an overload on each demo server about every 2.5 minutes so you can watch alerts fire and clear.
