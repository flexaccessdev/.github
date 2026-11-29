# FlexAccess Dev

Open-source tunneling and VPN utilities for reaching private networks — no public IP, no open inbound port, no port forwarding needed on the server. Clients dial the server by a stable cryptographic identity over end-to-end encrypted QUIC, with NAT traversal, relay fallback, and per-client Ed25519 keys built in.

**🌐 [flexaccess.dev](https://flexaccess.dev)** — what each tool does, which one you want, and step-by-step guides for every app.

| Tool | What it gives you | Platforms |
|---|---|---|
| **[ezvpn](https://flexaccess.dev/ezvpn/)** | An easy-setup VPN with IP routing to private subnets. The CLI and Windows app require elevated privileges. | CLI (Linux, macOS, Windows) · macOS / iOS · Windows · Android |
| **[flextunnel](https://flexaccess.dev/flextunnel/)** | A rootless split tunnel for private TCP services through local SOCKS5 / HTTP proxies or forwarded ports. Not a VPN, so it runs beside one. | CLI (Linux, macOS, Windows) · macOS / Windows tray app · iOS · Android |

Both share one foundation: [flexaccess-keys](https://github.com/flexaccessdev/flexaccess-keys) for the Ed25519 key format and [flexaccess-iroh](https://github.com/flexaccessdev/flexaccess-iroh) for the transport, relays, and failover.
