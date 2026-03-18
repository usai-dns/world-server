# Game Server Hosting Service — Research & Architecture

## Executive Summary

We want to provide hosted game servers for friend groups (4-10 players). After thorough research:

- **Valheim** and **Palworld** are fully viable — both have official dedicated server binaries, mature Docker images, and well-documented setups.
- **Once Human** — **No self-hosting possible.** It's MMO-only; NetEase offers official "Private Scenarios" and custom server rentals on their own infrastructure.
- **Hyrule/Zelda** — **Not viable.** No official multiplayer exists. Community emulator-based mods carry extreme legal risk from Nintendo, who has aggressively shut down emulators (Yuzu, Ryujinx) and modding projects.

**Recommendation:** Launch with **Valheim + Palworld** support. Consider adding Once Human as a "managed rental" resale option if there's demand. Drop Zelda entirely.

---

## 1. Game-Specific Server Requirements

### Valheim

| Spec | Minimum | Recommended |
|------|---------|-------------|
| CPU | 2 cores | 4 cores (single-thread perf matters) |
| RAM | 2-4 GB | 4-8 GB (modded worlds need more) |
| Disk | 1 GB + saves | 5 GB SSD total |
| Max Players | 10 (hard limit) | 2-6 typical friend group |

**Technical Details:**
- **SteamCMD App ID:** `896660` (server binary uses `SteamAppId=892970` at runtime)
- **Ports:** 2456-2457/UDP (game + query), 2458/UDP recommended
- **Crossplay:** `-crossplay` flag uses PlayFab, no port forwarding needed
- **Best Docker Image:** `ghcr.io/community-valheim-tools/valheim-server` (from `lloesche/valheim-server-docker`)
- **Alt Docker Image:** `cm2network/valheim`
- **Config:** `-name`, `-world`, `-password` (min 5 chars), `-port`, `-savedir`
- **World saves:** `.db` + `.fwl` files in `/config/worlds_local/` (Docker)
- **LinuxGSM:** Supported as `vhserver`

**Docker Compose:**
```yaml
services:
  valheim:
    image: ghcr.io/community-valheim-tools/valheim-server
    restart: unless-stopped
    cap_add:
      - sys_nice
    stop_grace_period: 2m
    ports:
      - "2456-2457:2456-2457/udp"
    volumes:
      - ./valheim-config:/config
      - ./valheim-data:/opt/valheim
    environment:
      SERVER_NAME: "My Server"
      WORLD_NAME: "Dedicated"
      SERVER_PASS: "changeme"
      SERVER_PUBLIC: "false"
      BACKUPS: "true"
      BACKUPS_CRON: "0 * * * *"
      BACKUPS_MAX_AGE: "3"
      UPDATE_CRON: "*/15 * * * *"
      UPDATE_IF_IDLE: "true"
      RESTART_CRON: "0 5 * * *"
```

**Gotchas:**
1. Password must be >= 5 characters
2. World name must match filename without extension
3. ValheimPlus and BepInEx cannot run simultaneously
4. World file size grows as players explore — RAM usage balloons
5. Server process can hang on shutdown; Docker image handles graceful shutdown
6. Version mismatch after game updates — server build may lag behind client

**Built-in Automation:**
- Auto-update: Cron-based, checks every 15 min, only updates when idle
- Auto-backup: Hourly by default, compressed, configurable retention
- Lifecycle hooks: `PRE_BACKUP_HOOK`, `POST_BACKUP_HOOK` for offsite backup scripts

---

### Palworld

| Spec | Minimum | Recommended |
|------|---------|-------------|
| CPU | 4 cores | 4-6 cores |
| RAM | 16 GB | 32 GB (8 GB base + ~2 GB/player) |
| Disk | 8 GB | 20-30 GB SSD |
| Max Players | 32 (configurable) | 4-8 typical friend group |

**Technical Details:**
- **SteamCMD App ID:** `2394010`
- **Ports:** 8211/UDP (game), 27015/UDP (query), 8212/TCP (REST API), 25575/TCP (RCON)
- **Best Docker Image:** `thijsvanloef/palworld-server-docker`
- **Alt Docker Image:** `jammsen/docker-palworld-dedicated-server`
- **Config:** `Pal/Saved/Config/LinuxServer/PalWorldSettings.ini` (100+ parameters)
- **LinuxGSM:** Supported as `pwserver`

**Docker Compose:**
```yaml
services:
  palworld:
    image: thijsvanloef/palworld-server-docker:latest
    restart: unless-stopped
    ports:
      - "8211:8211/udp"
      - "27015:27015/udp"
      - "25575:25575/tcp"
    volumes:
      - ./palworld-data:/palworld/
    environment:
      PUID: 1000
      PGID: 1000
      PLAYERS: 16
      PORT: 8211
      MULTITHREADING: "true"
      SERVER_NAME: "My Palworld Server"
      SERVER_PASSWORD: "changeme"
      ADMIN_PASSWORD: "adminpass"
      RCON_ENABLED: "true"
      BACKUP_ENABLED: "true"
      BACKUP_CRON_EXPRESSION: "0 */2 * * *"
      AUTO_UPDATE_ENABLED: "true"
      AUTO_UPDATE_CRON_EXPRESSION: "0 * * * *"
      AUTO_REBOOT_ENABLED: "true"
      AUTO_REBOOT_CRON_EXPRESSION: "0 */6 * * *"
```

**Critical Gotchas:**
1. **Memory leaks are severe** — RAM grows continuously; **must restart every 4-6 hours**
2. `RCON_ENABLED` must be true for graceful Docker shutdown
3. `bEnableInvaderEnemy` significantly increases RAM usage — disable if memory-constrained
4. SteamCMD `validate` wipes `PalWorldSettings.ini` — back up before updating
5. Never update while server is running — can corrupt saves
6. Must copy `DefaultPalWorldSettings.ini` to the config location on first setup
7. Stop server before editing config or changes are lost

---

### Once Human — NOT SELF-HOSTABLE

- **Type:** MMO-only, developer-hosted (NetEase/Starry Studio)
- **No SteamCMD app, no server binary, no Docker images**
- **Official Custom Server Rental** (launched June 2025): NetEase-hosted instances with customizable rules (PvP, rates, difficulty), supports up to 500 registered users, rented at cost price
- **Third-party managed hosting** available through Survival Servers, Game Host Bros, BisectHosting — all within the official framework
- **If we want to offer this:** We'd be reselling/managing within the official rental program, not self-hosting

---

### Hyrule/Zelda — NOT VIABLE

- **No official multiplayer** for any 3D Zelda game
- **Community mods:** TOTK multiplayer mod (Kirbymimi) is work-in-progress, requires Switch emulators
- **Emulator ecosystem destroyed:** Yuzu (shut down March 2024), Ryujinx (shut down October 2024), Citron (DMCA'd)
- **Legal risk is extreme:** Nintendo is the most aggressive IP enforcer in gaming. They have sued emulator projects, mod distributors, and private server operators
- **Recommendation:** Do not pursue. Legal liability far outweighs any potential revenue.

---

## 2. Infrastructure Strategy

### Recommended Architecture: Hetzner Bare Metal + Docker + Pelican Panel

This gives the best cost-to-performance ratio for a small game server hosting service.

```
┌─────────────────────────────────────────────────┐
│              Pelican Panel (Web UI)              │
│         (runs on small VPS or same host)         │
│    User dashboard, server management, billing    │
└────────────────────┬────────────────────────────┘
                     │ API
     ┌───────────────┼───────────────┐
     ▼               ▼               ▼
┌─────────┐   ┌─────────┐   ┌─────────┐
│  Node 1  │   │  Node 2  │   │  Node 3  │
│ Hetzner  │   │ Hetzner  │   │ Hetzner  │
│ Auction  │   │ Auction  │   │  Cloud   │
│ Bare     │   │ Bare     │   │  (burst) │
│ Metal    │   │ Metal    │   │          │
│          │   │          │   │          │
│ Wings +  │   │ Wings +  │   │ Wings +  │
│ Docker   │   │ Docker   │   │ Docker   │
│          │   │          │   │          │
│ [Val][PW]│   │ [Val][PW]│   │ [Val]    │
│ [Val][PW]│   │ [PW]     │   │          │
└─────────┘   └─────────┘   └─────────┘
```

### Why This Architecture

1. **Pelican Panel** (successor to Pterodactyl) provides:
   - Web UI for customers to manage their servers (start/stop/restart, console, file manager)
   - Docker container isolation per game server with resource limits
   - "Eggs" (declarative config files) for each game — Valheim and Palworld eggs exist
   - Git-based config management (infrastructure-as-code)
   - Multi-node support — one Panel manages multiple Wings nodes
   - User management, permissions, and sub-user sharing (perfect for friend groups)

2. **Hetzner Server Auction** provides cheapest bare metal:
   - Typical auction servers: 64 GB RAM, 8-core Xeon/Ryzen, 2x SSD — starting ~€35-50/mo
   - This can host **8-10 Valheim servers** or **2-3 Palworld servers** per machine
   - Unmetered 1 Gbps bandwidth included
   - DDoS protection included
   - **Price alert:** 3% increase coming April 1, 2026

3. **Docker** provides:
   - Process isolation between customer servers
   - Resource limits (CPU, RAM, disk quotas per container)
   - Easy deployment from images
   - Consistent environments regardless of host OS

### Alternative Architectures Considered

| Approach | Pros | Cons |
|----------|------|------|
| **Hetzner Cloud VPS** | Easy scaling, hourly billing, API-driven | More expensive per-resource, "noisy neighbor" on shared VPS |
| **AWS/GCP/Azure** | Global regions, spot instances, auto-scaling | 5-10x more expensive than Hetzner, complex billing |
| **Kubernetes** | Auto-scaling, self-healing | Massive overkill for <50 servers, complex ops |
| **OVH Bare Metal** | Good pricing, Game servers available | Worse support than Hetzner, fewer auction deals |
| **Bare metal no panel** | Maximum performance | No customer self-service, manual everything |

---

## 3. Cost Analysis

### Per-Server Monthly Costs (Estimated)

**Hetzner Auction Bare Metal (64 GB RAM, 8-core, 2x SSD NVMe) ≈ €47/mo**

| Game | RAM per Server | Servers per Host | Cost per Server |
|------|---------------|-----------------|-----------------|
| Valheim (4-6 players) | 4-6 GB | 8-10 | ~€5-6/mo |
| Palworld (4-8 players) | 16-24 GB | 2-3 | ~€16-24/mo |

**Adding margin for profit + backup storage + bandwidth:**

| Game | Suggested Retail Price | Margin |
|------|----------------------|--------|
| Valheim | €8-12/mo | ~50-100% |
| Palworld | €20-30/mo | ~25-50% |

**Comparison with competitors:**
- Nitrado: Valheim ~€10-13/mo, Palworld ~€15-25/mo
- G-Portal: Valheim ~€10/mo, Palworld ~€13-20/mo
- Shockbyte: Valheim ~$7.50/mo, Palworld ~$9.99/mo (often oversold)

### Storage Costs

- World saves are small: Valheim ~50-500 MB, Palworld ~1-5 GB
- Backups: Keep 7 days of hourly backups → ~10-50 GB per server
- Hetzner Storage Box for offsite backups: 1 TB for ~€3.81/mo

### Scaling Path

| Stage | Infrastructure | Monthly Cost | Capacity |
|-------|---------------|-------------|----------|
| MVP (10 servers) | 1 auction server + 1 small VPS (panel) | ~€55/mo | 8-10 Valheim or 2-3 Palworld |
| Growth (50 servers) | 3-4 auction servers + panel VPS | ~€200/mo | Mix of games |
| Scale (200+ servers) | 8-10 nodes + dedicated panel server | ~€500/mo | Full multi-node |

---

## 4. Cost Optimization Strategies

### Idle Server Detection & Auto-Shutdown

The biggest cost saver — most friend-group game servers are idle 80%+ of the time.

**Tools:**
- **Lazytainer** — General-purpose Docker container sleep/wake based on network traffic. Players connect to a proxy; the proxy starts the container on demand and stops it after inactivity.
- **Custom idle detection** — Monitor player count via RCON/REST API, stop container after N minutes of 0 players, start on-demand via web panel button or DNS wake-up proxy.
- **Pelican Panel scheduling** — Built-in schedule system can start/stop servers on a time-based schedule.

**Impact:** If servers sleep 80% of the time, a single host can support 4-5x more "subscribed" servers than active ones (overselling model used by all major hosts).

### Multi-Tenancy Density

| Host RAM | Valheim (4GB each) | Palworld (16GB each) | Mixed |
|----------|-------------------|---------------------|-------|
| 32 GB | 6 servers | 1 server | 1 PW + 3 Val |
| 64 GB | 12 servers | 3 servers | 2 PW + 6 Val |
| 128 GB | 28 servers | 6 servers | 4 PW + 14 Val |

With idle detection (4x oversell): A 64 GB host could support ~48 Valheim subscriptions or ~12 Palworld subscriptions.

### Backup Storage Optimization

- Incremental backups with `restic` or `borg` to Hetzner Storage Box
- Compress world saves (they compress very well — 60-80% ratio)
- Tiered retention: hourly for 24h, daily for 7d, weekly for 30d

---

## 5. Management & Operations Tools

### Panel Options

| Tool | Status | Best For |
|------|--------|----------|
| **Pelican Panel** | Active development (Pterodactyl successor) | Production hosting service — best overall choice |
| **Pterodactyl** | Stable but development winding down | If you want battle-tested stability |
| **Pyrodactyl** | Pterodactyl fork, faster UI | If UI performance is priority |
| **LinuxGSM** | CLI-only, no web panel | Dev/testing, not customer-facing |
| **AMP** | Commercial ($10/instance/mo) | If budget allows commercial tools |

**Recommendation: Pelican Panel** — actively developed by original Pterodactyl devs, modern architecture, plugin system, GitOps-friendly eggs, free and open source.

### Monitoring & Reliability

- **Server monitoring:** Pelican Panel provides real-time resource monitoring (CPU, RAM, disk, network)
- **Uptime monitoring:** Use Uptime Kuma (self-hosted) or BetterStack to monitor server availability
- **Alerting:** Discord webhooks for server events (crash, restart, update, backup)
- **Auto-restart on crash:** Docker `restart: unless-stopped` + Pelican Wings handles this
- **Game updates:** Cron-based SteamCMD update checks (built into Docker images)

### Backup Strategy

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Game Server │────▶│  Local Disk  │────▶│  Hetzner     │
│  Auto-Save   │     │  (hourly)    │     │  Storage Box │
│              │     │              │     │  (daily sync) │
└──────────────┘     └──────────────┘     └──────────────┘
                                                │
                                          ┌─────▼──────┐
                                          │  Optional:  │
                                          │  S3/B2 for  │
                                          │  geo-redund │
                                          └────────────┘
```

- **Tier 1:** Game server auto-save (every 15-30 min) — built into Docker images
- **Tier 2:** Compressed snapshot to local disk (hourly via cron)
- **Tier 3:** Sync to Hetzner Storage Box (daily via restic/borg) — €3.81/mo for 1 TB
- **Tier 4 (optional):** Geo-redundant to Backblaze B2 or S3 — ~$5/TB/mo

---

## 6. MVP Implementation Plan

### Phase 1: Infrastructure (Week 1)

1. Acquire Hetzner auction server (target: 64 GB RAM, 8-core, NVMe SSDs) — ~€47/mo
2. Acquire small Hetzner Cloud VPS for Pelican Panel — CX22 (2 vCPU, 4 GB RAM) — ~€4/mo
3. Set up domain + DNS (Cloudflare free tier)
4. Install Pelican Panel on VPS
5. Install Pelican Wings + Docker on bare metal node
6. Create/import Valheim + Palworld eggs for Pelican
7. Set up Hetzner Storage Box for backups — €3.81/mo
8. **Total infrastructure cost: ~€55/mo**

### Phase 2: Automation (Week 2)

1. Configure auto-backup scripts (local hourly + offsite daily)
2. Set up monitoring (Uptime Kuma + Discord webhooks)
3. Configure idle detection / auto-sleep
4. Test server provisioning workflow end-to-end
5. Create default server configs (optimized settings per game)
6. Set up auto-update schedules

### Phase 3: Customer Experience (Week 3)

1. Simple landing page with pricing
2. Payment integration (Stripe)
3. Automated provisioning: payment → Pelican API → server created
4. Customer onboarding email with connection details
5. Basic support channel (Discord)

### Phase 4: Launch (Week 4)

1. Beta with 5-10 friend groups
2. Gather feedback, tune resource limits
3. Public launch
4. Monitor and scale as needed

---

## 7. Technology Stack Summary

| Component | Technology | Cost |
|-----------|-----------|------|
| Compute (nodes) | Hetzner Auction Bare Metal | ~€47/mo per node |
| Panel hosting | Hetzner Cloud CX22 | ~€4/mo |
| Management panel | Pelican Panel (open source) | Free |
| Node agent | Pelican Wings + Docker | Free |
| Game servers | Official Docker images (community-maintained) | Free |
| Backup storage | Hetzner Storage Box (1 TB) | ~€3.81/mo |
| DNS + CDN | Cloudflare Free | Free |
| Monitoring | Uptime Kuma (self-hosted) | Free |
| Alerts | Discord Webhooks | Free |
| Payments | Stripe | 2.9% + $0.30/txn |
| Domain | Any registrar | ~€10/yr |
| **Total MVP cost** | | **~€55/mo + domain** |

---

## 8. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Palworld memory leaks crash other tenants | High | Strict Docker memory limits + auto-restart every 4-6h |
| Hetzner auction server hardware failure | High | Offsite backups, spare node on standby, quick re-provision |
| Game update breaks server | Medium | Test updates on staging before rolling out, delay auto-update |
| DDoS attacks | Medium | Hetzner includes DDoS protection; Cloudflare proxy for web panel |
| Customer data loss | High | 3-tier backup strategy, tested restore procedures |
| Low utilization / empty servers | Medium | Idle detection + overselling model to maintain margins |
| Competitor undercuts pricing | Low | Focus on reliability + UX, not lowest price |

---

## References

- [Valheim Dedicated Server Guide](https://www.valheimgame.com/support/a-guide-to-dedicated-servers/)
- [lloesche/valheim-server-docker](https://github.com/lloesche/valheim-server-docker)
- [Palworld Official Server Docs](https://docs.palworldgame.com/getting-started/deploy-dedicated-server/)
- [thijsvanloef/palworld-server-docker](https://github.com/thijsvanloef/palworld-server-docker)
- [jammsen/docker-palworld-dedicated-server](https://github.com/jammsen/docker-palworld-dedicated-server)
- [Pelican Panel](https://pelican.dev/docs/comparison/)
- [Pterodactyl Panel](https://pterodactyl.io/)
- [Pyrodactyl](https://github.com/pyrohost/pyrodactyl)
- [LinuxGSM - Valheim](https://linuxgsm.com/servers/vhserver/)
- [LinuxGSM - Palworld](https://linuxgsm.com/servers/pwserver/)
- [Hetzner Dedicated Servers](https://www.hetzner.com/dedicated-rootserver/)
- [Hetzner Server Auction](https://docs.hetzner.com/robot/general/server-auction-faqs/)
- [Hetzner Radar (Auction Price Tracker)](https://github.com/elsbrock/hetzner-radar)
- [Hetzner Cloud](https://www.hetzner.com/cloud)
- [Lazytainer (Idle Container Management)](https://github.com/vmorganp/Lazytainer)
- [Docker for Game Servers (Edgegap)](https://edgegap.com/blog/dockers-for-multiplayer-game-servers)
- [Once Human Custom Servers](https://www.oncehuman.game/news/update/20250530/40780_1237869.html)
