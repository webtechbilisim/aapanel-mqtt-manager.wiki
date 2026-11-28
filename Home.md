# aaPanel MQTT Manager — Wiki

Welcome to the **aaPanel MQTT Manager** wiki. This plugin turns an aaPanel server into a full IoT backend: it runs an MQTT broker (Mosquitto or EMQX) and wires it into the parts aaPanel already manages — domains, SSL certificates, Nginx, MySQL and notification channels.

- **License:** MIT · free, no device limits, no paid tier
- **Maintainer:** [WebTech Bilişim](https://webtechbilisim.com.tr)
- **Repository:** [webtechbilisim/aapanel-mqtt-manager](https://github.com/webtechbilisim/aapanel-mqtt-manager)

## Quick links

| I want to… | Go to |
|---|---|
| Install the plugin | [Installation](Installation) |
| Add my first device | [Devices](Devices) |
| Build automation rules | [Rule Engine](Rule-Engine) |
| Secure the broker with TLS/WSS | [TLS & WSS](TLS-and-WSS) |
| Store messages in MySQL | [MySQL Integration](MySQL-Integration) |
| Get offline alerts | [Alerts & Notifications](Alerts-and-Notifications) |
| Connect an ESP32 | [ESP32 Guide](ESP32-Guide) |
| Something broke | [Troubleshooting](Troubleshooting) |

## What it does

| Usually done by hand | In the plugin |
|---|---|
| Get & renew a TLS certificate for the broker | Panel's Let's Encrypt cert bound to `mqtts://` (8883), re-applied after each renewal |
| WebSocket setup for browsers | One click adds an Nginx `wss://your-site/mqtt` reverse proxy |
| Usernames, passwords and ACLs per device | "Add device" generates credentials, allowed topics and a QR code |
| Service that writes messages to a database | A rule stores matching topics in the panel's MySQL; tables/columns auto-created |
| Push data to a website on the same server | Rule sends an HTTP webhook (optionally HMAC-signed) to a local PHP/Node app |
| Get notified when a device drops | "Device X has been offline for 10 minutes" via aaPanel channels, webhook or Telegram bot |

## Feature overview

- **Brokers:** Mosquitto (default, light) or EMQX 5 (high throughput), switchable from the panel. Devices, rules and TLS/WSS settings carry over.
- **Devices:** add / edit / disable / delete, password reset, per-device topic ACL, online status, last seen, IP. Passwords shown once, stored as PBKDF2-SHA512 hashes.
- **Live topic viewer:** topic tree, recent messages, publish from browser. Two modes: *via panel* (no WSS needed) or *direct* (MQTT.js over `wss://`).
- **Rule engine:** topic filter + JSON field conditions + actions (`mysql`, `webhook`, `republish`, `alert`), dry-run tester, per-rule stats, rate limit & loop protection.
- **MySQL:** one click creates a dedicated database + user, or connect to any existing database.
- **TLS & WSS:** panel certificates, Nginx config tested with `nginx -t` and rolled back on error.
- **Offline alerts:** broker connection events + Last Will messages.

## Security defaults

Anonymous access is off. Plain MQTT (1883) is bound to `127.0.0.1` unless explicitly opened. WebSocket and the EMQX dashboard are local only. All device-supplied content is escaped in the UI; topic/username validation prevents injection into the ACL file. With EMQX, auth and ACL checks go to a token-protected HTTP endpoint on `127.0.0.1`. Every plugin method requires a panel login. MQTT.js and qrcodejs are bundled under `static/js` (no external CDN).

## Where to next

- New here? Start with [Installation](Installation).
- Already running? Check [Tested Environments](Tested-Environments) and [Troubleshooting](Troubleshooting).
- Building something? See [Development](Development) and [Contributing](https://github.com/webtechbilisim/aapanel-mqtt-manager/blob/main/CONTRIBUTING.md).