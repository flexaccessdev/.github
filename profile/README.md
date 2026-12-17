# FlexAccess Dev

Open-source tunneling and VPN utilities for reaching private networks — no public IP, no open inbound port, no port forwarding needed on the server. Clients dial the server by a stable cryptographic identity over end-to-end encrypted QUIC, with NAT traversal, relay fallback, and post-quantum encryption and keys built in.

**🌐 [flexaccess.dev](https://flexaccess.dev)** — what each tool does, how they compare, and step-by-step guides for every app.

| Tool | What it gives you | Platforms |
|---|---|---|
| **[ezvpn](https://github.com/flexaccessdev/ezvpn/)** | An easy-setup VPN with IP routing to private subnets. The CLI needs root or Administrator; the Windows app needs it only to install. | CLI (Linux, macOS, Windows) · macOS / iOS · Windows · Android |
| **[flextunnel](https://github.com/flexaccessdev/flextunnel)** | A rootless split tunnel for private TCP services through local SOCKS5 / HTTP proxies or forwarded ports. Not a VPN, so it runs beside one. | CLI (Linux, macOS, Windows) · macOS / Windows tray app · iOS · Android |

Both share one foundation: [flexaccess-keys](https://github.com/flexaccessdev/flexaccess-keys) for the ML-DSA-87 key format and [flexaccess-iroh](https://github.com/flexaccessdev/flexaccess-iroh) for the transport, relays, and failover.

**Post-quantum resistant.** Traffic is end-to-end encrypted with an ML-KEM-1024 key exchange, on a direct path and through a relay alike, and both ends authenticate with ML-DSA-87 keys: the CNSA 2.0 post-quantum algorithms. Connection metadata, such as relay connections and iroh's endpoint IDs, stays classical. [What post-quantum covers](https://flexaccess.dev/post-quantum).

Need to forward UDP? flextunnel carries TCP only. [tunnel-rs](https://github.com/flexaccessdev/tunnel-rs) does peer-to-peer TCP and UDP port forwarding on Linux, macOS, and Windows, over the same transport and key format and with no root on either end.
