# TLS & WSS

- Panel certificates are bound to `mqtts://` (port 8883) and re-applied after each renewal.
- One click adds an Nginx `wss://your-site/mqtt` reverse proxy for browser clients.
- Nginx config is tested with `nginx -t` and rolled back on error.

## Setup

1. Open **TLS & WSS** tab.
2. Enable `mqtts://` with one of your site certificates.
3. Allow TCP 8883 in your cloud provider's firewall / security group.

## Security notes

- Plain MQTT (1883) is bound to `127.0.0.1` unless explicitly opened.
- WebSocket and the EMQX dashboard are local only.