# Features

## Brokers
- **Mosquitto** (default, light) or **EMQX 5** (high throughput), switchable from the panel.
- Devices, rules and TLS/WSS settings carry over when switching.

## Devices
- Add / edit / disable / delete, password reset.
- Per-device topic ACL, online status, last seen, IP.
- Passwords shown once, stored as PBKDF2-SHA512 hashes.

## Live topic viewer
- Topic tree, recent messages, publish from the browser.
- Two modes: *via panel* (works without WSS) or *direct* (MQTT.js over `wss://`).

## Rule engine
- Topic filter + conditions on JSON fields (`temperature > 30`, `data.state == open`).
- Actions: `mysql`, `webhook`, `republish`, `alert`.
- Dry-run tester, per-rule match/error statistics, rate limit and loop protection.

## MySQL
- One click creates a dedicated database and user on the panel's MySQL, or connect to any existing database.

## TLS and WSS
- Panel certificates, Nginx config tested with `nginx -t` and rolled back on error.

## Offline alerts
- Broker connection events + Last Will messages.