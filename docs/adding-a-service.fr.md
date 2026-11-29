# Ajouter un service

[English version](adding-a-service.md)

Traefik ne route que les conteneurs qui le demandent (`exposedbydefault=false`). Un service a besoin de trois choses : le réseau `traefik-net`, `traefik.enable=true` et une règle de routeur.

```yaml
services:
  whoami:
    image: traefik/whoami
    restart: unless-stopped
    networks:
      - traefik-net
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami.rule=Host(`whoami.example.com`)"
      - "traefik.http.routers.whoami.entrypoints=web"
      - "traefik.http.services.whoami.loadbalancer.server.port=80"

networks:
  traefik-net:
    external: true
```

Notes :

- Le nom du routeur (`whoami`) doit être unique parmi tous tes conteneurs.
- `entrypoints=web` (port `8000`) est l'entrypoint des services publics. Le TLS est géré par Cloudflare : n'ajoute pas d'option `tls` ici. Les services accessibles par VPN seulement utilisent l'entrypoint `internal` (voir plus bas).
- `loadbalancer.server.port` est le port sur lequel l'application écoute *dans* le conteneur. Il est obligatoire si l'image expose plusieurs ports ou aucun.
- Ajoute un nom d'hôte public pour le même domaine dans le Cloudflare Tunnel (voir [cloudflare-tunnel.fr.md](cloudflare-tunnel.fr.md)).

## Service interne uniquement (sans Cloudflare)

Pour un service qui doit rester privé (accessible via le VPN uniquement), utilise les mêmes labels mais saute l'étape du Cloudflare Tunnel :

1. Choisis un nom sous `homelab.internal`, ex. `monservice.homelab.internal`, et utilise-le dans la règle `Host(...)` avec `entrypoints=internal` (port `80`, IP Tailscale uniquement) :

   ```yaml
   labels:
     - "traefik.enable=true"
     - "traefik.http.routers.monservice.entrypoints=internal"
     - "traefik.http.routers.monservice.rule=Host(`monservice.homelab.internal`)"
     - "traefik.http.services.monservice.loadbalancer.server.port=8080"
   ```

2. Rien à configurer sur les postes clients : le DNS interne répond à tous les noms `*.homelab.internal` et le split DNS de Tailscale le distribue à tous les appareils.
3. Ouvre `http://monservice.homelab.internal/` (sans port).

Si le conteneur doit joindre des services de l'hôte (base de données, Traefik lui-même…) depuis un réseau Docker personnalisé, le pare-feu de l'hôte nécessite une règle pour le sous-réseau de ce réseau.
