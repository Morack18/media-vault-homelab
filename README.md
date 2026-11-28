# MediaVault: A Privacy-First Docker Homelab

A self-hosted home platform for media, personal collection tools, and automation—built to keep data on hardware I control.

## Mission

MediaVault centralizes a personal media library and makes it available at home through Jellyfin. Docker keeps services isolated, reproducible, and easier to maintain, while purpose-built tools handle collection tracking and workflow automation.

The goal is to replace scattered subscriptions, cloud dependencies, and fragile one-off setups with a private system that I can understand, repair, and evolve over time.

## What runs here

- **Jellyfin** for local media streaming
- **Docker** for service isolation and repeatable deployments
- **Automation services** for media and library workflows
- **Dedicated local storage** for the collection
- **Collection Matrix** and **P99 Auction**, two private Docker-hosted applications described below

## Service groups

The published Compose example groups services by responsibility rather than presenting them as a turnkey deployment. It intentionally omits working credentials, real addresses, hostnames, user paths, storage identifiers, and runtime data.

| Group | Role | Representative services in the example |
| --- | --- | --- |
| Media delivery | Streams and schedules local media | Jellyfin, ErsatzTV, Audiobookshelf, Kavita |
| Discovery and requests | Manages discovery and media requests | Jellyseerr, Sonarr, Radarr, Lidarr, Prowlarr |
| Acquisition workflow | Isolates selected download and acquisition workloads behind a VPN network boundary | Gluetun, qBittorrent, slskd, Soularr, YouTube helpers |
| Library processing | Organizes, tags, reviews, and manages specialized media workflows | Picard, Beets, Cliparr, Mealie |
| Personal data services | Hosts private photo, document, file-sync, and password-management services | Immich, Papra, Seafile, Vaultwarden |
| Operations and observability | Provides a landing page, health checks, and optional local recording tooling | Homepage, OBS Studio, recording watcher |
| Custom applications | Hosts private collection and game-workflow tools | Collection Matrix, P99 Auction |

Service names are included only because they are already present in the sanitized Compose example. The table does not describe real hostnames, deployment paths, accounts, libraries, network addresses, or service URLs.

## Featured projects

### Collection Matrix

Collection Matrix is a self-hosted collection-management application for trading cards and other collectible card games. It is built as a three-service Docker stack: a web frontend, an API, and a private database.

Current capabilities include:

- Separate collections for Magic: The Gathering, Pokémon, Yu-Gi-Oh!, Harry Potter TCG, and Star Trek CCG
- Catalog browsing, search, exact-printing Quick Add flows, inventory management, storage locations, decks, trades, sales, and reports
- Collection and dashboard views with cost/activity tracking
- Price history and market-reference workflows where a supported, vetted source is available; unsupported price data stays unavailable rather than being shown as `$0`
- Card-image caching and registry controls that preserve provenance and avoid treating unverified third-party artwork as approved
- Local authenticated card-scanner support for supported collection workflows

The application is designed around non-destructive inventory records, exact card identity, isolated test data, and conservative external-provider use. Its database and API are not publicly exposed.

### P99 Auction

P99 Auction is a self-hosted Python/Docker workflow application for Project 1999 auction activity. It turns local game-log and inventory data into a searchable, authenticated auction workspace without sending the underlying workflow to a hosted service.

Current capabilities include:

- Local username/password accounts with per-user isolation for auction events, flips, and profile data
- Persisted watchlists, mute lists, buyer alerts, inventory WTS selections/pricing, log filters, and Discord-tell settings
- Live log relay from a chosen source browser with batching, source ownership, heartbeat, release, and takeover controls
- A viewer-friendly mobile experience that does not prompt phones to become log sources
- Relay-based inventory snapshots and local hotbutton/INI writing, avoiding server-side writes to client game files
- Market and trade research, price-snapshot trends, “Do Not Buy” labels, and an item-icon cache backed by ProjectEQ-derived catalog data
- CSRF protection, rate limiting and temporary auth lockouts, session hardening, and security response headers

It supports internal HTTPS through Caddy so browser-based local-file relay features can run in a secure local context, without exposing the application to the public internet.

## Configuration examples

- [Docker Compose stack](config/docker/compose.example.yml)
- [NixOS configuration](config/nixos/configuration.example.nix)
- [NixOS hardware template](config/nixos/hardware-configuration.example.nix)

These examples are intentionally sanitized. They contain no working credentials, real IP addresses, hostnames, user paths, device IDs, storage UUIDs, or personal media paths. They are for reference, not a ready-to-run deployment.

## Privacy and access model

MediaVault services are intended for private LAN and overlay-network use. No credentials, inventory records, game logs, storage paths, or real network identifiers are published in this repository. Applications use local storage and authenticated access; public port forwarding and public tunnels are out of scope.

---

Built as an ongoing home-lab project by [Morack18](https://github.com/Morack18).
