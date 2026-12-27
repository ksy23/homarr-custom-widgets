# Homarr v2 Custom Network & VPN Widgets (Prometheus)

A collection of custom widgets for **Homarr v2** built using the `homarr-custom-widget-v2` schema. These widgets query **Prometheus** directly to display real-time stats, unified topology cards, device tables, and live bandwidth sparklines for **TP-Link Deco** mesh routers, **WireGuard** (including PiVPN and multi-server setups), and **Tailscale** networks.

## Repository Structure

```text
.
├── README.md
├── deco/
│   ├── README.md
│   ├── deco-internet-overview-widget.json
│   ├── deco-clients-table-widget.json
│   ├── deco-nodes-health-widget.json
│   └── deco-data-usage-widget.json
├── tailscale/
│   ├── README.md
│   ├── tailscale-network-topology-widget.json
│   └── tailscale-devices-info-widget.json
└── wireguard/
    ├── README.md
    └── wireguard-peers-widget.json
```

---

## Included Widget Collections

### 1. [Tailscale Network Suite (2 Widgets)](./tailscale/README.md)
* **Exporters:** [`adinhodovic/tailscale-exporter`](https://github.com) + local `tailscaled` client metrics (`:5252`)
* **Widgets:**
  * **[`tailscale-network-topology-widget.json`](./tailscale/tailscale-network-topology-widget.json):** Unified network card topology with a live Hub selector dropdown, dynamic DERP region badges (`12 (ord)`) via Tailscale's controlplane DERP map, OS/IP, color-coded client version update status, Gregorian `YYYY-MM-DD` Added and Key Expiry dates (with 7-day red alert borders), `Direct`/`Relay` path indicators, `Healthy`/`Warn` status, live `↓ Rx ↑ Tx` bandwidth, and a **Hide offline** filter toggle.
  * **[`tailscale-devices-info-widget.json`](./tailscale/tailscale-devices-info-widget.json):** Scrollable `14px` table displaying `hostname`, `name`, `client_version`, `os`, `tailscale_ip`, and color-coded `last_seen` badges with live + persistent sorting.

### 2. [TP-Link Deco Mesh Suite (4 Widgets)](./deco/README.md)
* **Exporter:** Custom Python Prometheus Exporter (`tplink-deco-api`) — `ghcr.io/<your-github-username>/deco-exporter:latest` (Port `7550`)
* **Widgets:**
  * **[`deco-internet-overview-widget.json`](./deco/deco-internet-overview-widget.json):** Dynamic Deco model header, IPv4/IPv6 online status, live total Download/Upload throughput (`MB/s` + `Mbps`) with 5-minute (`10s` step) background sparkline charts, total clients, online mesh nodes, CPU/Memory %, and firmware status.
  * **[`deco-clients-table-widget.json`](./deco/deco-clients-table-widget.json):** Connected client `name`, `ip`, color-coded Wi-Fi `band` (`6 GHz`, `5 GHz`, `2.4 GHz`), live `rx_speed`, live `tx_speed`, and `status` at `14px` font with live + persistent sorting.
  * **[`deco-nodes-health-widget.json`](./deco/deco-nodes-health-widget.json):** Mesh node `name`, `role` (`Main` vs. `Satellite`), `ip`, `backhaul` bands, per-node `clients` count, `signal (2G / 5G)` levels, and `status` at `14px` font with live + persistent sorting.
  * **[`deco-data-usage-widget.json`](./deco/deco-data-usage-widget.json):** Cumulative Total Download, Total Upload, and Combined Data Usage over selectable `1h`, `24h`, `7d`, and `30d` windows.

### 3. [WireGuard Peers (Multi-Server)](./wireguard/README.md)
* **File:** [`wireguard/wireguard-peers-widget.json`](./wireguard/wireguard-peers-widget.json)
* **Exporter:** [`mindflavor/prometheus-wireguard-exporter`](https://github.com) (Port `9586`)
* **Columns Displayed:** `server`, `friendly_name` (PiVPN client names), `ip`, `received_bytes`, `sent_bytes`, and color-coded `latest_handshake` badges at `14px` font with live + persistent sorting.

---

## Quick Start

1. **Set Up Exporters & Prometheus:** Follow the exporter and `prometheus.yml` scrape configuration steps inside each widget's folder ([Tailscale Guide](./tailscale/README.md) | [TP-Link Deco Guide](./deco/README.md) | [WireGuard Guide](./wireguard/README.md)).
2. **Import into Homarr v2:**
   * Open Homarr and go to **Management → Custom Widgets**.
   * Click **Import** and upload the desired `.json` file(s).
3. **Configure Sources:**
   * On the Custom Widgets list, click **Actions (⋮) → Configure sources** on each imported widget.
   * Update the default `http://prometheus:9090` URL to match your Prometheus instance (and verify `https://controlplane.tailscale.com` for the Tailscale Topology widget).
4. **Add to Your Dashboard:**
   * Enter **Edit Mode** on your Homarr board, click **Add item → Widget**, and select your imported widget(s).

---

## Common Requirements

* **Homarr:** v2.0 or newer
* **Prometheus:** v2.x or v3.x accessible from your Homarr container/host over HTTP(S)
