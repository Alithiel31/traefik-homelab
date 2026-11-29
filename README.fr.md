# traefik-homelab — reverse proxy du homelab

[English version](README.md)

[![Lint Markdown](https://github.com/Alithiel31/traefik-homelab/actions/workflows/lint-markdown.yml/badge.svg?branch=main)](https://github.com/Alithiel31/traefik-homelab/actions/workflows/lint-markdown.yml) [![License: MIT](https://img.shields.io/github/license/Alithiel31/traefik-homelab)](LICENSE) ![Raspberry Pi 5](https://img.shields.io/badge/Raspberry%20Pi-5-C51A4A?logo=raspberrypi&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) [![Traefik](https://img.shields.io/badge/Traefik-v3.6-24A1C1?logo=traefikproxy&logoColor=white)](https://traefik.io/)

Reverse proxy Traefik v3.6 pour un homelab Raspberry Pi 5. Il route les services internes via les labels Docker et peut se placer derrière un Cloudflare Tunnel (`cloudflared`) : aucun port n'a besoin d'être ouvert sur le routeur.

## Vue d'ensemble

- Entrypoint `web` sur le port `8000` (HTTP seul ; le TLS est terminé par Cloudflare quand le trafic passe par le tunnel).
- Entrypoint `internal` sur le port `80`, publié uniquement sur l'IP Tailscale de l'hôte (`TAILSCALE_IP` dans `.env`), pour les noms privés `*.homelab.internal` (résolus par le projet [dns](https://github.com/Alithiel31/dns-homelab) via le split DNS de Tailscale).
- Provider Docker avec `exposedbydefault=false` : un conteneur n'est routé que s'il porte `traefik.enable=true` et ses propres labels de routeur.
- Les conteneurs routés doivent rejoindre le réseau externe `traefik-net`.
- `forwardedHeaders.trustedIPs` est limité à l'IP de la passerelle du tunnel pour éviter l'usurpation d'IP client.
- Deux modes d'accès :
  - Services **publics** : `Internet → Cloudflare → cloudflared → Traefik :8000` (voir [Cloudflare Tunnel](docs/cloudflare-tunnel.fr.md)).
  - Services **internes uniquement** : accessibles via le VPN privé (Tailscale) sur le port `80`, avec un nom `*.homelab.internal` résolu par le DNS interne — plus de fichier `hosts` à maintenir (voir [Ajouter un service](docs/adding-a-service.fr.md)).

## Architecture du homelab

Place de ce projet dans le homelab (en surbrillance) :

```mermaid
flowchart LR
    client(["Client<br/>(Tailscale VPN)"])
    internet(["Internet"])
    cf["Cloudflare Tunnel<br/>(optional, public services)"]
    subgraph pi ["Raspberry Pi 5 — Docker"]
        traefik["Traefik :80 / :8000"]
        subgraph ci ["ci-net"]
            gitea["Gitea"]
            wps["Woodpecker Server"]
            wpa["Woodpecker Agent"]
        end
        plantuml["PlantUML"]
        mailpit["Mailpit<br/>SMTP :1025 · UI :8025"]
        subgraph vault ["Infisical stack"]
            infisical["Infisical :8090"]
            redis[("Redis")]
        end
    end
    pg[("PostgreSQL<br/>native, shared")]

    client -->|"hosts file"| traefik
    internet -.-> cf -.-> traefik
    traefik --> gitea & wps & plantuml
    gitea <-->|OAuth2| wps
    wps -->|"gRPC :9000"| wpa
    gitea & wps & infisical --> pg
    infisical --> redis
    infisical & gitea --> mailpit
    client -->|"Tailscale"| infisical
    infisical -.->|"secrets at deploy time"| ci

    classDef current fill:#fff3b0,stroke:#d97706,stroke-width:3px,color:#000
    class traefik current
```

## Choix de conception

- Routage par labels : ajouter un service revient à ajouter des labels dans son propre compose, sans configuration centrale du proxy à modifier.
- Exposition à la demande (`exposedbydefault=false`) : un conteneur n'est jamais joignable par accident.
- Le TLS est terminé chez Cloudflare : aucun certificat à émettre ni à renouveler sur le Pi.
- Deux entrypoints : `web` (`:8000`) pour les services publics qui arrivent par le tunnel, `internal` (`:80`, IP Tailscale uniquement) pour les services accessibles par VPN seulement.

## Prérequis

- Docker + Docker Compose
- *(optionnel)* `cloudflared` et un compte Cloudflare, uniquement pour les services joignables publiquement

## Utilisation

```bash
docker network create traefik-net   # une seule fois
cp .env.example .env                # renseigner TAILSCALE_IP (tailscale ip -4)
docker compose up -d
```

## Notes de sécurité

- Le socket Docker est monté en lecture seule (`:ro`). Cela limite les écritures mais expose quand même les métadonnées des conteneurs ; un socket proxy serait plus strict.
- Le port `8000` est publié sur **toutes** les interfaces de l'hôte (`8000:8000`). Restreindre l'accès avec le pare-feu de l'hôte (ex. `ufw` : interface VPN et réseaux Docker locaux uniquement).
- Le port `80` (entrypoint `internal`) n'est publié que sur l'IP Tailscale, jamais sur `0.0.0.0`.
- Adapter `trustedIPs` à l'adresse de ton tunnel/passerelle.

## Documentation

- [Ajouter un service](docs/adding-a-service.fr.md)
- [Cloudflare Tunnel](docs/cloudflare-tunnel.fr.md)
- [Dépannage](docs/troubleshooting.fr.md)

## Projets liés

Services du même homelab qui se branchent sur cette instance Traefik :

| Dépôt | Rôle |
| --- | --- |
| [woodpecker-ci-homelab](https://github.com/Alithiel31/woodpecker-ci-homelab) | Gitea + Woodpecker CI |
| [plantuml-traefik](https://github.com/Alithiel31/plantuml-traefik) | Serveur PlantUML |
| [infisical-homelab](https://github.com/Alithiel31/infisical-homelab) | Gestionnaire de secrets (pas encore routé via Traefik) |

## Licence

MIT — voir [LICENSE](LICENSE).
