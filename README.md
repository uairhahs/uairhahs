<h1 align="center">Hi, I'm S Uddin</h1>

<p align="center">
  <i>I want it, I make it.</i><br>
  Data and DevOps engineer with a backend focus, based in London.
</p>

<p align="center">
  <img src="https://ik.imagekit.io/oy7bx55un/aws-badge.svg?tr=orig-true" alt="AWS">
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake">
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Apache Spark">
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/NixOS-5277C3?style=flat-square&logo=nixos&logoColor=white" alt="NixOS">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
  <br>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Qt">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
</p>

---

## About me

- By day I work on data platforms, pipelines and cloud infrastructure (AWS, Snowflake, Apache Spark, Python, SQL).
- After hours I build the tools I wish already existed, from Linux and Windows desktop utilities to UEFI boot managers.
- Recently focused on agent tooling (MCP servers and plain-file knowledge graphs), local AI inference and Rust systems work.

## Featured projects

| Project | What it does | Stack |
| ------- | ------------ | ----- |
| [**Chasm**](https://github.com/uairhahs/chasm) | Memory-safe UEFI and BIOS boot manager that reads rEFInd/RefindPlus configs and themes, with a NixOS module and btrfs snapshot booting | Rust, Nix |
| [**kyo-mcp**](https://github.com/uairhahs/kyo-mcp) | Knowledge graph MCP server for AI agents, backed by plain Open Knowledge Format (OKF v0.3) markdown files and SQLite | Python |
| [**MosaicShell**](https://github.com/uairhahs/MosaicShell) | Modular desktop shell for Windows and Linux (KDE Plasma and GNOME) with live-configured modules and widgets | C# |
| [**SyncLens**](https://github.com/uairhahs/SyncLens) | Unofficial Qt 6 desktop wrapper for the Resilio Sync WebUI on Linux, with multi-instance support, tray health and themes | C++, Qt |
| [**Grout**](https://github.com/uairhahs/Grout) | Browser extension streaming live media metadata and YouTube Music like/dislike state into MosaicShell | JavaScript, TypeScript |
| [**Bifocal**](https://github.com/uairhahs/bifocal) | Switch a docked laptop between its panel, an external monitor or both on KDE Plasma 6 | Shell, QML |
| [**glochidia**](https://github.com/uairhahs/glochidia) | x86_64 musl compiler factory for statically linked binaries on read-only root filesystems | Rust, Shell |
| [**rEFInd-rectilinear**](https://github.com/uairhahs/rEFInd-rectilinear) | Minimal rEFInd and Chasm theme with Material 3 dynamic colours generated from the wallpaper | Shell |

## Homelab

A small fleet run entirely as code, used as my DevOps playground:

- **Declarative everything:** NixOS flake across multiple hosts, one deploy script, age-encrypted secrets in the repo.
- **Orchestration and local AI:** k3s cluster paired with an on-demand local inference node that sleeps when idle.
- **Ingress:** VPS relay over a WireGuard-based mesh, reverse proxy with private-by-default vhosts.
- **Storage and backup:** ZFS pool for appdata, SnapRAID and mergerfs pool with nightly parity for bulk storage, and offsite encrypted backups.
- **Observability:** Prometheus and Grafana dashboards, alerts pushed to my phone.

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=uairhahs&style=flat-square&color=5277C3" alt="Profile views">
</p>
