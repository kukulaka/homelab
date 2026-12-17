# homelab
# Family Messenger & Backup Infrastructure (`west-us-1` & `uk-central-1`)

A cloud-independent, geo-redundant self-hosted platform designed to survive major third-party cloud, CDN, and DNS outages.

- **`west-us-1` (Primary HA Cluster):** 3-node K3s cluster + dedicated Ugreen NAS in Washington, USA.
- **`uk-central-1` (Geo-Redundant Replica):** Budget single-node K3s + internal SSD hybrid box in the UK.
- **Connectivity:** Self-hosted WireGuard mesh (`Headscale`) with Split DNS and offline-first Progressive Web App (PWA) client failover.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Clients["Family Clients (US & UK)"]
        PWA["Custom Messenger PWA<br/>(Service Worker + IndexedDB Queue)"]
        WG_Client["WireGuard / Tailscale Client"]
        PWA --- WG_Client
    end

    subgraph Mesh["Cloud-Independent Network Layer"]
        Headscale["Headscale Control Server & Split DNS<br/>(Direct P2P Encrypted WireGuard Tunnel)"]
    end

    WG_Client <-->|"UDP 51820 (Direct P2P)"| Headscale

    subgraph US["west-us-1 (Redmond, WA - Primary HA Site)"]
        direction TB
        US_Ingress["Traefik Ingress + cert-manager (DNS-01)"]
        
        subgraph US_K3s["3-Node K3s Cluster (Embedded etcd Quorum)"]
            US_App["Custom Messenger API & WebSocket Pods"]
            US_Broker["Redis Sentinel / NATS<br/>(Multi-Node WS Fan-Out)"]
            US_DB["CloudNativePG<br/>(1 Primary + 2 NVMe Replicas)"]
            US_App <--> US_Broker
            US_App <--> US_DB
        end

        subgraph US_NAS["Ugreen NASync DXP2800 (RAID 1)"]
            US_Garage["Garage S3 Node (Zone: west-us-1)<br/>Media & Immutable Backups"]
        end

        US_Ingress --> US_App
        US_App -->|"Presigned S3 URLs"| US_Garage
        US_DB -->|"WAL-G / pg_dump"| US_Garage
    end

    subgraph UK["uk-central-1 (UK - Budget Failover & Edge Site)"]
        direction TB
        UK_Ingress["Traefik Ingress + cert-manager"]

        subgraph UK_K3s["Single-Node K3s (Embedded SQLite)"]
            UK_App["Custom Messenger API & WebSocket Pod"]
            UK_DB["PostgreSQL Replica"]
            UK_Garage["Garage S3 Node (Zone: uk-central-1)<br/>Internal 2.5&quot; SATA SSD"]
            UK_App <--> UK_DB
            UK_App -->|"Presigned S3 URLs"| UK_Garage
        end

        UK_Ingress --> UK_App
    end

    Headscale <-->|"100.64.1.0/24"| US_Ingress
    Headscale <-->|"100.64.2.0/24"| UK_Ingress

    US_DB <==>|"PostgreSQL Logical Replication / Event Sync<br/>(Over WireGuard)"| UK_DB
    US_Garage <==>|"Garage 2-Zone Geo-Replication<br/>(replication_factor = 2)"| UK_Garage
```

---

## Hardware Bill of Materials (BOM)

### `west-us-1` (Primary High-Availability Site)

Designed for compute redundancy (`etcd` quorum), isolated storage, VLAN segmentation, and multi-hour battery runtime.

| Role | Quantity | Hardware Specification | Notes & Best Practices |
| :--- | :---: | :--- | :--- |
| **K3s Compute Nodes** | 3 | **Lenovo ThinkCentre M720q Tiny** (Used/Refurb)<br>• Intel Core i5-8400T (6C/6T)<br>• 16GB DDR4 RAM<br>• 256GB NVMe SSD | Enable discrete **TPM 2.0** + LUKS full-disk encryption (`clevis`) for unattended encrypted reboots. |
| **Dedicated NAS** | 1 | **UGREEN NASync DXP2800** (2-Bay)<br>• Intel N100, 8GB DDR5, 2.5GbE | Runs **Garage S3** via Docker (UGOS Pro) or TrueNAS SCALE on an M.2 drive. |
| **Bulk Storage** | 2 | **Seagate IronWolf 4TB NAS HDD** (CMR) | Configured in **RAID 1** (4TB usable). Avoid SMR drives for RAID/S3 workloads. |
| **Cluster Switch** | 1 | **NETGEAR GS305E** 5-Port Gigabit Plus | Configure **802.1Q VLANs** to isolate K3s/NAS traffic from general home IoT/LAN devices. |
| **Power Backup** | 1 | **APC Back-UPS Pro BR1000MS** (1000VA) | Pure sine wave output for active-PFC PSUs; connect USB to NAS/node running **NUT** for graceful shutdown. |
| **Cabling** | 4 | **Cat6 Patch Cables** (1ft–3ft) | Connects 3x mini PCs + NAS to the managed switch. |

---

### `uk-central-1` (Budget Geo-Redundant Site)

Designed as a single-box hybrid node to minimise cost while maintaining full software parity and cross-Atlantic replication.

| Role | Quantity | Hardware Specification | Notes & Best Practices |
| :--- | :---: | :--- | :--- |
| **Hybrid Compute & Storage Node** | 1 | **Used 1L Enterprise Mini PC** (eBay UK)<br>• HP EliteDesk 800 G4/G5 Mini, Dell OptiPlex 3070/5070 Micro, or Lenovo M720q<br>• Intel Core i5-8400T / i5-8500T / i5-9500T<br>• 16GB DDR4 RAM<br>• 256GB NVMe SSD (OS + K3s + Postgres) | Ensure listing includes the 65W PSU and internal **2.5-inch SATA drive caddy/cable**. |
| **Local S3 & Backup Drive** | 1 | **2TB or 4TB 2.5-inch SATA SSD**<br>• Crucial MX500 or Samsung 870 EVO | Mounted internally in the mini PC's 2.5" bay; backs the `uk-central-1` **Garage S3** zone. |
| **Power Backup** | 1 | **APC Back-UPS ES 650VA (`BE650G2-UK`)** | UK BS1363 sockets; ~20W total idle draw (mini PC + ISP router) provides multi-hour outage protection. |
| **Networking** | 0 | Existing UK ISP Router (1x spare GbE port) | Plugs directly into the router; no dedicated switch required. |

---

## Multi-Region Resilience Summary

1. **Zero Cloud Dependencies:** Authentication, DNS resolution (Headscale Split DNS), TLS certificates (Let's Encrypt DNS-01 cached locally), media storage (Garage S3), and Web Push (self-hosted VAPID) operate independently of AWS, Azure, Google Cloud, and Cloudflare.
2. **Collision-Free Data Sync:** Both regions generate time-sortable **UUIDv7** primary keys so messages created during a transatlantic network partition merge cleanly once reconnected.
3. **Automatic PWA Failover:** The client Service Worker caches the app shell locally, queues outbound messages in **IndexedDB**, and fails over between `west-us-1` and `uk-central-1` endpoints automatically.
Use code with caution.
If you'd like to keep building out the repository, I can generate:
A starter docker-compose.yml + garage.toml for the 2-zone S3 setupThe K3s manifests for Headscale and CloudNativePGA repo folder structure (infra/, app/, docs/) ready to initialise with Git
Let me know what you'd like to add next.
