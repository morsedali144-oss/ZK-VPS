# ZK-VPS-PANEL · Next-Generation Dark Blue SaaS VPS Orchestration Panel

**ZK-VPS-PANEL** is an enterprise-grade, multi-node LXD Virtual Private Server (VPS) management and cloud orchestration panel featuring a custom-crafted dark-blue SaaS interface, real-time telemetry, SSHX & Tmate instant terminal link generators, interactive Xterm.js web console, SFTP file manager, NAT port forwarding, snapshots, backups, multi-theme customization, background wallpaper & music studio, and REST API v1.

## Highlights

- **6 Built-In SaaS Themes (`Admin -> Panel Settings`)**:
  - **Obsidian Blue** (`obsidian-blue`) — Deep navy glass with electric sapphire & cyan accents
  - **Arctic Cyan** (`arctic-cyan`) — Frosted dark slate with bright cyan & glacier blue highlights
  - **Royal Sapphire** (`royal-sapphire`) — Midnight indigo canvas with royal blue & violet glow
  - **Neon Cyber** (`neon-cyber`) — High-contrast carbon dark with neon azure & electric teal
  - **Emerald Matrix** (`emerald-matrix`) — Deep cyber-ocean dark with emerald & aqua telemetry accents
  - **Crimson Eclipse** (`crimson-eclipse`) — Dark obsidian midnight with royal purple & crimson-blue accents
- **Background Wallpaper & Ambient Music Studio**:
  - Choose from 4 built-in HD wallpapers (`Deep Space Nebula`, `Cyber Grid Horizon`, `Circuit Matrix`, `Aurora Data Waves`) or upload a custom background image (`PNG`, `JPG`, `WEBP`, `GIF`) with adjustable dark overlay opacity.
  - Choose from 3 built-in ambient synth tracks (`Deep Cloud Ambient Synth`, `Cyber Node Pulse`, `Midnight Horizon Pad`) or upload a custom audio file (`MP3`, `WAV`, `OGG`, `M4A`) controlled from the top navigation bar.
- **Instant SSHX & Tmate Terminal Links**:
  - **Generate SSHX Link (`POST /vps/<id>/sshx`)**: Provisions and launches `sshx` inside the LXD container and returns an encrypted collaborative web terminal URL (`https://sshx.io/s/...`).
  - **Generate Tmate SSH Link (`POST /vps/<id>/tmate` / `POST /vps/<id>/ssh`)**: Provisions and launches a `tmate` session inside the container and returns both the SSH command (`ssh ...@lon1.tmate.io`) and web terminal link (`https://tmate.io/t/...`).
- **Admin-Only VPS Provisioning**:
  - Only Administrators can deploy new VPS instances (`/admin/vps/create` and `POST /api/v1/vps`).
- **Full Production LXD Backend (`install.sh` / `start.sh`)**:
  - Real container provisioning (Ubuntu & Debian LTS images) via LXD
  - Live CPU, RAM, NVMe storage, and network bandwidth controls
  - Interactive Web Terminal (`Xterm.js` + Socket.IO) & one-click SSH provisioning
  - Integrated browser SFTP File Manager (browse, upload, download, rename, mkdir, delete)
  - Dynamic NAT TCP/UDP Port Forwarding with per-user port quotas
  - Server Expiration & Auto-Suspension lifecycle management
  - Multi-Node Cluster support (`node.py` remote agent) and REST API v1 (`api.py`)

## Production Installation (Ubuntu / Debian Host with LXD)

```bash
sudo bash install.sh --install
```

## Starting the Panel Manually

```bash
bash start.sh
```

## Running Tests

```bash
.venv/bin/python3 -m pytest -v
```
