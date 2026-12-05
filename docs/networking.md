# Networking & ingress

- **LB VIPs** — Cilium LB IPAM pool `bgp` = reserved slice `10.1.80.225-254` of the
  node subnet, outside DHCP; BGP `/32`s beat the router's connected route (was the
  routed prefix `10.1.81.0/24`, kept in the pool until the move is done) ([`cilium/app/networks.yaml`](../kubernetes/apps/kube-system/cilium/app/networks.yaml)).
  Opt-in per Service: label `announce: bgp` (gateways: EnvoyProxy `envoyService.labels`).
- **BGP** — every node peers eBGP with the router ([`cilium/app/bgp.yaml`](../kubernetes/apps/kube-system/cilium/app/bgp.yaml)).
  A VIP is advertised as /32 only from nodes with a local endpoint, so
  `externalTrafficPolicy: Local` never blackholes. The router-side FRR snippet, runbooks
  and gotchas: homelab-platform `docs/network/cluster-network.md` (private). Verify: `cilium bgp peers`,
  `cilium bgp routes advertised ipv4 unicast`.
- **Gateways** (Envoy Gateway) — [`envoy-gateway/gateway/`](../kubernetes/apps/network/envoy-gateway/gateway):
  `envoy-internal` → `10.1.80.235` (`internal.hnimn.art`, LAN),
  `envoy-external` → `10.1.80.236` (`external.hnimn.art`, reached via the tunnel).
  `knative-internal` (LAN, Knative function routes; serves plain :80 too, so no HSTS).
  Wildcard TLS from cert-manager; apps attach with `HTTPRoute`.
- **MQTT** — `home/mosquitto` is its own `LoadBalancer` Service on the `bgp` pool (LAN only, no tunnel).
- **Hubble UI** — HTTPRoute on `envoy-internal`, behind authentik forward-auth (`cilium/app/httproute-hubble.yaml`).
- **DNS** — external-dns → Cloudflare (`cloudflare-dns`) + UniFi (`unifi-dns`).
- **Internet** — `cloudflare-tunnel` → `envoy-external` ClusterIP; no open ports.
- **Certificates** — `letsencrypt-production` (DNS-01) + `internal-ca` ClusterIssuers.
- **Encryption** — pod↔pod WireGuard between nodes; node-to-node encryption off.
