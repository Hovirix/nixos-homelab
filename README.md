<div align="center">

# HX Homelab NixOS

**The previous single-host [NixOS](https://nixos.org/) implementation of HX Lab.**

[![Status](https://img.shields.io/badge/status-archived-lightgrey)](#project-status)
[![NixOS](https://img.shields.io/badge/NixOS-unstable-5277C3?logo=nixos\&logoColor=white)](https://nixos.org/)
[![License](https://img.shields.io/github/license/Hovirix/homelab-nixos)](LICENSE)

</div>

HX Homelab NixOS preserves the former single-server implementation of my self-hosted platform.

The complete host, storage layout, networking, secrets, backups, and application services were managed declaratively through a single NixOS flake. This implementation has since been superseded by the current [`Hovirix/homelab`](https://github.com/Hovirix/homelab) platform.

---

## Contents

* [Background](#background)
* [Architecture](#architecture)
* [System](#system)
* [Services](#services)
* [Repository](#repository)
* [Recovery Model](#recovery-model)
* [Project Status](#project-status)
* [License](#license)

## Background

This repository represents an earlier approach to the homelab where one physical server ran both the operating system and application platform directly through NixOS.

NixOS managed the machine declaratively while services were isolated primarily with NixOS containers. Storage, encryption, ephemeral system state, backups, secrets, ingress, authentication, DNS, and applications were all composed from the same flake.

The repository is retained as a reference for this architecture rather than maintained as the active homelab platform.

## Architecture

```mermaid
flowchart TB
    internet[Internet] --> cloudflare[Cloudflare]
    cloudflare --> cloudflared[Cloudflared]
    cloudflared --> traefik[Traefik]

    subgraph host[NixOS Host]
        cloudflared

        subgraph containers[NixOS Containers]
            traefik --> authelia[Authelia]
            traefik --> apps[Application Services]
        end

        storage[LUKS / Btrfs / Impermanence]
        backup[Restic]
    end

    apps --> storage
    authelia --> storage

    storage --> backup
```

## System

| Layer            | Technology                                                                                             | Role                                           |
| ---------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| Operating System | [NixOS](https://nixos.org/)                                                                            | Declarative server configuration               |
| Storage          | [Disko](https://github.com/nix-community/disko) + LUKS + Btrfs                                         | Disk layout and encrypted storage              |
| Ephemeral State  | [Impermanence](https://github.com/nix-community/impermanence)                                          | Recreates the root filesystem from clean state |
| Services         | NixOS Containers                                                                                       | Application isolation                          |
| Containers       | [Podman](https://podman.io/)                                                                           | OCI container runtime                          |
| Ingress          | [Traefik](https://traefik.io/traefik/)                                                                 | Reverse proxy and TLS                          |
| Identity         | [Authelia](https://www.authelia.com/)                                                                  | Authentication                                 |
| Edge             | [Cloudflared](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) | Cloudflare Tunnel                              |
| Secrets          | [Agenix](https://github.com/ryantm/agenix)                                                             | Encrypted secrets                              |
| Backup           | [Restic](https://restic.net/)                                                                          | Persistent data backups                        |
| Updates          | NixOS Auto Upgrade                                                                                     | Automated system updates                       |

The system used an encrypted Btrfs root with separate persistent state. On boot, the root subvolume was rotated and recreated while selected machine and service state survived under `/persist`.

## Services

The active flake included:

| Service                                                                                                | Role              |
| ------------------------------------------------------------------------------------------------------ | ----------------- |
| [Traefik](https://traefik.io/traefik/)                                                                 | Reverse proxy     |
| [Authelia](https://www.authelia.com/)                                                                  | Authentication    |
| [Cloudflared](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) | External tunnel   |
| [AdGuard Home](https://adguard.com/adguard-home/overview.html)                                         | DNS and filtering |
| [Immich](https://immich.app/)                                                                          | Photo management  |
| [Vaultwarden](https://github.com/dani-garcia/vaultwarden)                                              | Password manager  |
| [OpenCloud](https://opencloud.eu/)                                                                     | File platform     |

Additional application experiments remain under `containers/` but were not enabled by the final flake configuration.

## Repository

```text
.
├── containers/         # Application and platform service modules
├── modules/            # NixOS host configuration
├── secrets/            # Agenix-encrypted secrets
├── flake.nix           # Complete system composition
└── flake.lock          # Pinned dependencies
```

## Recovery Model

* The operating system and service configuration are reproducible from Git and `flake.lock`.
* Disk layout is declared through Disko.
* The primary filesystem is encrypted with LUKS.
* Impermanence separates rebuildable system state from persistent state.
* Agenix provides encrypted runtime secrets.
* Restic backs up selected persistent application and host data.
* SSH access in the initrd allows remote unlocking of the encrypted system.

## License

Distributed under the [MIT License](LICENSE).
