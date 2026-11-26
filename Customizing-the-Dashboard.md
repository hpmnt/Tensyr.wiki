# Customizing the dashboard

Click **Customize** at the top of the window. It works on every tab — **Live**, **Server** and **Scoreboard** — each with its own panels: on Server, the tiles, the cooling panel and each chart; on Scoreboard, each section and each record. A blue bar appears, and every tile, section and chart gets a bar of its own with a **⠿ handle** and an **eye** button.

![Customizing: every panel has a handle and an eye](images/customize.png)

- **Move a panel:** drag it by its bar and drop it on another panel of the same kind — a tile on a tile, a chart on a chart. The sections themselves (GPU cards, Model cards, Charts) can be reordered too.
- **Hide or show a panel:** click its **eye**. Hidden panels stay on screen, dimmed, while you're customizing, so you can bring them back; when you click **Done** they disappear.
- **Large or small:** tiles (on Live, the Overview, Server and the Scoreboard) have a **Large / Small** button. Large cards go in a full-width row at the top, as tall as a GPU card, with a big number and sparkline. Generation, Prompt and GPU power start large. Every row of cards stretches to fill the width of the window.
- **Compact GPU cards:** shows each GPU as four bars (utilization with tensor activity, temperature, VRAM, power) instead of gauges, so a machine with eight GPUs fits on one row.
- **Reset to default** puts every panel back where it started.
- **Done** closes the bar.

![Compact GPU cards](images/compact.png)

## Good to know

- Your layout is **saved straight away** and applies to **every machine**. The Overview's tiles have their own order.
- Changing the layout **never interrupts monitoring or alerts**.
- A few panels start hidden — *Worst queue time*, *Tensor activity* (tiles), *Prompt throughput*, *Queue time* and *Average prompt and output length* (charts). Switch them on with their eye.
- When a new version adds panels, they appear in their default place and state; your own choices are kept.
- The layout is stored in `%APPDATA%\Tensyr\settings.json` with your other settings.
