# Homarr v2 Tailscale Widgets (Prometheus)

A collection of custom widgets for **Homarr v2** built using the `homarr-custom-widget-v2` schema to monitor your Tailscale tailnet via **Prometheus**.

## Included Widgets

| Widget | File | Purpose |
| :--- | :--- | :--- |
| **1. Tailscale Network Topology** | [`tailscale-network-topology-widget.json`](./tailscale-network-topology-widget.json) | Unified card-based network topology view featuring a central **Hub** card (selectable via live dropdown, defaulting to `rpi`) above a 4-column grid of peer cards sorted by active/nearest status. Displays live DERP region badges (`12 (ord)`), OS & IP, client version color-coded by update availability, Gregorian `YYYY-MM-DD` Added and Key Expiry dates (with a 2px red alert border when expiring within 7 days), `Direct` vs. `Through a relay` path status, `Healthy` / `Warn` daemon health, live `↓ Rx ↑ Tx` bandwidth, and a **Hide offline** filter toggle. |
| **2. Tailscale Devices Info (Table)** | [`tailscale-devices-info-widget.json`](./tailscale-devices-info-widget.json) | Scrollable `14px` table displaying `hostname`, `name`, `client_version`, `os`, `tailscale_ip`, and color-coded `last_seen` badges with live and persistent column sorting. |

---

## Prerequisites

1. **Homarr v2** (with Custom Widgets v2 support).
2. **Prometheus** server reachable from your Homarr instance.
3. **[adinhodovic/tailscale-exporter](https://github.com)** scraping the Tailscale API for device inventory, versions, `last_seen`, created/expiry timestamps, and update status.
4. *(Optional, for DERP badges, `Direct`/`Relay` path, `Healthy`/`Warn` status, and live `↓ Rx ↑ Tx` speeds)* **Local `tailscaled` client metrics (`:5252`)** scraped by Prometheus.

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

### 2. Local `tailscaled` Client Metrics (Optional — Powers Topology DERP Badges, Bandwidth & Health)
To populate the **`12 (ord)`** DERP region badges, **`↓ Rx ↑ Tx`** speeds, **`Direct` / `Through a relay`** path labels, and **`Healthy` / `Warn`** status on your Hub and peer cards, enable Tailscale's local metrics endpoint on your nodes (`100.100.100.100` locally or `<tailscale-ip>:5252` remotely) and label each target with `tailscale_machine` matching its Tailscale hostname:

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
3. On the Custom Widgets list, click **Actions (⋮) → Configure sources** on each imported widget:
   * **Prometheus:** Update `http://prometheus:9090` to your Prometheus server URL (`networkScope: private`).
   * **Tailscale DERP Map** *(Topology widget only)*: Keep `baseUrl` set to `https://controlplane.tailscale.com` (`networkScope: public`) so DERP region codes (`nyc`, `ord`, `dfw`, etc.) resolve dynamically at runtime.
4. Enter **Edit Mode** on your dashboard, click **Add item → Widget**, and place the widget(s) on your board.

---

## Widget Controls & Visual Indicators

### Tailscale Network Topology
* **Hub Selector Dropdown:** Switch the featured central Hub node dynamically from the top-right dropdown (defaults to `rpi`).
* **Hide Offline Toggle:** Filter out devices inactive for more than 1 hour (`ageSec >= 3600`).
* **Client Version Colors:** Displays in **green** when up to date, or **yellow** when `tailscale_devices_update_available == 1`.
* **Key Expiry Alerts:** Displays `Key: Disabled` if key expiry is disabled, or `Key: YYYY-MM-DD`. Any node whose key expires within **7 days** is highlighted with a **red border** and red expiry text.
* **Daemon Health:** Displays `Healthy` when `tailscaled_health_messages{type="warning"} == 0`, or `<N> Warn` in yellow if warnings are active.

### Tailscale Devices Info (Table)
* Use the header dropdowns for instant sorting, or save persistent defaults (`Default Sort Column` and `Default Sort Order`) in the widget settings while in board **Edit Mode**.


---

## Screenshot

![Tailscale Device List](tailscale-devices-info-widget.png)
![Tailscale Network Topology Widget](tailscale-network-topology-widget.png)