# Adding a service

[Version française](adding-a-service.fr.md)

Traefik only routes containers that opt in (`exposedbydefault=false`). A service needs three things: the `traefik-net` network, `traefik.enable=true`, and a router rule.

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

Notes:

- The router name (`whoami`) must be unique across all your containers.
- `entrypoints=web` (port `8000`) is the entrypoint for public services. TLS is handled by Cloudflare, so don't add a `tls` option here. VPN-only services use the `internal` entrypoint instead (see below).
- `loadbalancer.server.port` is the port the application listens on *inside* the container. It is required if the image exposes several ports or none.
- Add a public hostname for the same domain in the Cloudflare Tunnel (see [cloudflare-tunnel.md](cloudflare-tunnel.md)).

## Internal-only service (no Cloudflare)

For a service that must stay private (reached over the VPN only), use the same labels but skip the Cloudflare Tunnel step:

1. Pick a hostname under `caesura.internal`, e.g. `myservice.caesura.internal`, and use it in the `Host(...)` rule with `entrypoints=internal` (port `80`, Tailscale IP only):

   ```yaml
   labels:
     - "traefik.enable=true"
     - "traefik.http.routers.myservice.entrypoints=internal"
     - "traefik.http.routers.myservice.rule=Host(`myservice.caesura.internal`)"
     - "traefik.http.services.myservice.loadbalancer.server.port=8080"
   ```

2. Nothing to configure on the clients: the internal DNS answers every `*.caesura.internal` name and Tailscale split DNS distributes it to all devices.
3. Browse to `http://myservice.caesura.internal/` (no port).

If the container must reach services on the host (database, Traefik itself…) from a custom Docker network, the host firewall needs a rule for that network's subnet.
