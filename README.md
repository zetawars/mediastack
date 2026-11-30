# mediastack

Self-hosted media server with Docker Compose.
Request in Seerr → Radarr/Sonarr find it (Prowlarr) → Real-Debrid via Decypharr,
falling back to qBittorrent behind a VPN → Tdarr converts for the TV → Jellyfin plays it.

**Secrets are not in this repo.** `.env` (VPN key, Real-Debrid token, qBittorrent login) and the
app config folders (`config/`, API keys + databases) stay on the server only.

## Services (`docker-compose.yml`)

| Service | Port | Role |
|---|---|---|
| gluetun | — | WireGuard VPN with port forwarding; qBittorrent, Prowlarr and FlareSolverr run inside it |
| qbittorrent | 8080 | Torrent client (VPN only) |
| prowlarr | 9696 | Indexers |
| flaresolverr | 8191 (inside gluetun) | Cloudflare solver for Prowlarr |
| radarr / sonarr | 7878 / 8989 | Movies / TV + anime |
| lidarr | 8686 | Music → `/data/media/music` (Jellyfin "Music" library) |
| lidify | 5000 | Music discovery: similar artists via Last.fm → adds them to Lidarr |
| slskd | 5030 (via gluetun) | Soulseek client inside the VPN; shares the music library read-only |
| droppedneedle | 8688 | Request single tracks or albums → slskd → `/data/media/music` |
| metube | 8081 | yt-dlp web UI: YouTube audio → `/data/media/music/YouTube` |
| decypharr | 8282 | Real-Debrid client (qBittorrent-compatible API) |
| dlrouter | — | [decypharr-fallback](https://github.com/zetawars/decypharr-fallback): Decypharr first, qBittorrent when Real-Debrid refuses |
| stallwatch | 8091 | Pauses stalled downloads, retries them, replaces dead torrents; review page |
| tdarr | 8265 | Converts downloads to what the TV plays (flow: `tdarr/build-flow.js`) |
| jellyfin | 8096 | Playback |
| seerr | 5055 | Requests (successor of Jellyseerr/Overseerr) |
| recyclarr | — | Syncs quality profiles / custom formats into the arrs |

Static IPs on the `media` network (172.30.0.0/24) so Prowlarr, which uses gluetun's DNS, can reach the arrs.

## Storage

`/data` is a **mergerfs** pool of several drives (`setup-mediapool.sh`): `category.create=ff`, so new files fill the
fast system drive first (until a reserve is left), then the next drive, and so on.
Containers only ever see `/data` (`/data/torrents`, `/data/media/{movies,tv,anime}`), so hardlinks work and drives
can be added without touching the arrs. `/data-nvme` is its own btrfs subvolume so media stays out of system snapshots.

## Host setup scripts (run in this order on a fresh install)

| Script | What it does |
|---|---|
| `setup-headless.sh` | SSH, mDNS name via avahi, never sleep |
| `setup-usb-library.sh` | Mounts the external library drive at `/mnt/usb-library`, SMB share for Windows |
| `setup-mediapool.sh` | mergerfs pool at `/data`, `@data` subvolume, Docker waits for the pool |
| `setup-vnc.sh` + `systemd/turbovnc.service` | TurboVNC virtual XFCE desktop |
| `make-snapshot15-permanent.sh` | One-off recovery script kept for reference (restores the system from a snapper snapshot) |

## Restore from scratch

1. Install Linux with btrfs + snapper and Docker, clone this repo to `~/mediastack`.
2. Run the setup scripts above with `sudo bash`.
3. `cp .env.example .env`, fill in every `CHANGE_ME`.
4. Restore `config/` from your backup (not in git), or set the apps up again.
5. `docker compose up -d`

## Notes

- `INTEL_RENDER_NODE` in `.env` must point at the Intel iGPU's render node for Quick Sync in Tdarr/Jellyfin.
- `config/` (app settings + databases) needs its own backup, outside git.
