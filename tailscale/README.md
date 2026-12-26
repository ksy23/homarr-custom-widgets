# Homarr v2 Tailscale Widgets (Prometheus)

A collection of custom widgets for **Homarr v2** built using the `homarr-custom-widget-v2` schema to monitor your Tailscale tailnet via **Prometheus**.

## Included Widgets

| Widget | File | Purpose |
| :--- | :--- | :--- |
| **1. Tailscale Network Topology** | [`tailscale-network-topology-widget.json`](./tailscale-network-topology-widget.json) | Card-based network topology view displaying your **Home Relay** (DERP region), central **Hub** node (`rpi` IP, CPU %, Memory %, and live `↓ Rx ↑ Tx` speeds), and a 4-column grid of peer machine cards sorted by active/nearest status with **Direct vs. Relay** badges, per-node live bandwidth, and a **Hide offline** toggle. |
| **2. Tailscale Devices Info (Table)** | [`tailscale-devices-info-widget.json`](./tailscale-devices-info-widget.json) | Scrollable `14px` table displaying `hostname`, `name`, `client_version`, `os`, `tailscale_ip`, and color-coded `last_seen` badges with live and persistent column sorting. |

---

## Prerequisites

1. **Homarr v2** (with Custom Widgets v2 support).
2. **Prometheus** server reachable from your Homarr instance.
3. **[adinhodovic/tailscale-exporter](https://github.com)** scraping the Tailscale API for device inventory and `last_seen` timestamps.
4. *(Optional, for Topology Hub/Peer Bandwidth & Direct/Relay status)* **Local `tailscaled` client metrics (`:5252`)** and **`node_exporter`** scraped by Prometheus.

---

## Step 1: Configure Prometheus Scrape Jobs

### 1. Tailscale Cloud API Exporter (Required for Both Widgets)
Deploy `adinhodovic/tailscale-exporter` with your Tailscale API key or OAuth credentials and add it to `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'tailscale'
    static_configs:
      - targets: ['<tailscale-exporter-ip>:9250']
```

### 2. Local `tailscaled` Client Metrics (Optional — Powers Topology Rx/Tx, DERP Relay & Direct Status)
To populate the **Home Relay** card, hub/peer **`↓ Rx ↑ Tx`** speeds, and **`Direct` / `Through a relay`** labels in the Topology widget, enable Tailscale's local metrics endpoint on your hub (`100.100.100.100` locally or `<tailscale-ip>:5252` across nodes) and relabel each target with `tailscale_machine`:

```yaml
  - job_name: 'tailscale-clients'
    metrics_path: /metrics
    static_configs:
      - targets: ['100.100.100.100']
        labels:
          tailscale_machine: 'rpi'
      - targets: ['100.106.170.68:5252']
        labels:
          tailscale_machine: 'MainPC'
```

*(Note: Any machine not scraped by `tailscale-clients` automatically displays `No agent on this machine` or `No metrics from mobile` on its topology card.)*

---

## Step 2: Import Widgets into Homarr v2

1. Open Homarr and go to **Management → Custom Widgets**.
2. Click **Import** and upload `tailscale-network-topology-widget.json` and/or `tailscale-devices-info-widget.json`.
3. On the Custom Widgets list, click **Actions (⋮) → Configure sources** on each imported widget and update `http://prometheus:9090` to your Prometheus server URL.
4. Enter **Edit Mode** on your dashboard, click **Add item → Widget**, and place the widget(s) on your board.

---

## Widget Controls & Options

* **Tailscale Network Topology:**
  * Use the **Hide offline** switch in the top-right header to dynamically filter out devices inactive for more than 1 hour.
  * To change the central hub hostname from `rpi`, edit the `"rpi"` hostname strings in the widget's template under **Management → Custom Widgets → Edit**.
* **Tailscale Devices Info (Table):**
  * Use the header dropdowns for instant sorting, or set persistent defaults (`Default Sort Column` and `Default Sort Order`) in the widget settings while in board **Edit Mode**.

---

## Screenshot

![Tailscale Device List](tailscale-devices-info-widget.png)
![Tailscale Network Topology Widget](tailscale-network-topology-widget.png)

